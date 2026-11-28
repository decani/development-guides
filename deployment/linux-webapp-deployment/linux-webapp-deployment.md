# Deploying a JVM Web Application to Linux

This guide describes how to deploy a JVM web application to a Linux machine as a production service.

The resulting application:

- runs as a dedicated service user
- uses PostgreSQL
- starts automatically using systemd
- is exposed through nginx
- has a DNS hostname
- optionally keeps a changing public IPv4 address up to date using Duck DNS
- uses HTTPS with a Let's Encrypt certificate managed by Certbot
- can run alongside other web applications on the same machine

The examples use placeholders such as `<APP_NAME>`, `<HTTP_PORT>` and `<HOSTNAME>`. Replace every `<...>` placeholder before using a template. Use a short lowercase application identifier for `<APP_NAME>` (for example, `hta`). The deployed JAR is always `app.jar`.

Reusable templates are stored in [`files/`](files/):

- [`webApp.env`](files/webApp.env) - production environment values
- [`startWebApp.sh`](files/startWebApp.sh) - application launcher
- [`migrateDatabase.sh`](files/migrateDatabase.sh) - pre-migration backup and Liquibase launcher
- [`webapp.service`](files/webapp.service) - systemd unit
- [`webapp.conf`](files/webapp.conf) - nginx reverse-proxy configuration
- [`duckdns.settings`](files/duckdns.settings) - Duck DNS configuration template (no real token)
- [`duckdns-update`](files/duckdns-update) - public IPv4 address updater
- [`duckdns.service`](files/duckdns.service) - one-shot updater service
- [`duckdns.timer`](files/duckdns.timer) - five-minute update schedule

## Install required software

This guide assumes Ubuntu Server 22.04+ or an equivalent Linux distribution.

For Ubuntu, update the package index:

```bash
sudo apt update
```

Install the required software:

```bash
sudo apt install \
    openjdk-17-jre \
    postgresql \
    nginx \
    certbot \
    python3-certbot-nginx \
    curl \
    dnsutils
```

If the application requires a specific PostgreSQL major version that is not provided by the Ubuntu repositories, configure an appropriate PostgreSQL package repository and install that version instead.

Verify:

```bash
java -version
psql --version
nginx -v
certbot --version
```

The Java version must be compatible with the version used to build the application. The application JAR must include a `Main-Class` manifest entry so the startup script can use `java -jar`.

Do not mix a large operating-system or platform upgrade into an application deployment unless it is intentionally part of the work. A known-good host is a useful deployment baseline.

## Network prerequisites

The server must be reachable from the internet on:

- TCP port 80 for HTTP and Let's Encrypt certificate validation
- TCP port 443 for HTTPS

If the server is behind a router performing NAT, forward ports 80 and 443 to the Linux server.

Do not expose the application's JVM HTTP port or PostgreSQL port through the router.

Check the host firewall, if enabled:

```bash
sudo ufw status
```

Ensure SSH remains permitted before making firewall changes. Permit HTTP and HTTPS as appropriate for the host.

## Application user and group

Run JVM applications using a dedicated service account rather than a normal login user or `root`.

For example:

```bash
sudo groupadd appmgr
sudo useradd \
    --system \
    --no-create-home \
    --shell /usr/sbin/nologin \
    --gid appmgr \
    jvmapps
```

The same `jvmapps` account can run multiple trusted JVM applications on the machine.

The service account does not need a password or interactive login. Administrators edit deployment files using their normal account and `sudo`.

## Deployment directory

Create a production deployment directory:

```bash
sudo mkdir -p /opt/dks/<APP_NAME>/{backups,config,logs}
```

Ensure `/opt/dks` exists and is traversable. A typical deployment is:

```text
/opt/dks/<APP_NAME>/
├── app.jar
├── startWebApp.sh
├── migrateDatabase.sh
├── config/
│   └── webApp.env
├── logs/
└── backups/
```

Set ownership and permissions appropriate to the application. For example:

```bash
sudo chown -R jvmapps:appmgr /opt/dks/<APP_NAME>
sudo chmod 755 /opt/dks
sudo chmod 750 /opt/dks/<APP_NAME> /opt/dks/<APP_NAME>/config /opt/dks/<APP_NAME>/backups
sudo chmod 775 /opt/dks/<APP_NAME>/logs
```

Install deployment scripts as `root:appmgr` with mode `750`. Check the owner and group after editing: `sudoedit` can leave a new script owned by `root:root`, causing systemd `203/EXEC` (permission denied) for `jvmapps`.

## PostgreSQL database

Create a dedicated PostgreSQL role and production database.

