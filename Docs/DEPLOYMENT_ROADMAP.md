# Deployment Architecture and Roadmap

How WorkoutTracker is deployed today, the dev/production setup it is moving to, and the work left
to get there. Status as of 2026-12-26.

**Goal:** separate dev and production environments, installs without a cable, and an app that is
safe to hand to friends.

## Where things stand

| Area | Status |
| --- | --- |
| Production API | Up. `/monitoring/status` returns 200 |
| Dev environment | Does not exist yet |
| Server pipeline | Written, in draft: [Server PR 19](https://github.com/jbaca0/WorkoutTracker.Server/pull/19). Not mergeable until step 1 below is done |
| Admin console | Up, but refreshing or opening any URL other than `/` returns 404 |
| Mobile app | Installed over a cable from a Mac. No cloud builds or TestFlight |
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
| Approval happens in GitHub, not Azure | It ties each release to a commit and keeps a history |

### How a server change reaches production

```mermaid
flowchart LR
    PR["Pull request<br/>build + test"] --> Merge["Merge to master"] --> Build["Build once<br/>+ test"] --> DevD["Deploy to dev<br/>automatic"] --> Gate{"You approve"} --> ProdD["Deploy the same<br/>build to production"]
```

Merging updates dev. Production changes only when you approve the run in GitHub Actions.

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
- [ ] Create the dev resource group, App Service plan and App Service.
- [ ] Set the dev app's settings: its own `Jwt__Secret` (never production's), and
      `ASPNETCORE_ENVIRONMENT=Staging`.
- [ ] Create `dev` and `production` environments in the Server repo's GitHub settings, with the
      variables and secrets listed in that PR's `DEPLOYMENT.md`.
- [ ] On `production`, add yourself as required reviewer and allow deploys only from `master`.
- [ ] Add Azure federated credentials for the new pipeline. The existing one trusts only
      `ref:refs/heads/master`, but jobs that use a GitHub environment identify themselves by
      environment name, so the Azure login fails without these subjects:
  - `repo:jbaca0/WorkoutTracker.Server:environment:dev`
  - `repo:jbaca0/WorkoutTracker.Server:environment:production`
- [ ] Merge the pull request, check dev, then approve production.

### 2. Split the admin console

- [ ] Add `staticwebapp.config.json` with a `navigationFallback` to `/index.html`. This fixes the
      404s and does not depend on anything else here.
- [ ] Fail the build when `VITE_SERVER_URL` is missing. Today it would silently call the wrong
      address.
- [ ] Make the server's allowed CORS origins configurable. They are hardcoded in `Program.cs`, so a
      dev admin console would be blocked. *On hold until you have settled the AdminClient setup.*
- [ ] Create a dev Static Web App and set `VITE_SERVER_URL` per GitHub environment.

### 3. Install the mobile app without a cable

- [ ] Join the Apple Developer Program ($99 per year). This is separate from Azure.
- [ ] Replace `app.json` with `app.config.ts` so dev builds get their own name and bundle ID, such
      as `com.jacobbaca.workouttracker.dev`. Otherwise dev and production overwrite each other on
      the phone.
- [ ] Add `eas.json` with a build profile for each environment.
- [ ] Build with EAS and install through TestFlight.

### 4. Make it safe for friends

- [ ] Take a copy of the production database now, before any other change to it.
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
