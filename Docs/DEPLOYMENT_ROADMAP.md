# Deployment Architecture and Roadmap

How WorkoutTracker is deployed today, the dev/production setup it is moving to, and the work left
to get there. Status as of 2026-12-27.

**Goal:** separate dev and production environments, installs without a cable, and an app that is
safe to hand to friends. The pipeline must also work on private repositories on GitHub Free, so the
same pattern can be reused in other projects.

## Where things stand

| Area | Status |
| --- | --- |
| Production API | Up. `/monitoring/status` returns 200 |
| Dev environment | Does not exist yet |
| Server pipeline | To be built as described below. It replaces the draft [Server PR 19](https://github.com/jbaca0/WorkoutTracker.Server/pull/19), whose approval step does not work on private repositories |
| Admin console | Up, but refreshing or opening any URL other than `/` returns 404 |
| Mobile app | Installed over a cable from a Mac. EAS and Apple Developer accounts exist, but no cloud builds or TestFlight yet |
| Database | SQLite file on the App Service disk, no backups |

## Architecture today

```mermaid
flowchart LR
    Mobile["MobileApp<br/>iOS, React Native"] -->|JWT| API
    Admin["AdminClient<br/>Static Web App, Free"] -->|JWT, subject to CORS| API
    subgraph RG["Resource group: WorkoutTracker-Dev (holds production)"]
        Admin
        API["WorkoutTracker-Server<br/>App Service, Free F1"] --> DB[("SQLite file<br/>/home")]
    end
```

- Every push to the Server's `master` deploys straight to production, with no tests and no approval.
- The resource group is named `WorkoutTracker-Dev` but holds production. Azure cannot rename
  resource groups.
- The Free F1 plan unloads the app when idle, so the first request takes about 15 seconds, and it
  has a daily CPU limit.
- Database migrations run automatically each time the server starts.

## Target architecture

```mermaid
flowchart TB
    subgraph Prod["Production resource group"]
        PAdmin["Admin console"] --> PAPI["API"] --> PDB[("Database")]
    end
    subgraph Dev["Dev resource group"]
        DAdmin["Admin console"] --> DAPI["API"] --> DDB[("Database")]
    end
    PApp["Production app<br/>TestFlight"] --> PAPI
    DApp["Dev app<br/>separate bundle ID"] --> DAPI
```

The environments share nothing: each has its own API, database, admin console and secrets.

| Decision | Why |
| --- | --- |
| Two resource groups | Dev can be deleted and rebuilt without risk to production |
| Two App Services, not deployment slots | Slots need a more expensive plan and do not suit an app whose database is a local file |
| No `dev` branch | The build tested in dev should be the same one that reaches production |
| Production is released by a manually run GitHub workflow | Starting it is the approval. It ties each release to a commit, keeps a history, and works on private repositories |
| No GitHub environments | On private repositories, GitHub Free has no environments, and required reviewers are missing on Pro and Team too |

### How a server change reaches production

```mermaid
flowchart LR
    PR["Pull request<br/>build + test"] --> Merge["Merge to master"] --> Build["Build once<br/>+ test"] --> DevD["Deploy to dev<br/>automatic"]
    DevD -.-> Click{"You run<br/>Promote to production"} --> Check["Check the<br/>chosen run"] --> ProdD["Deploy the same<br/>build to production"]
```

| Workflow | Trigger | Gate |
| --- | --- | --- |
| Build and test | Pull request into `master`, or push to `master` | The code compiles and every test passes |
| Deploy to dev | Automatic after a push to `master`, never on a pull request | Build and test passed |
| Promote to production | Run by hand from the Actions tab, giving the run to release | The run came from `master`, passed its tests and deployed to dev |

- Merging updates dev and stops there. Production changes only when you run the promote workflow.
- Promoting deploys the build saved by the chosen run. Nothing is rebuilt.
- To roll back, promote an older run while its build is still saved. This does not undo database
  migrations, so back up the production database before promoting a release that contains one.

**Settings and secrets.** These are stored on the repository with a prefix for each environment:

| Kind | Dev | Production |
| --- | --- | --- |
| Variables | `DEV_AZURE_WEBAPP_NAME`, `DEV_APP_URL` | `PROD_AZURE_WEBAPP_NAME`, `PROD_APP_URL` |
| Secrets | `DEV_AZURE_CLIENT_ID`, `DEV_AZURE_TENANT_ID`, `DEV_AZURE_SUBSCRIPTION_ID` | `PROD_AZURE_CLIENT_ID`, `PROD_AZURE_TENANT_ID`, `PROD_AZURE_SUBSCRIPTION_ID` |

**Accepted trade-offs**

- On a private repository on GitHub Free, a pull request with failing tests can still be merged. The
  tests run again after the merge, so it cannot be deployed. While this repository is public, branch
  protection is free and worth turning on.
- Any workflow on `master` can use the production secrets. That is reasonable with one maintainer;
  revisit it before giving anyone else write access.
- Private repositories on GitHub Free share 2,000 Actions minutes a month. Skip runs for docs-only
  changes and keep saved builds for a short time.

### How a mobile change reaches a phone

GitHub Actions runs lint and the Jest tests on pull requests and pushes to `main`. EAS builds are
started by hand or by a version tag, then submitted to TestFlight. None of this needs a public
repository. The server address is baked into each build, so dev and production need separate builds.

### Reusing the pipeline

Get it working here first. Then move the shared steps into a reusable workflow, so each project needs
only a short file with its app name and project path, plus its own secrets.

### How each app picks its environment

| App | Setting | When it is read |
| --- | --- | --- |
| Server | App Service settings such as `Jwt__Secret` and the connection string | When it starts, so a restart is enough |
| AdminClient | `VITE_SERVER_URL` | At build time, so changing it needs a rebuild |
| MobileApp | `EXPO_PUBLIC_SERVER_URL` | At build time, so changing it needs a rebuild |

The server can therefore be built once and promoted. The two clients need one build per environment.

## What needs to happen

Steps 1 to 3 give you two environments and cable-free installs. Step 4 must be finished before
anyone else has an account.

### 1. Turn on the server pipeline

- [ ] Fix the best-set bug from [Server issue 15](https://github.com/jbaca0/WorkoutTracker.Server/issues/15).
      The issue is closed but the bug is still there, and its failing test blocks every deploy
      through the new pipeline. Likely fix: let `GetBestSetByEpleyAsync` exclude the workout being
      created, as `GetLatestExercisesForUserAsync` already does.
- [ ] Replace the current deploy workflow with the two workflows described above: one that builds,
      tests and deploys to dev, and one that promotes to production. Close Server PR 19 once they
      are ready, and carry over the parts of its `DEPLOYMENT.md` that still apply.
- [ ] Create the dev resource group, App Service plan and App Service.
- [ ] Set the dev app's settings:
  - `ASPNETCORE_ENVIRONMENT=Staging`
  - `ConnectionStrings__DefaultConnection=Data Source=/home/WorkoutTracker.db;Foreign Keys=True`.
    That path is otherwise set only for `Production`. Without it, the database would sit in the app
    folder, where a deploy could affect it.
  - its own `Jwt__Secret`, never production's
  - its own `AdminSeed__Email` and `AdminSeed__Password`
- [ ] Create an Azure identity that can deploy only to the dev app, with a federated credential for
      `repo:jbaca0/WorkoutTracker.Server:ref:refs/heads/master`. Production's existing credential
      already trusts that subject, so it should not need changing.
- [ ] Add the `DEV_` and `PROD_` variables and secrets to the Server repo. GitHub does not show saved
      secrets, so copy production's IDs from Azure.
- [ ] Merge the new workflows and check dev.
- [ ] Take a copy of the production database before the first promotion, then promote.

### 2. Split the admin console

- [ ] Add `staticwebapp.config.json` with a `navigationFallback` to `/index.html`. This fixes the
      404s and does not depend on anything else here.
- [ ] Fail the build when `VITE_SERVER_URL` is missing. Today it would silently call the wrong
      address.
- [ ] Make the server's allowed CORS origins configurable. They are hardcoded in `Program.cs`, so a
      dev admin console would be blocked. *On hold until you have settled the AdminClient setup.*
- [ ] Create a dev Static Web App, and build each site with its own `VITE_SERVER_URL` from
      `DEV_VITE_SERVER_URL` and `PROD_VITE_SERVER_URL` repository variables.

### 3. Install the mobile app without a cable

- [x] Join the Apple Developer Program ($99 per year) and sign up for EAS.
- [ ] Add a GitHub Actions workflow that runs lint and the Jest tests.
- [ ] Replace `app.json` with `app.config.ts` so dev builds get their own name and bundle ID, such
      as `com.jacobbaca.workouttracker.dev`. Otherwise dev and production overwrite each other on
      the phone.
- [ ] Add `eas.json` with a build profile for each environment.
- [ ] Build with EAS and install through TestFlight.

### 4. Make it safe for friends

- [ ] Take a fresh copy of the production database before any other change to it.
- [ ] Move from SQLite to a hosted database. Azure SQL's free offer is the leading option. EF Core
      migrations must be regenerated for the new provider, existing data copied across, and the
      result tested against a real database, because the current tests use an in-memory one.
- [ ] Set up automatic backups and test a restore.
- [ ] Move production off the Free F1 plan into a new, correctly named resource group. The API's
      address will change, so both clients need a rebuild.
- [ ] Decide how friends get accounts. Today only an admin can create one, and users cannot change
      or reset their own password.
- [ ] Invite friends as TestFlight external testers.

## Still to decide

| Question | Current leaning |
| --- | --- |
| Which hosted database? | Azure SQL free offer, one database per environment |
| Which paid plan for production? | Basic; check current pricing first |
| How do friends sign up? | Not decided |

## Related

- [ARCHITECTURE.md](ARCHITECTURE.md) covers the code structure. Its authentication section still
  describes session cookies; the apps now use JWT bearer tokens.
- [API_REFERENCE.md](API_REFERENCE.md) lists the endpoints.