Open PostgreSQL as its administrative user:

```bash
sudo -u postgres psql
```

Create the application role:

```sql
create role <DATABASE_USER> login;
\password <DATABASE_USER>
```

The `\password` command prompts without placing the password in shell history or the SQL transcript. Create the database owned by that role:

```sql
create database <DATABASE_NAME>
    owner <DATABASE_USER>
    encoding 'UTF8'
    lc_collate 'en_GB.UTF-8'
    lc_ctype 'en_GB.UTF-8'
    template template0;
```

Exit `psql`:

```text
\q
```

Verify the result:

```bash
sudo -u postgres psql -c "\du"
sudo -u postgres psql -c "\l+ <DATABASE_NAME>"
sudo -u postgres psql -d <DATABASE_NAME> -c "\dn+"
```

Prove the application role can connect:

```bash
psql \
    -h localhost \
    -U <DATABASE_USER> \
    -d <DATABASE_NAME> \
    -c "select current_user, current_database();"
```

## Restoring an existing database

If production is being seeded from an existing environment, create a portable plain-SQL backup on the source machine:

```bash
pg_dump \
    -U "$DatabaseUserName" \
    -W \
    --no-owner \
    --no-privileges \
    -d "$DatabaseName" \
    -f <BACKUP_FILE>.sql
```

`--no-owner` and `--no-privileges` prevent source-environment ownership and grants from being replayed on the target.

Copy the backup to the production machine and restore it into an **empty** target database:

```bash
psql \
    -h localhost \
    -U <DATABASE_USER> \
    -d <DATABASE_NAME> \
    --single-transaction \
    -v ON_ERROR_STOP=1 \
    -f <BACKUP_FILE>.sql
```

`psql -f` does not make the complete script transactional by default and normally continues after SQL errors. `--single-transaction` plus `ON_ERROR_STOP=1` makes a restore fail cleanly rather than leaving a partially restored database.

Do not simply truncate an existing database before restoring a full dump. A full SQL dump contains schema objects such as tables, sequences and constraints. Recreate the target database if a clean restore is required.

If Liquibase tables are present in the source, the restore carries the existing migration history with it. Run the current migration afterwards to move the restored database forward.

## Production environment configuration

Copy [`files/webApp.env`](files/webApp.env) to:

```text
/opt/dks/<APP_NAME>/config/webApp.env
```

**Replace every placeholder and add or remove application-specific properties as required.**

The environment file contains secrets, so restrict access:

```bash
sudo chown root:appmgr /opt/dks/<APP_NAME>/config/webApp.env
sudo chmod 640 /opt/dks/<APP_NAME>/config/webApp.env
```

Do not commit real production passwords to git.

## Deploy the application JAR

Build and test the deployable JAR on the development machine. Check its `Main-Class` manifest entry, then copy it to the Linux host under the standard name `app.jar`, for example:

```bash
scp <LOCAL_JAR_PATH> <ADMIN_USER>@<SERVER>:~/app.jar
```

Install it into the deployment directory:

```bash
sudo install -o jvmapps -g appmgr -m 640 ~/app.jar /opt/dks/<APP_NAME>/app.jar
```

## Database migration script

Copy [`files/migrateDatabase.sh`](files/migrateDatabase.sh) to the deployment directory **and replace its placeholders**.

It:

1. loads the production environment
2. creates a portable pre-migration database backup
3. runs the application's Liquibase migration entry point from `app.jar`

Replace `<MIGRATE_MAIN_CLASS>` with the **application's** migration entry point. For HTA this is `com.dks.hta.MigrateDatabase`; a dependency may also package a class with the same simple name. Keep the backup and migration as one fail-fast command.

Install it, for example:

```bash
sudo chown root:appmgr /opt/dks/<APP_NAME>/migrateDatabase.sh
sudo chmod 750 /opt/dks/<APP_NAME>/migrateDatabase.sh
```

Run migration as the JVM service user:

```bash
sudo -u jvmapps /opt/dks/<APP_NAME>/migrateDatabase.sh
```

On first deployment, run the migration before starting the service. Check that the output reports successful changesets and that the backup file exists. Verify the migration history if needed:

```bash
psql \
    -h localhost \
    -U <DATABASE_USER> \
    -d <DATABASE_NAME> \
    -c "select id, author, filename, orderexecuted from databasechangelog order by orderexecuted;"
```

## Application startup script

Copy [`files/startWebApp.sh`](files/startWebApp.sh) to the deployment directory and replace its placeholders.

Make it executable:

