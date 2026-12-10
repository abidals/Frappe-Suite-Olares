# Frappe Suite on Olares

A self-hosted Frappe Suite for [Olares](https://olares.com): ERPNext 16,
Frappe HR 16, Frappe CRM, Frappe Helpdesk, Frappe Wiki and Frappe Insights
on one Frappe site, behind one login and one Olares entrance. A shared `/hub`
page lists every installed app so users do not need separate links.

This is an independent chart, not the ERPNext build shipped in the Olares
Market. It is designed to be installed on any Olares instance (amd64 or arm64)
and published from your own GitHub repository.

## What you get

- ERPNext 16.62.0: accounting, selling, buying, stock, manufacturing,
  projects, assets, quality and support
- Frappe HR 16.60.2: employees, shifts, attendance, leave, expenses,
  recruitment, performance, payroll and tax
- Frappe CRM 16.7.0: leads, deals, contacts, organisations and pipeline
- Frappe Helpdesk 16.3.0: tickets, SLAs, teams and a customer portal
- Frappe Wiki 3.6.0: internal documentation, spaces and search
- Frappe Insights 3.50.0-dev: data sources, queries, charts and dashboards
- `telephony` 0.0.1 as the Helpdesk dependency (not a separate user app)
- A shared `/hub` portal with one card per installed application
- MariaDB 11.8 for the site database
- Redis 7.4 for cache, background jobs and realtime websocket messages
- Persistent site files, attachments, MariaDB data and Redis queue in the app
  data volume
- Daily site backup (database + files) with 14-day retention
- Public entrance protected by Frappe's own login; public self-signup is
  disabled so only registered or invited users can sign in
- Runs as uid/gid 1000, non-root, all Linux capabilities dropped
- Multi-arch image: `amd64` and `arm64`

## Requirements

- Olares `>= 1.12.6`
- A node with `amd64` or `arm64`
- `olares-cli` logged in (`olares-cli profile list`)
- Roughly 5 GiB of RAM free and 5 GiB of disk for a small team; more RAM helps
  when Insights, Flow or many users are active

No separate database or Redis app is required. MariaDB and Redis are included
in this chart and their data is kept in the app's own data volume.

## Install

### From a GitHub release

```bash
curl -LO https://github.com/abidals/Frappe-HR-Olares/releases/download/v1.1.3/frappehr-1.1.3.tgz
olares-cli market upload frappehr-1.1.3.tgz
```

Then open **Market → Local Sources → Upload → Frappe Suite → Install** and
enter the Administrator email and password on the install screen. Using the UI
keeps the password out of your shell history.

If you prefer the CLI, the required environment variables must be supplied at
install time. Note that `--env` exposes the password to your process list and
shell history:

```bash
olares-cli market install frappehr -s upload --version 1.1.3 --watch \
  --env ADMIN_EMAIL=you@example.com \
  --env ADMIN_PASSWORD='choose-a-strong-password'
```

### From source

```bash
git clone https://github.com/abidals/Frappe-HR-Olares.git
cd Frappe-HR-Olares
olares-cli chart lint ./frappehr
olares-cli chart package ./frappehr -o dist
olares-cli market upload dist/frappehr-1.1.3.tgz
```

Then install `frappehr` from the Local Sources upload bucket as above.

### Image

The chart uses the multi-arch image
`ghcr.io/abidals/frappehr:v16.62.0-suite-r2`. It is built from the official
`frappe/erpnext:v16.62.0` image with the pinned upstream apps baked in:
HRMS `v16.60.2`, CRM `v16.7.0`, Helpdesk `v16.3.0`, Wiki `3.6.0`,
Insights `3.50.0-dev` and Telephony `0.0.1`.

The image must be publicly pullable. If the GHCR package is private, make it
public in **GitHub → your profile → Packages → frappehr → Package settings →
Danger Zone → Change visibility → Public**.

To rebuild it, see [PLAN-frappehr.md](PLAN-frappehr.md) and the
`image/Dockerfile`. The GitHub Actions workflow template lives at
`image/github-actions-build-image.yml`; copy it to
`.github/workflows/build-image.yml` in a repository where your token has
workflow scope if you want automated rebuilds.

## Apps and portal

All apps run on the same Frappe site with the same users, permissions and
backups. Open `/hub` after login for the portal; it links to:

| App | Route | Purpose |
| --- | --- | --- |
| ERPNext | `/app` or `/desk` | ERP and Desk |
| Frappe HR | `/hrms` | Employee and HR portal |
| Frappe CRM | `/crm` | Sales CRM; first visit opens `/crm/setup` |
| Frappe Helpdesk | `/helpdesk` | Support tickets and customer portal |
| Frappe Wiki | `/wiki-app` | Documentation and knowledge spaces |
| Frappe Insights | `/insights` | Dashboards and analytics |
| Frappe Flow | `/flow` | Built-in AI agents and chat; add a provider and model first |
| Frappe Desk | `/desk` | App switcher, settings and permissions |

There is one Olares tile and one entrance. The apps do not get separate Olares
tiles or private links; they are routes inside the same site. The root URL
redirects to the login page and then to `/hub`.

## First start

The first start creates the MariaDB database and installs ERPNext, Frappe HR,
Telephony, CRM, Helpdesk, Wiki and Insights. This can take several minutes.
Find the app URL under **Settings → Applications** (or
`olares-cli settings apps list`).

After logging in:

1. Open `/hub` and choose the app you need. ERPNext setup, CRM setup and
   Helpdesk setup each have their own first-run wizard.
2. Complete the ERPNext setup wizard (company, currency, chart of accounts).
3. Finish the CRM setup at `/crm/setup` (email is optional; choose
   **Set up later** if you are not ready).
4. Finish the Helpdesk getting-started checklist and connect a support email
   when available.
5. Create Wiki spaces and pages for internal procedures and policies.
6. Open Insights to use the demo data or connect a data source.
7. Open Flow at `/flow` and add a provider and model if you want to use the
   built-in AI assistant. The provider must be reachable from the app.
8. Add employees and users. Public signup is disabled; invite people from the
   User list or use employee onboarding. Link each employee to their User in
   the Employee record (`user_id`); the `/hrms` PWA only signs in users that
   have an active Employee. The Administrator account has no Employee by
   default, so use the Desk for setup and administration.
9. Configure outgoing email (Settings → Email Account / Outgoing Mail Server)
   if you want notifications. SMTP ports 465 and 587 are allowed out of the
   sandbox.
10. Set up leave policies, shifts, payroll structures and tax slabs as needed.

## Data, storage and backups

| What | Where | Survives upgrade | Survives uninstall |
| --- | --- | --- | --- |
| Site files, attachments, site config, encryption key | `Data/frappehr/sites` | Yes | Yes (unless `--delete-data`) |
| MariaDB data directory | `Data/frappehr/mariadb` | Yes | Yes (unless `--delete-data`) |
| Redis queue (AOF) | `Data/frappehr/redis` | Yes | Yes (unless `--delete-data`) |
| Daily backups | `Data/frappehr/sites/frappehr.local/private/backups` | Yes | Yes (unless `--delete-data`) |
| Flow sessions | `Data/frappehr/sites/frappehr.local/private/flow` and `sites/flow-server` | Yes | Yes (unless `--delete-data`) |
| MariaDB root password | `Data/frappehr/secrets/db-root-password` | Yes | Yes (unless `--delete-data`) |

A backup is written daily at 03:00 by the `frappehr-site-backup` CronJob using
`bench --site frappehr.local backup --with-files`, and files older than 14
days are removed. The Job is labeled to keep Olares mesh/Linkerd sidecars out,
so it reaches `Completed` instead of hanging and blocking future runs; it also
has a 30-minute deadline and one-hour TTL cleanup. To take an immediate
backup, run the command inside the app container.

The MariaDB root password is generated once and kept with the data. The
Administrator password is stored in a Kubernetes Secret and is only applied
when the site is first created; changing it in the install dialog does not
reset an existing site.

## Upgrade

```bash
# edit the chart, then bump both versions together
# frappehr/Chart.yaml:          version
# frappehr/OlaresManifest.yaml: metadata.version
olares-cli chart lint ./frappehr
olares-cli chart package ./frappehr -o dist
olares-cli market upload dist/frappehr-<new>.tgz
olares-cli market upgrade frappehr -s upload --version <new> --watch
```

The site directory and the MariaDB data directory are not touched by a chart
upgrade. The init script installs any missing apps and runs migrations before
the backend starts; watch the `init-frappehr`, `backend` and `scheduler` logs
until the site responds.

For any app version change, read the upstream release notes, take a backup,
update the matching `*_VERSION`/`*_COMMIT` argument in `image/Dockerfile` and
`image.tag`, rebuild the image, then bump the chart version. See the upgrade
runbook in [PLAN-frappehr.md](PLAN-frappehr.md).

To reinstall while keeping data, uninstall without `--delete-data` and install
again with the same `ADMIN_EMAIL` and `ADMIN_PASSWORD`. The existing site keeps
its Administrator password; the install dialog value only sets a password when
the site is created. If the password was changed inside Frappe, keep using
that password after reinstall, or reset it with `bench set-admin-password`.

## Access and users

The entrance is public so the login page is reachable. Frappe's own login is
the access control. Public self-signup is disabled in the site config and in
Website Settings, so only registered or invited users can sign in.

Each app adds its own roles (Employee, HR Manager, Sales User, Support Agent,
Wiki Manager, Insights User, etc.). Manage them under **Users and
Permissions** and give each person the least privilege they need. The
Administrator account is a System Manager in every app.

## Flow AI note

Flow is built into Frappe and runs at `/flow`. Add a Flow Provider and Flow
Model inside the app; for a local provider, set its base URL. The chart does
not preconfigure the Olares Router or any provider, so AI requests fail with a
provider error until you supply a reachable endpoint and credential.

Flow chat also needs its bench-local agent daemon. This chart runs that daemon
in the `flow-server` container, clears stale runtime state on each start, and
restarts it with the pod. A stale or absent
Unix socket produces `flow server unreachable: ConnectError: [Errno 2]`; check
the container and `bench flow-server status` if it appears.

## Security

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

## Troubleshooting

```bash
olares-cli market status frappehr -s upload
olares-cli cluster pod list -n frappehr-<owner>
olares-cli cluster container logs frappehr-<owner>/<pod>/init-frappehr
olares-cli cluster container logs frappehr-<owner>/<pod>/backend
olares-cli cluster container logs frappehr-<owner>/<pod>/mariadb
olares-cli settings apps list
```

If the image cannot be pulled, confirm the GHCR package is public and that
`image.repository` / `image.tag` in `frappehr/values.yaml` match the published
tags.

### Flow AI shows “flow server unreachable”

Flow does not only call the AI provider; it also uses a local agent daemon.
Check the sidecar and its socket:

```bash
olares-cli cluster pod list -n frappehr-<owner>
olares-cli cluster container logs frappehr-<owner>/<pod>/flow-server
olares-cli cluster pod exec frappehr-<owner>/<pod> -c backend -- bench flow-server status
```

If needed, start it once with `bench flow-server start`. A provider or model
selection by itself does not start this daemon. A provider URL/credential
problem normally returns 401/404/connection errors from the provider, not
`Errno 2` for the local socket.

If the first start takes longer than the init container's readiness window,
watch `init-frappehr`; it installs ERPNext, HR, Telephony, CRM, Helpdesk, Wiki
and Insights before starting the backend. Do not delete the app while the site
is being created.

## License

The chart is MIT licensed. ERPNext, Frappe HR and the Frappe framework are
GPL-3.0; CRM, Helpdesk, Wiki and Insights are AGPL-3.0. See each upstream
repository for its license.
