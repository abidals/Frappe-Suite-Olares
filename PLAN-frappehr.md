# PLAN — Frappe Suite on Olares

Context, design and runbook for maintaining, upgrading and troubleshooting
this chart. Keep this file updated whenever the chart changes.

## Identity

| Field | Value |
| --- | --- |
| App name / id | `frappehr` |
| Chart version | `1.1.1` |
| Included apps | ERPNext 16.64.0, Frappe HR 16.61.0, CRM 16.10.0, Helpdesk 16.3.0, Wiki 3.7.0, Insights 3.52.1, Telephony 0.0.1 |
| App version | `16.64.0` |
| Base image | `frappe/erpnext:v16.64.0` (official, multi-arch) |
| Pinned sources | HRMS `v16.61.0`; CRM `v16.10.0`; Helpdesk `v16.3.0`; Wiki `v3.7.0`; Insights `v3.52.1`; Telephony `ce3eed5` |
| Published image | `ghcr.io/abidals/frappehr:v16.64.0-suite-r3` (multi-arch) |
| Database image | `mariadb:11.8.10` (official, multi-arch) |
| Cache/queue image | `redis:7.4.12-alpine` (official, multi-arch) |
| Architectures | `amd64`, `arm64` |
| Category / tags | `workspace` / `erp`, `hr`, `crm`, `helpdesk`, `wiki`, `analytics` |
| Submitter | `abidals` |
| Repo | https://github.com/abidals/Frappe-HR-Olares |
| Upstream sources | https://github.com/frappe (erpnext, hrms, crm, helpdesk, wiki, insights, telephony) |
| Docs | https://docs.frappe.io |

## Architecture

```
Olares public entrance (:8080)
        |
        v
/login?redirect-to=/hub -> /hub (shared portal)
        |
        +--> /app, /desk, /hrms, /crm, /helpdesk, /wiki-app, /insights
        |
        v
Service frappehr:8080
        |
        v
Deployment frappehr (1 replica, strategy Recreate)
  init-permissions (beclab/aboveos-busybox, root; non-recursive chown)
  init-frappehr    (frappehr image, uid 1000; config, site creation, all app install, migrate)
  frontend         (frappehr image, nginx, uid 1000, :8080)
  backend          (frappehr image, gunicorn, uid 1000, :8000)
  flow-server      (frappehr image, bench flow-server serve, UDS + callbacks)
  websocket        (frappehr image, node socketio, uid 1000, :9000)
  queue-short      (frappehr image, bench worker, uid 1000)
  queue-long       (frappehr image, bench worker, uid 1000)
  scheduler        (frappehr image, bench schedule, uid 1000)
        |
        +--> /home/frappe/frappe-bench/sites <- Data/frappehr/sites
        +--> /home/frappe/frappe-bench/logs  <- Data/frappehr/logs
        +--> /data                           <- Data/frappehr (password file)
        +--> /tmp                            <- emptyDir

Service frappehr-mariadb:3306
        |
        v
Deployment frappehr-mariadb (1 replica, Recreate)
  init-permissions (beclab/aboveos-busybox, root)
  mariadb          (mariadb:11.8.10, uid 1000)
        +--> /data/mariadb                   <- Data/frappehr/mariadb
        +--> /data/secrets/db-root-password  <- generated once, kept with data

Service frappehr-redis:6379
        |
        v
Deployment frappehr-redis (1 replica, Recreate)
  init-permissions (beclab/aboveos-busybox, root)
  redis            (redis:7.4.12-alpine, uid 1000, AOF)
        +--> /data/redis                     <- Data/frappehr/redis

CronJob frappehr-site-backup (daily 03:00, no mesh/Linkerd sidecars)
        +--> bench --site frappehr.local backup --with-files
        +--> Data/frappehr/sites/frappehr.local/private/backups, 14-day retention
```

## Components

- **Deployment `frappehr`** — one pod running the frontend, backend, websocket,
  two workers and the scheduler, all sharing `Data/frappehr/sites`. All
  containers run as uid/gid 1000. `spec.replicas` is wired to
  `.Values.workloads.frappehr.replicaCount` so Olares install/suspend/resume
  works. The workload name is `{{ .Release.Name }}`, which is `frappehr` for
  this app and satisfies the multi-install check.