```bash
sudo chown root:appmgr /opt/dks/<APP_NAME>/startWebApp.sh
sudo chmod 750 /opt/dks/<APP_NAME>/startWebApp.sh
```

The JAR must have a `Main-Class` manifest. Confirm with `unzip -p app.jar META-INF/MANIFEST.MF`. systemd will load the environment file automatically. For a manual test, explicitly load it first:

```bash
sudo -u jvmapps bash -c '
set -a
source /opt/dks/<APP_NAME>/config/webApp.env
set +a
exec /opt/dks/<APP_NAME>/startWebApp.sh
'
```

Verify the application responds on its local port:

```bash
curl -sS -o /dev/null -w '%{http_code} %{content_type} %{size_download} bytes\n' http://127.0.0.1:<HTTP_PORT>/signin
```

Use an application route that exists. A `401 Unauthorized` response can be successful with Basic Auth. Check a normal `GET`; a Javalin `HEAD` request may report `200` with an empty `text/plain` body.

Stop the manually started application before configuring systemd.

## systemd service

Copy [`files/webapp.service`](files/webapp.service) to:

```text
/etc/systemd/system/<APP_NAME>.service
```

**Replace its placeholders**, then load, enable and start it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable <APP_NAME>
sudo systemctl start <APP_NAME>
sudo systemctl status <APP_NAME> --no-pager
```

View logs with:

```bash
sudo journalctl -u <APP_NAME> -n 60 --no-pager
```

If systemd reports `203/EXEC`, check the script's execute permissions, group ownership (`root:appmgr`), parent directory traversal permissions and line endings before debugging Java.

The `EnvironmentFile=` entry supplies the environment to `startWebApp.sh`; the startup script does not source the file itself.

## DNS

Choose a hostname for the application, for example:

```text
<HOSTNAME> = myapp.example.com
```

For a static public IPv4 address, create an `A` record pointing the application hostname at that address. For a changing address, use the Duck DNS setup below.

Creating the DNS entry before nginx and Certbot is useful because DNS can propagate while the application deployment progresses.

Verify resolution before requesting the HTTPS certificate:

```bash
getent hosts <HOSTNAME>
```

The hostname should resolve to the server's public IP. Publish an IPv6 `AAAA` record only after verifying IPv6 addressing, firewall access and nginx listeners separately.

### Dynamic public IPv4: Duck DNS

Configure this **once per host**, not once per application. One Duck DNS hostname can serve multiple application hostnames sharing the same public IPv4 address, even if the applications run on different machines behind the router.

#### Decision and current configuration

Duck DNS was chosen on 28 November 2026 to recover automatically from ISP public IP changes, while keeping domain registration and DNS hosting at 123-reg. Its free service and simple update API are sufficient for the availability requirements of this hobby project. Dependence on Duck DNS, including possible outages, is accepted. Revisit the choice if availability requirements increase or reliability becomes troublesome.

Current application records at 123-reg:

| Hostname | Type | Target |
|---|---|---|
| `ht.chingkerrs.online` | CNAME | `sks-pi4b.duckdns.org.` |
| `blagger.chingkerrs.online` | CNAME | `sks-pi4b.duckdns.org.` |
| `clam.chingkerrs.online` | CNAME | `sks-pi4b.duckdns.org.` |

The Pi updates `sks-pi4b.duckdns.org` every five minutes, using Duck DNS's detection of the request's source public IPv4 address. No public IP is hard-coded in the configuration. Five minutes is the interval used in [Duck DNS's installation instructions](https://www.duckdns.org/install.jsp?tab=linux-cron).

DNS resolves the application hostname through its CNAME to the Duck DNS A record and current public IP. Web traffic goes directly to that public IP; Duck DNS does not proxy it. The router and nginx still route requests to the appropriate application. Existing application URLs and certificates remain unchanged.

#### Create the service account

On a new host, create the dedicated user and matching primary group:

```bash
sudo useradd --system --user-group --no-create-home \
    --home-dir /nonexistent --shell /usr/sbin/nologin duckdns
```

If the account already exists, inspect it with `id duckdns` rather than recreating it. The service does not use the personal administrator account or the JVM application account.

#### Install private configuration

Create a hostname at [Duck DNS](https://www.duckdns.org/) and retain its account token securely. For the current deployment, reuse `sks-pi4b`; do not create a new hostname when rebuilding the server.

From the directory containing this guide and its `files/` templates, install the settings template on a new host:

```bash
sudo install -d -o root -g duckdns -m 750 /etc/duckdns
sudo install -o root -g duckdns -m 640 \
    files/duckdns.settings /etc/duckdns/settings
