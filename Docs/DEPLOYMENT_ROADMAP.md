# Deployment Architecture and Roadmap

How WorkoutTracker is deployed today, the dev/production setup it is moving to, and the work left
to get there. Status as of 2026-12-29.

**Goal:** separate dev and production environments, installs without a cable, and an app that is
safe to hand to friends. The pipeline must also work on private repositories on GitHub Free, so the
same pattern can be reused in other projects.

## Where things stand

| Area | Status |
| --- | --- |
| Dev API | Up. The existing `WorkoutTracker-Server` is now the dev environment |
| Production environment | Does not exist yet |
| Server pipeline | Live since [Server PR 20](https://github.com/jbaca0/WorkoutTracker.Server/pull/20). Merges deploy to dev. Promoting is built but cannot run until production exists |
| Admin console | Up, and is the dev console. Merges deploy to it since [AdminClient PR 12](https://github.com/jbaca0/WorkoutTracker.AdminClient/pull/12). No production site yet |
| Mobile app | Merges build the dev app and send it to TestFlight since [MobileApp PR 15](https://github.com/jbaca0/WorkoutTracker.MobileApp/pull/15). The production app is on hold until a production server exists |
| Database | SQLite file on the App Service disk, no backups. It holds only temporary data |

## Architecture today

```mermaid
flowchart LR
    Mobile["MobileApp<br/>iOS, React Native"] -->|JWT| API
    Admin["AdminClient<br/>Static Web App, Free"] -->|JWT, subject to CORS| API
    subgraph RG["Dev resource group: WorkoutTracker-Dev"]
        Admin
        API["WorkoutTracker-Server<br/>App Service, Free F1"] --> DB[("SQLite file<br/>/home")]
    end
```

- Merging to the Server's `master` builds, tests and deploys to this server. Changes that only touch
  Markdown files do not deploy.
- There is no production yet. The mobile app and the admin console both use this server.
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
| The existing server becomes dev, and production is created new | It is already in a resource group named `WorkoutTracker-Dev`, and its data is temporary |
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
| Promote to production | Run by hand from the Actions tab, giving the number of the run to release | The run came from `master`, passed its tests and deployed to dev |

- Merging updates dev and stops there. Production changes only when you run the promote workflow.
- Promoting deploys the build saved by the chosen run. Nothing is rebuilt.
- To roll back, promote an older run. Builds are saved for 30 days. This does not undo database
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
- Private repositories on GitHub Free share 2,000 Actions minutes a month. Merges that only touch
  Markdown files are already skipped. Shorten how long builds are saved if storage runs low.

### How an admin console change reaches dev

Pull requests are linted and built, and nothing deploys. Merging to `main` lints, builds and deploys
to the dev site, then checks that the site serves the new commit. There are no automated tests yet.

Azure identifies the site by the filename of the workflow it generated, so that file must not be
renamed. The server address is baked into each build, so production will need its own build of the
same commit.

### How a mobile change reaches a phone

Pull requests are linted, type checked, tested and bundled. Merging to `main` has EAS build the dev
app and send it to TestFlight. Once a dev build looks good on a phone, run **Promote to production**
with its TestFlight build number, and EAS builds the production app from the same commit.

The server address is baked into each build, so production is a new build rather than the same file.
None of this needs a public repository. The Expo free plan allows 15 iOS builds a month, and each merge
and each promotion uses one. Setup steps are in the MobileApp's `DEPLOYMENT.md`.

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

Dev, done on 2026-12-27:

- [x] Fix the best-set bug from [Server issue 15](https://github.com/jbaca0/WorkoutTracker.Server/issues/15),
      whose failing test would have blocked every deploy.
- [x] Replace the old deploy workflow with one that builds, tests and deploys to dev, and one that
      promotes to production.
- [x] Use the existing server and its Azure identity as dev, and add the `DEV_` variables and secrets.
- [x] Merge and confirm the first deploy to dev.

Production:

- [ ] Create the production resource group, App Service plan and App Service. Free F1 is enough to
      prove that promoting works.
- [ ] Set the production app's settings: its own `Jwt__Secret`, never dev's, and its own
      `AdminSeed__Email` and `AdminSeed__Password`. The database starts empty, so nobody can log in
      without the admin account.
- [ ] Create an Azure identity that can deploy only to the production app, with a federated
      credential for `repo:jbaca0/WorkoutTracker.Server:ref:refs/heads/master`.
- [ ] Add the `PROD_` variables and secrets to the Server repo.
- [ ] Promote a run that reached dev, and check production.
- [ ] Delete the three old `AZUREAPPSERVICE_` secrets from the Server repo. Nothing uses them now.

The Server's [DEPLOYMENT.md](https://github.com/jbaca0/WorkoutTracker.Server/blob/master/DEPLOYMENT.md)
lists every setting.

### 2. Split the admin console

- [x] Add `staticwebapp.config.json` with a `navigationFallback` to `/index.html`, so refreshing a
      page no longer returns 404.
- [x] Fail the build when `VITE_SERVER_URL` is missing.
- [x] Lint and build pull requests, and check the live site after each deploy to dev.
- [x] Keep the existing site as dev, built with `DEV_VITE_SERVER_URL`.
- [ ] Add a test runner and run the tests on pull requests
      ([AdminClient issue 9](https://github.com/jbaca0/WorkoutTracker.AdminClient/issues/9)).
- [ ] Make the server's allowed CORS origins configurable. They are hardcoded in `Program.cs`, so a
      second admin console would be blocked. *On hold until you have settled the AdminClient setup.*
- [ ] Create a production Static Web App, and build it with a `PROD_VITE_SERVER_URL` repository
      variable.

### 3. Install the mobile app without a cable

- [x] Join the Apple Developer Program ($99 per year) and sign up for EAS.
- [x] Add a GitHub Actions workflow that runs lint, type checks and the Jest tests.
- [x] Replace `app.json` with `app.config.ts` so dev builds get their own name and bundle ID, such
      as `com.jacobbaca.workouttracker.dev`. Otherwise dev and production overwrite each other on
      the phone.
- [x] Add `eas.json` with a build profile for each environment.
- [x] Create the EAS project, do the first dev build by hand, and add the `EXPO_TOKEN` secret.
- [x] Merge, so that EAS builds the dev app and sends it to TestFlight.
- [ ] Install the dev app on a phone through TestFlight.
- [ ] Release the production app. *On hold until there is a production server.* Production builds fail
      until `eas.json` has that server's address, and submitting needs a production `ascAppId`.

### 4. Make it safe for friends

- [ ] Move from SQLite to a hosted database. Azure SQL's free offer is the leading option. EF Core
      migrations must be regenerated for the new provider and tested against a real database, because
      the current tests use an in-memory one. Copy across any production data worth keeping.
- [ ] Set up automatic backups and test a restore.
- [ ] Move production from the Free F1 plan to a paid one.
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