- **Deployment `frappehr-mariadb`** — MariaDB 11.8 with the data directory on
  `Data/frappehr/mariadb`. `Recreate` strategy so one writer owns the data
  directory and hostPath rolling updates are avoided.
- **Deployment `frappehr-redis`** — Redis 7.4 with AOF persistence on
  `Data/frappehr/redis`. Used for cache (DB 0), queue (DB 1) and socketio
  pub/sub (DB 2).
- **Service `frappehr`** — port 8080; the entrance host is `frappehr` and the
  Olares platform derives the real public URL (for example
  `xxxxxxxx.<zone>`). The entrance is public and Frappe HR performs login.
- **Service `frappehr-mariadb`** and **Service `frappehr-redis`** — cluster
  internal only, not exposed as entrances.
- **ConfigMap `<release>-scripts`** — `init-data-dirs.sh` (permissions and
  password generation) and `init-frappehr.sh` (Frappe global config, first-run
  site creation, ERPNext/HR/Telephony/CRM/Helpdesk/Wiki/Insights install,
  migration, scheduler and security settings).
- **Secret `<release>-auth`** — the Administrator email and password from the
  install screen. Marked `helm.sh/resource-policy: keep`.
- **Hub page `/hub`** — served by the image from the HRMS www directory. It
  checks for a logged-in session, lists the installed apps with links, and is
  set as the Website Settings home page.
- **CronJob `frappehr-site-backup`** — daily `bench` backup with files, 14-day
  retention. The pod template sets `gateway.olares.io/shared-caller-outbound:
  "false"` and `linkerd.io/inject: disabled` so Olares does not inject the
  Linkerd/mesh sidecars that previously kept the Job running after the backup
  finished. A 30-minute `activeDeadlineSeconds` and one-hour
  `ttlSecondsAfterFinished` bound failures and clean up old Jobs. Not part of
  `workloadReplicas` (it is not replica-controlled).

## Key decisions

1. **Official upstream base image, not a fork.** `frappe/erpnext:v16.64.0`
   is public and multi-arch (amd64, arm64). The chart's only custom image is a
   thin layer that adds the pinned suite apps, so anyone can pull it without a
   private registry.
2. **Pin app branches, not develop.** CRM and Helpdesk use their `version-16`
   tags; HRMS uses `v16.61.0`; Wiki and Insights use their release tags
   (`v3.7.0`, `v3.52.1`); Telephony uses an exact `develop` commit that
   declares support for Frappe 16. This avoids pulling Frappe 17 development
   code into an ERPNext 16 site.
3. **Install in dependency order.** ERPNext first, then Frappe HR, Telephony,
   CRM, Helpdesk, Wiki and Insights. Helpdesk declares
   `required_apps = ["frappe/telephony"]`, so Telephony must be present before
   it. The init script also verifies every app on an existing volume and
   installs any missing one.
4. **Bundled MariaDB, not system middleware.** Frappe needs a MariaDB root
   account to create the site database, uses `utf8mb4`, and needs specific
   server configuration. The Olares system MariaDB middleware is a managed
   service that does not expose root and may not accept these server flags.
   Bundling MariaDB keeps site creation and migrations working and keeps the
   database inside the app's own data volume.
5. **Bundled Redis, not system middleware.** Frappe uses Redis for cache,
   RQ background jobs and socket.io pub/sub. The Olares system Redis is
   Kvrocks; bundling the exact upstream Redis version avoids compatibility
   surprises and keeps queue state with the app.
6. **Database data on the app data volume.** MariaDB data, site files, Redis
   AOF, backups and the database root password all live under
   `Data/frappehr`. A normal uninstall keeps that directory, and a reinstall
   reuses it. This is the primary protection against losing the database on
   reinstall/upgrade.
7. **Root password generated once and kept with the data.** The password is
   written to `Data/frappehr/secrets/db-root-password` on first start. This
   survives namespace deletion and reinstall, so the existing MariaDB data
   remains usable. The file is mode 0600 and owned by uid 1000.
8. **Admin credentials at install.** No default `admin/admin`. The site is
   created with the email and password from the install screen; later starts
   do not overwrite a password the user has changed.
9. **Invite-only access.** The entrance is public so the login page is
   reachable, but `disable_signup` is set in the site config and in Website
   Settings. Administrators add or invite users from Frappe HR.