sudo nano /etc/duckdns/settings
```

Replace `<DUCKDNS_SUBDOMAIN>` with `sks-pi4b` (without `.duckdns.org`) and `<DUCKDNS_TOKEN>` with the real token. Keep the single quotes. On an existing installation, edit the installed settings rather than overwriting them with the template.

**Never commit the populated settings file or token to git.** Keep a secure copy of the token for server recovery. Enter it in the editor rather than a shell command, so it does not enter shell history.

Root owns the directory and file. The `duckdns` group can traverse the directory and read the settings, but cannot modify them. Other users have no access. Verify readability without displaying the token:

```bash
sudo -u duckdns test -r /etc/duckdns/settings && echo "Settings readable by duckdns"
```

#### Install and test the updater

```bash
sudo install -o root -g root -m 755 \
    files/duckdns-update /usr/local/bin/duckdns-update
sudo -u duckdns /usr/local/bin/duckdns-update
```

Expect `Duck DNS update accepted.` The script contains no secret and is executable by all users, but only root can edit it. The settings file controls access to the token. The script passes its request through curl's standard input, keeping the token out of curl's command-line arguments. Do not enable shell tracing or verbose HTTP logging that could expose it.

#### Install the systemd service and timer

```bash
sudo install -o root -g root -m 644 \
    files/duckdns.service /etc/systemd/system/duckdns.service
sudo install -o root -g root -m 644 \
    files/duckdns.timer /etc/systemd/system/duckdns.timer