10. **Scheduler enabled.** `bench new-site` disables the scheduler by default.
    The init script runs `bench --site ... enable-scheduler` so leave
    allocations, payroll reminders and other scheduled jobs run.
11. **Large files and long requests.** `options.apiTimeout: 0`, nginx
    `CLIENT_MAX_BODY_SIZE=2g`, `PROXY_READ_TIMEOUT=3600`, and Frappe
    `max_file_size=2147483648` (2 GiB). This covers normal attachments, CVs,
    payroll exports and backup downloads without the 15-second entrance proxy
    cutoff.
12. **No preconfigured AI provider.** Frappe's built-in Flow assistant is
    served at `/flow` and its daemon runs in the `flow-server` sidecar. The
    chart does not wire the Olares Router or store a provider credential; the
    user adds a Flow Provider/Model and any base URL in the app.
13. **One portal, one Olares entrance.** The root URL redirects to login with
    `redirect-to=/hub`; the Hub lists the installed apps. There are no separate
    Olares apps or entrances for CRM, Helpdesk, Wiki or Insights, and all apps
    share the same login, database and backups.
14. **Pinned multi-app asset build.** The assets stage builds every custom app
    with `bench build --apps`, filters `assets.json` to those app namespaces,
    and merges them into the target base image without replacing the target's
    frappe/erpnext asset hashes. The final stage installs the apps and copies
    their public assets and generated `www` pages.
15. **Frappe Suite is not used yet.** Frappe Suite (Drive/Writer/Sheets/
    Slides/Meet/Mail/Calendar) is still WIP and brings mail/video services and
    a different data model. The chart keeps separate, version-pinned apps and
    does not install the standalone Drive/Mail/Meet apps.
16. **Sandboxed by default.** Only the frontend Service is exposed through an
    entrance. MariaDB and Redis are ClusterIP-only. Containers are non-root,
    drop all capabilities, disable privilege escalation, and use the default
    seccomp profile. Outbound traffic is limited to SMTP 465/587.

## Image build

The image is built from `image/Dockerfile`:

- **`assets` stage** — runs on the build platform (`$BUILDPLATFORM`), installs
  the pinned apps with `--skip-assets`, builds the custom app bundles with
  `bench build --apps "hrms,telephony,crm,helpdesk,wiki,insights"`, and keeps
  only those apps' entries in `assets.json`/`assets-rtl.json`. This stage is
  native, so esbuild never runs under QEMU when cross-building.
- **Final stage** — runs on the target platform, installs the same pinned apps
  with `--skip-assets` (Python dependencies only), copies the prebuilt public
  and `www` assets plus the Hub page, and symlinks each app under `assets/`.
  The target base image's frappe/erpnext assets and hashes stay intact.
- **`BENCH_DISABLE_UV=1`** — `uv` crashes under QEMU emulation on some hosts.
  The build uses pip, which is slower but reliable on both native and emulated
  platforms. It is set as an `ENV` so every `bench` command in the `RUN` uses
  it, not just the first one.
- **Asset manifest merge** — the base image's `assets.json` and
  `assets-rtl.json` are merged with the custom apps' entries. CRM/Helpdesk/
  Wiki frontends mostly ship their own hashed Vite assets under
  `/assets/<app>/`; Insights/HRMS also add bundle entries.

Build and push:

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --push \
  -t ghcr.io/abidals/frappehr:v16.64.0-suite-r3 \
  -t ghcr.io/abidals/frappehr:latest \
  -f image/Dockerfile image
```

The GHCR package must be **public** for unauthenticated Olares pulls. GitHub
does not expose package visibility in its REST API; set it once in
**GitHub → profile → Packages → frappehr → Package settings → Danger Zone →
Change visibility → Public**.

The workflow template `image/github-actions-build-image.yml` can rebuild the
image on GitHub Actions. To use it, copy it to
`.github/workflows/build-image.yml` in a repository where the pushing token
has workflow scope. The workflow uses `GITHUB_TOKEN` and needs
`packages: write`.

## Storage and persistence semantics

- `appData` is `Data/frappehr` (JuiceFS, backed up, cross-node).
- `sites` holds `common_site_config.json`, the site directory, attachments,
  site encryption key and backups. It is mounted at
  `/home/frappe/frappe-bench/sites`.
- `mariadb` is the MariaDB datadir, mounted through `--datadir=/data/mariadb`.
- `redis` is the Redis working directory with AOF.
- `secrets/db-root-password` is the MariaDB root credential. It is the one
  file that must not be separated from `mariadb`.
- `logs` holds Frappe logs and is retained for troubleshooting.
- `appData` is retained on a normal uninstall and cleared only with
  `market uninstall --delete-data`.

## Backup and restore

Backups are automatic and use Frappe's own backup command, so the database and
attachments are captured together:

```bash
bench --site frappehr.local backup --with-files
```

The CronJob runs daily at 03:00 and prunes backups older than 14 days. To force
one, run the command inside the app container. The backup Job deliberately
excludes the Olares mesh/Linkerd sidecars; without that, the sidecars stay
running after the backup finishes and the Job never reaches `Completed`,
blocking every later run under `concurrencyPolicy: Forbid`. The Job also has a
30-minute deadline and one-hour TTL cleanup as a safety net.

Restore (manual, admin operation):

1. Take a fresh backup of the current state.
2. Stop write traffic (for example, stop the app from Market).
3. Run `bench --site frappehr.local restore <sql.gz> --with-private-files ...
   --with-public-files ...` with the files from the chosen backup.
4. Start the app and verify login, attachments, payroll and reports.

The MariaDB datadir itself is also persistent. Keep an off-device copy of the
backups for disaster recovery; a persistent volume on the same device is not a
backup.

## Upgrade runbook

### Chart / metadata change

1. Edit `frappehr/` files.
2. Bump `Chart.yaml` `version` and `OlaresManifest.yaml` `metadata.version`
   together (patch bump by default).
3. `olares-cli chart lint ./frappehr`.
4. `olares-cli chart package ./frappehr -o dist`.
5. `olares-cli market upload dist/frappehr-<new>.tgz`.
6. `olares-cli market upgrade frappehr -s upload --version <new> --watch`.
7. Verify login, `/hub`, each app route, an attachment upload/download, a
   leave request, a salary slip and that `Data/frappehr/mariadb` and
   `Data/frappehr/sites` are still present.

### Suite app version change

1. Read the release notes for the target app version.
2. Take a backup first.
3. Update the matching argument in `image/Dockerfile` and
   `image/github-actions-build-image.yml` (`HRMS_VERSION`, `CRM_VERSION`,
   `HELPDESK_VERSION`, `TELEPHONY_COMMIT`, `WIKI_COMMIT` or
   `INSIGHTS_COMMIT`), plus `image.tag`.
4. Rebuild and push the multi-arch image.
5. Bump the chart version and follow the chart upgrade steps.
6. The init script runs `bench migrate` on startup. Watch `init-frappehr`,
   `backend` and `scheduler` logs until all apps respond.
7. Check every app's Frappe range. CRM/Helpdesk/LMS/Education use `version-16`;
   Wiki/Insights/Telephony declare Frappe 16 support on `develop` at the pinned
   commits.

### Base ERPNext version change

1. Read the ERPNext and Frappe release notes.
2. Take a backup.
3. Update `ERPNEXT_VERSION` in `image/Dockerfile` and the workflow template,
   and update the image tag in `values.yaml`.
4. Rebuild and push the image, bump the chart, and upgrade.
5. Verify that every pinned app still supports the new Frappe/ERPNext version
   before shipping.

### Major version (e.g. 16 -> 17)

Frappe/ERPNext and the suite apps major upgrades are not a simple image swap.
Follow the official upgrade path, keep a backup, and test on a copy before
touching production. MariaDB major upgrades use `MARIADB_AUTO_UPGRADE=1`; verify the
release notes first and take a backup before changing the MariaDB image tag.

## Testing checklist

Checked items were verified on 1.1.1 on 2026-12-05 (amd64, Olares 1.12.8).
The suite install was upgraded from 1.0.5 with data kept. Unchecked items still
need a run, preferably after the setup wizard is completed.

- [x] `olares-cli chart lint ./frappehr` passes.
- [x] Image pulls anonymously from `ghcr.io/abidals/frappehr:v16.64.0-suite-r3`.
- [x] Pods reach `Running`: `frappehr` 8/8, `frappehr-mariadb` 3/3,
      `frappehr-redis` 3/3.
- [x] `init-frappehr` completes and logs `Frappe HR initialization complete`.
- [x] Login page loads at the app URL.
- [x] Administrator login with the install-provided email/password succeeds.
- [x] The Frappe login page, Desk and Frappe HR PWA login page load with all
      of their CSS/JS bundles (no 404s) and correctly sized logos on amd64.
- [x] The root URL redirects to login with `redirect-to=/hub`; after login it
      opens `/hub` with a card for every installed app.
- [x] CRM (`/crm` -> setup), Helpdesk (`/helpdesk`), Wiki (`/wiki-app`) and
      Insights (`/insights`) render with no console errors or failed requests;
      the Desk app switcher lists all apps.
- [x] No Socket.IO `Invalid origin` errors in the browser console; realtime
      connects through the public hostname.
- [x] `bench --site frappehr.local list-apps` shows frappe, erpnext, hrms,
      telephony, crm, helpdesk, wiki and insights.
- [x] Setup wizard completes and a company is created.
- [ ] An Employee is linked to a user and the Frappe HR PWA dashboard loads
      for that employee.
- [x] Upload and download attachments: 5 MiB and 100 MiB files were uploaded
      and downloaded through the public entrance with matching SHA-256 digests.
- [x] Public signup is disabled on the login page.
- [x] Scheduler is enabled (`bench --site frappehr.local scheduler status`).
- [x] Restart the app (stop/resume): site, login, attachments and backups
      persist.
- [x] Upgrade the chart from 1.0.0 to 1.0.1, 1.0.5 and 1.1.1: site,
      database, attachments, installed apps and backups persist.
- [x] Uninstall with app data kept and reinstall 1.0.1: site, database,
      Administrator login, attachments and backups persist.
- [x] Scheduled `frappehr-site-backup` Job reaches `1/1 Complete` with only
      the `backup` container (no Linkerd/mesh sidecars) and produces a database
      dump plus files tarballs; the manual command also works.
- [x] `Data/frappehr/secrets/db-root-password` is present (0600, uid 1000)
      after stop/resume and after reinstall.
- [x] No MariaDB/Redis port is reachable from outside the cluster: both
      Services are default ClusterIP and the manifest exposes only the
      frontend entrance.

### Verification log

- 2026-12-03: 1.0.1 installed from the uploaded chart; all pods `Running`,
  `/hrms` and `/login` return 200, signup disabled and scheduler enabled.
- 2026-12-03: 5 MiB and 100 MiB attachment round-trips through
  `https://<app-host>/api/method/upload_file` succeeded and SHA-256 matched;
  the test File records were deleted afterwards.