sudo systemctl daemon-reload
sudo systemctl start duckdns.service
sudo systemctl status duckdns.service --no-pager
```

The service runs as `duckdns`, updates the address and exits. `status=0/SUCCESS` and `Duck DNS update accepted.` indicate success; `inactive (dead)` afterwards is expected. Its unit-file state is `static` because the timer activates it rather than enabling the service directly.

Enable the timer now and for subsequent boots:

```bash
sudo systemctl enable --now duckdns.timer
systemctl list-timers --all duckdns.timer
sudo journalctl -u duckdns.service -n 10 --no-pager
```

The timer first becomes due one minute after boot, or immediately if that time has already elapsed when first started. Subsequent activations are five minutes apart, with up to ten seconds of scheduling coalescing. If an update fails, the next timer activation tries again; inspect the journal for failures. Network readiness at boot does not guarantee internet access.

#### Configure application DNS

First confirm that the Duck DNS address matches the host's current public IPv4 address:

```bash
curl -4 --max-time 10 https://api.ipify.org
echo
dig +short A sks-pi4b.duckdns.org @1.1.1.1
```

At 123-reg, replace each application's A record with a CNAME pointing to `sks-pi4b.duckdns.org.` (including the trailing dot). A CNAME cannot coexist with an A or AAAA record at the same name. Change and verify one application at a time. A 600-second CNAME TTL was observed during the initial HT migration; Duck DNS's A record had a 60-second TTL.

Check the chain and then open the application's HTTPS URL using a connection outside the LAN, such as mobile data:

```bash
dig +noall +answer <HOSTNAME> @1.1.1.1
```

Expect the application CNAME, followed by the Duck DNS A record with the current public IP. DNS changes do not require restarting the JVM application or reloading nginx.

An IP change can cause downtime until the next successful update and expiry of cached old address records. The five-minute schedule is not a strict five-minute recovery guarantee.

#### Troubleshooting and manual fallback

If applications time out externally but work locally, compare public DNS with the current public IP using the commands above, then inspect:

```bash
systemctl status duckdns.timer --no-pager
sudo systemctl status duckdns.service --no-pager
sudo journalctl -u duckdns.service -n 30 --no-pager
```

To request an immediate update:

```bash
sudo systemctl start duckdns.service
```

For a Duck DNS outage, replace each affected application's CNAME at 123-reg with an A record containing the current public IPv4 address. Cached records may delay recovery. This bypasses Duck DNS but requires manual updates after further IP changes. Restore the CNAMEs when ready to resume dynamic DNS.

## nginx reverse proxy

Each JVM application should use its own local HTTP port. nginx exposes applications through separate hostnames on the normal HTTP/HTTPS ports.

For example:

```text
ht.chingkerrs.online -> nginx -> 127.0.0.1:7003
```

The application's JVM HTTP port should not be exposed publicly.

Copy [`files/webapp.conf`](files/webapp.conf) to:

```text
/etc/nginx/conf.d/<APP_NAME>.conf
```

Check the active nginx includes first with `sudo nginx -T`. Use `conf.d` when it is included, as on the Pi used for HTA. On hosts that only include `sites-enabled/*`, install and enable the site there instead. A file in `sites-available` alone has no effect.

Replace `<HOSTNAME>` and `<HTTP_PORT>`.

Files in an included `conf.d/` directory are active without a symlink.

Test the nginx configuration:

```bash
sudo nginx -t
```

Then reload nginx:

```bash
sudo systemctl reload nginx
```

Verify nginx is routing the hostname to the application:

```bash
curl -sS -o /dev/null -w '%{http_code} %{content_type} %{size_download} bytes\n' -H 'Host: <HOSTNAME>' http://127.0.0.1/signin
```

Use an application route that exists. If the result is unexpected, inspect the response body and the active nginx configuration.

## HTTPS with Certbot

Once DNS resolves correctly and nginx serves the hostname, request a certificate:

```bash
sudo certbot --nginx -d <HOSTNAME>
```

Certbot obtains and installs the Let's Encrypt certificate, updates nginx for HTTPS, and configures automatic renewal.

Verify externally:

```bash
curl -sS -o /dev/null -w '%{http_code} %{content_type} %{size_download} bytes\n' https://<HOSTNAME>/signin
```

Then use a phone with Wi-Fi disabled to verify the public HTTPS route, sign in, create and edit a representative record, sign out, and install the PWA. Check its manifest and static assets through the public origin. For PWAs, HTTPS is required for normal service-worker/installability behaviour.

## Verify backups and isolation

A successful `pg_dump` is only a backup creation check. Restore a current backup into a separate, disposable test database, using `psql --single-transaction -v ON_ERROR_STOP=1`, then inspect expected records. Do not restore over the production database. Set up automatic backups and retention separately; the pre-migration backup only runs when a release is deployed. Store a copy off the Pi if the data cannot be replaced.

For multi-user applications, verify a second account cannot read or edit the first account's records, including by changing URLs or submitted IDs.

## Verify automatic startup

Reboot the Linux machine:

```bash
sudo reboot
```

Do not assume the JVM applications have failed merely because SSH is already available. PostgreSQL and the applications may still be initialising. Allow sufficient time for the boot to settle before diagnosing a failure.

Then check:

```bash
sudo systemctl status <APP_NAME> --no-pager
```

The service should report:

```text
Active: active (running)
```

When rebooting a shared Pi, check the other application services and public URLs too.

Verify the public HTTPS URL again. If several applications share the host, verify them all after reboot.

If using Duck DNS, also check its timer and the current boot's update log:

```bash
systemctl list-timers --all duckdns.timer
sudo journalctl -b -u duckdns.service --no-pager
```

## Optional: PostgreSQL access from the LAN

The application itself should normally connect to PostgreSQL using `localhost`.

For occasional production maintenance, PostgreSQL can also be made accessible from trusted machines on the local network.

Configure PostgreSQL to listen on the server's private network address as well as localhost, for example:

```text
listen_addresses = 'localhost,192.168.0.20'
```

Add a suitably restricted `pg_hba.conf` rule, for example:

```text
host    <DATABASE_NAME>    <DATABASE_USER>    192.168.0.0/24    scram-sha-256
```

Restart or reload PostgreSQL as required.

This can be useful for trusted development tools such as IntelliJ Database Tools or DBeaver.

**Do not expose PostgreSQL through the internet-facing router or firewall.**

## Troubleshooting

### Application is not yet active after reboot

Wait for the machine to finish initialising, then inspect the current boot journal:

```bash
sudo journalctl -b -u <APP_NAME> --no-pager
```

### Application cannot write its log file

Check both the log directory and existing log-file ownership:

```bash
sudo ls -ld /opt/dks/<APP_NAME>/logs
sudo ls -l /opt/dks/<APP_NAME>/logs
```

An existing file accidentally created by `root` may be unwritable by `jvmapps` even when the directory permissions are correct.

Fix ownership rather than making logs world-writable:

```bash
sudo chown jvmapps:appmgr /opt/dks/<APP_NAME>/logs/<LOG_FILE>
```

### Database restore partially succeeds

Drop and recreate the target database if it contains a failed partial restore, then repeat the restore using:

```text
--single-transaction -v ON_ERROR_STOP=1
```

### Restored SQL references a source database role

Regenerate the source backup using:

```text
--no-owner --no-privileges
```

Do not create development-only roles on the production machine merely to satisfy ownership statements in a dump.

## Next: routine application updates

This guide covers the initial Linux deployment. Keep the normal application update procedure separate and shorter: build/copy the new JAR, take a backup, migrate, restart the systemd service, and verify the application.