- 2026-12-03: manual `bench backup --with-files` produced a 1.2 MiB database
  dump plus public and private file tarballs.
- 2026-12-03: a pre-uninstall ToDo record and the backup files were still
  present after a full uninstall (data kept) and reinstall; the original
  Administrator password still logged in.
- 2026-12-03: 1.0.3 on amd64: login CSS/JS all return 200, the login logo is
  32x32, the Desk sidebar and logos render, and Playwright reports zero
  console errors and zero failed requests. The Frappe HR PWA login page also
  renders; the Administrator cannot enter the PWA because it has no linked
  Employee, which is expected.
- 2026-12-05: 1.0.5 backup fix verified: the new `frappehr-site-backup`
  Job completed `1/1` in 5 seconds, its pod had only the `backup` container
  (no Linkerd/mesh sidecars), and it wrote a 1.3 MiB database dump plus public
  and private file tarballs. The previously stuck `frappehr-backup-29939220`
  Job was removed by renaming the CronJob; the schedule was restored to the
  daily 03:00 run.
- 2026-12-19: 1.1.4 upstream refresh verified on `my@le3p.com` (amd64):
  image `v16.64.0-suite-r3`, pod 9/9; site apps frappe 16.67.1, ERPNext
  16.64.0, HRMS 16.61.0, CRM 16.10.0, Helpdesk 16.3.0, Wiki 3.7.0 and
  Insights 3.52.1; Hub and all app routes render with zero console errors and
  zero failed requests; the Flow daemon runs; `latest` re-tagged to r3.
- 2026-12-10: 1.1.3 fixed the Flow sidecar crash after a stop/start: stale
  `daemon.pid` made `serve` call `ps`, which is absent from the image. The
  sidecar now removes the runtime PID and socket before launching `serve`.
  A real stop/start test reached 9/9 containers, and `bench flow-server status`
  reports the site with a live socket.
- 2026-12-06: 1.1.2 fixed Flow's missing daemon after a pod restart: the
  `flow-server` sidecar is running, `/home/frappe/frappe-bench/flow-server/flow.sock`
  exists, and `bench flow-server status` reports `frappehr.local`. A test chat
  reached the selected model and returned an assistant reply after correcting
  the Flow Model ID to the provider-qualified
  `custom_openai/lmsnateq/qwen4-35b-a3b-mlx-serve`.
- 2026-12-05: 1.1.1 suite verified on amd64: upgraded from 1.0.5 with data
  kept. `list-apps` shows all eight apps; `/hub`, CRM, Helpdesk, Wiki
  (`/wiki-app`), Insights, HR and Desk render with zero console errors and zero
  failed requests; root login lands on `/hub`; a manual backup after install
  produced a 1.6 MiB database dump plus file archives.

## Known limitations / future work

- One site (`frappehr.local`) per install. Multi-site hosting is not exposed.
- The Administrator password is set only when the site is first created. On
  reinstall, the existing site keeps the password it already has; the install
  dialog value does not reset it. Reinstall with the original credential or
  reset it with `bench --site frappehr.local set-admin-password`.
- Single backend pod with fixed workers (`GUNICORN_WORKERS=2`). For a larger
  team, raise the worker count or split workers into separate Deployments;
  keep the same `sites` volume and Recreate strategy.
- Redis is a single instance shared by cache, queue and socketio (DBs 0/1/2).
  For higher throughput, split cache and queue into separate instances.
- No read-only root filesystem: the upstream image writes nginx runtime config
  and Frappe logs/caches. The containers are still non-root with all
  capabilities dropped.
- Restore is a manual admin procedure; there is no in-app restore button.
- Backup files live on the same app volume; there is no offsite copy or
  restore drill yet.
- The backup Job depends on the Olares `shared-caller-outbound` escape label
  to keep mesh/Linkerd sidecars out. If a future Olares release changes that
  behavior, the Job may fail again; the deadline and TTL prevent it from
  blocking future runs indefinitely.
- Running six apps in one 3 GiB backend limit is intentional for a small team;
  Insights and many concurrent users can require more memory. Raise the
  backend limit or split services if the pod gets OOM-killed.
- CRM and Helpdesk email ingestion/sending still needs an Email Account or
  SMTP/IMAP setup; telephony is only the dependency, not a configured phone
  system.
- Wiki's app route is `/wiki-app` (the Hub links there); `/wiki` is not a
  public route.
- Insights is pinned to the `v3.52.1` tag (its own 3.x versioning, independent
  of the v16 line). Re-test before changing that pin.
- The Hub page is a small custom page in the image, not an upstream Frappe
  app; keep it updated when apps or routes change.
- Frappe Suite (Drive/Writer/Sheets/Slides/Meet/Mail/Calendar) is not included.
  It remains WIP and needs mail/video services.
- No automated CI in the repo yet. The workflow template is ready but must be
  added to `.github/workflows/` by a token with workflow scope.
- The GHCR package must be made public manually; GitHub has no API for package
  visibility.
- Frappe HR's built-in email needs SMTP configuration after install. Only
  ports 465 and 587 are allowed out of the sandbox.
- No local AI integration (see key decision 12).

## Security review notes

- The public entrance only reaches the nginx frontend. MariaDB and Redis have
  no entrance and no NodePort.
- The database root password is not in a ConfigMap, values file or environment
  literal; it lives in a 0600 file on the private app data volume and is read
  by the MariaDB entrypoint via `MARIADB_ROOT_PASSWORD_FILE`.
- The Administrator password is stored in a Kubernetes Secret, not in the
  chart or app data.
- The only root container is the trusted `beclab/aboveos-busybox` permissions
  init container. It performs non-recursive `chown` only.
- No `chown -R` at runtime. No privileged or host-network containers. No
  cluster RBAC objects.
- Outbound ports are limited to SMTP 465/587.
- Uploads are size-limited and the entrance proxy timeout is disabled only to
  allow legitimate long requests; nginx still enforces a 2 GiB body limit.
- No registry credentials, tokens or server hostnames are stored in this repo.
  The image is pulled publicly; the chart contains no pull secret.

## File map

```
README.md                            user-facing install/upgrade/backup docs
PLAN-frappehr.md                     this file
LICENSE                              MIT for the chart
icon.png                             current tile icon (HR logo; update for suite branding)
screenshots/                         current HR screenshots (repo copies)
image/Dockerfile                     multi-arch image build
image/hub/                           /hub portal (hub.py + hub.html)
image/github-actions-build-image.yml GitHub Actions workflow template
frappehr/Chart.yaml                  chart metadata
frappehr/values.yaml                 image, replica and backup defaults
frappehr/OlaresManifest.yaml         Olares app manifest and listing metadata
frappehr/templates/                  deployments (including flow-server), services, scripts, backup
```

## Operational commands

```bash
olares-cli profile list
olares-cli market status frappehr -s upload
olares-cli cluster pod list -n frappehr-<owner>
olares-cli cluster container logs frappehr-<owner>/<pod>/init-frappehr
olares-cli cluster container logs frappehr-<owner>/<pod>/backend
olares-cli cluster container logs frappehr-<owner>/<pod>/mariadb
olares-cli settings apps list
```

## Change log

| Chart | App | Date | Notes |
| --- | --- | --- | --- |
| 1.1.4 | 16.64.0 | 2026-12-19 | Refresh every upstream app to its latest v16-line release: ERPNext 16.64.0, HRMS 16.61.0, CRM 16.10.0, Wiki 3.7.0, Insights 3.52.1 and Telephony commit `ce3eed5`; image `v16.64.0-suite-r3` |
| 1.1.3 | 16.62.0 | 2026-12-10 | Clear the Flow daemon's stale `daemon.pid`/socket before the sidecar starts, fixing the `ps: not found` crash loop after stop/start; image unchanged at `v16.62.0-suite-r2` |
| 1.1.2 | 16.62.0 | 2026-12-06 | Run the built-in Flow agent daemon as a sidecar sharing `/home/frappe/frappe-bench/flow-server` with the backend, fixing `flow server unreachable` after a pod restart; image unchanged at `v16.62.0-suite-r2` |
| 1.1.1 | 16.62.0 | 2026-12-05 | Fix the Hub Wiki link to `/wiki-app`; image `v16.62.0-suite-r2` |
| 1.1.0 | 16.62.0 | 2026-12-05 | Add CRM 16.7.0, Helpdesk 16.3.0, Wiki 3.6.0 and Insights 3.50.0-dev on the same site, install Telephony as Helpdesk's dependency, add the `/hub` portal and set it as the home page; image `v16.62.0-suite-r1` (internal) |
| 1.0.5 | 16.60.2 | 2026-12-05 | Keep Olares mesh/Linkerd sidecars out of the backup Job, add `activeDeadlineSeconds`/`ttlSecondsAfterFinished`, and rename the CronJob to `frappehr-site-backup`; scheduled backup completes `1/1` instead of hanging. Image unchanged at `v16.60.2-r4` |
| 1.0.4 | 16.60.2 | 2026-12-05 | Internal validation build with a 5-minute backup schedule used to prove the sidecar fix; not published |
| 1.0.3 | 16.60.2 | 2026-12-03 | Forward the public scheme/Host as the Socket.IO Origin and point the realtime service at `127.0.0.1:8000`, removing the `Invalid origin` error; image tag `v16.60.2-r4` |
| 1.0.2 | 16.60.2 | 2026-12-03 | Keep each target architecture's built Frappe/ERPNext assets and merge only the HRMS bundles, fixing missing website/login/desk CSS on amd64; image tag `v16.60.2-r3` |
| 1.0.1 | 16.60.2 | 2026-12-03 | Copy the generated `hrms/www/hrms.html` and `roster.html` from the asset stage so `/hrms` renders; image tag `v16.60.2-r2` |
| 1.0.0 | 16.60.2 | 2026-12-03 | Initial self-hosted Frappe HR 16 chart with ERPNext 16 base, bundled MariaDB 11.8 and Redis 7.4, persistent data, daily backups, public login, invite-only signup and multi-arch image |
