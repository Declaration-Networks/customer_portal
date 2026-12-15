# Sonar Customer Portal: Declaration Networks

Declaration Networks' fork of [SonarSoftwareInc/customer_portal](https://github.com/SonarSoftwareInc/customer_portal),
the self-hosted customer portal for [Sonar](https://sonar.software).

The fork does two things the upstream project doesn't:

- **Several portals on one server.** Each portal (one per organization in our Sonar instance) is its own
  clone of this repo, with its own private IP, public IP, domain, certificate, settings and branding.
- **Our code runs in production.** The portal image is built from this repo on the server, so any change
  merged here ships to the portals. Sonar's security fixes reach us by syncing this fork with upstream.

Sonar's original README (role setup, `artisan` commands, notes) is kept in
[docs/UPSTREAM_README.md](docs/UPSTREAM_README.md).

> **This repository is public.** Never commit credentials, `.env` files, certificates, database files
> or customer data. Secrets live only in each server's `.env`, which git ignores.

---

## Contents

- [How it runs](#how-it-runs)
- [What differs from upstream](#what-differs-from-upstream)
- [Working with this repo](#working-with-this-repo)
- [Getting Sonar's security updates](#getting-sonars-security-updates)
- [Spinning up a new portal](#spinning-up-a-new-portal)
- [Day-to-day operations](#day-to-day-operations)
- [Backups and restore](#backups-and-restore)
- [Removing a portal](#removing-a-portal)
- [Troubleshooting](#troubleshooting)

---

## How it runs

Production host: Azure VM **`sonar-portals-01`** (East US 2, Ubuntu 26.04 LTS), VNet `vnet-sonar-eastus2`
(172.16.0.0/16), subnet `snet-portals` (172.16.0.0/24).

| | Host | Portal NB | Portal PZ | Next portal |
| --- | --- | --- | --- | --- |
| Azure IP configuration | `ipconfig1` | `ipconfig-nb` | `ipconfig-pz` | `ipconfig-<id>` |
| Private IP | 172.16.0.4 | 172.16.0.11 | 172.16.0.12 | 172.16.0.13 … .50 |
| Public IP | `pip-sonar-portals-01` (SSH + all outbound) | NB's public IP | `pip-portal-pz` | `pip-portal-<id>` |
| Folder | | `/opt/sonar/customer_portalNB` | `/opt/sonar/customer_portalPZ` | `/opt/sonar/customer_portal<ID>` |
| Containers | | `sonar-portal-nb`, `portal-nb-redis-1`, `portal-nb-certbot-1` | same pattern, `pz` | same pattern |

Things that matter when you touch the network:

- **All outbound traffic** (Sonar API, SMTP) leaves from the host IP 172.16.0.4, which uses `pip-sonar-portals-01`.
  That is the only address on Sonar's and the mail relay's allow-lists.
- **Portal private IPs are `/32`** in `/etc/netplan/60-sonar-portals.yaml`. A `/24` would let a portal
  address become the subnet's primary address, and Docker would send outbound traffic through that portal's public IP.
- **cloud-init's network management is off** (`/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg`).
  Otherwise it rewrites netplan with every Azure IP configuration at `/24` on each boot. New portal IPs are added by hand.
- **Inbound** 80/443 to portal IPs is controlled by the Azure NSG `nsg-sonar-portals` (rule `Allow-Portals-Web`).
  Docker-published ports bypass UFW, so the NSG is the gate. SSH is allowed only from the admin IP (rule `Allow-SSH-Admin`).

## What differs from upstream

| File | Upstream | This fork |
| --- | --- | --- |
| `docker-compose.yml` | One portal per host; ports 80/443 on all addresses; pulls Sonar's image; watchtower auto-updates | Container name, image tag and bind IP come from `.env` (`INSTANCE`, `BIND_IP`). Image built from this repo (`pull_policy: build`). Branding in `./branding`. No watchtower. Redis 7.4. Log rotation. |
| `install.sh` | Ubuntu 18/22, docker-compose 1.23, one portal | Ubuntu 22.04+, Docker Engine 29+, Compose v2. Checks IP, ports and DNS; gets the certificate on the bind IP only; switches renewal to webroot; prints the settings key. |
| `update.sh` | (none; watchtower) | Fast-forwards the clone to its branch, rebuilds, restarts, prints a rollback command |
| `backup.sh` | (none) | Archives `.env`, certificates, branding and the settings database |
| `MULTI_INSTANCE.md` | (none) | Reference for add / update / back up / restore / remove |
| `README.md` | Sonar's quick start | This file. Sonar's original is in `docs/UPSTREAM_README.md`. |

Everything under `app/`, `resources/`, `routes/` and so on is Sonar's code unless a commit here says otherwise.

## Working with this repo

- **`master` is production.** Every server clone tracks `master`, and `update.sh` deploys whatever is on it.
  Change it only through pull requests.
- **Never edit code on a server.** `update.sh` refuses to run when a clone has local changes to tracked files.
  Make the change here, merge it, then run `update.sh`.
- **Customizations:** create a branch, commit, open a pull request into `master`, merge, then deploy to one portal
  first (below). Keep custom changes small and in separate commits; every file we change is a possible merge conflict
  when Sonar ships an update.
- **Per-portal files are not in git:** `.env`, `data/certbot/`, `branding/` and the Docker volume `portal-<id>_storage`.

```bash
git clone https://github.com/Declaration-Networks/customer_portal.git
cd customer_portal
git checkout -b my-change
# edit, then:
git add -A && git commit -m "Describe the change"
git push -u origin my-change
# open a pull request into master on GitHub, review, merge
```

## Getting Sonar's security updates

Sonar no longer updates our portals automatically. **We are responsible for pulling in their fixes.**

### Stay informed

1. On [SonarSoftwareInc/customer_portal](https://github.com/SonarSoftwareInc/customer_portal), click
   **Watch** → **Custom**, tick **Releases** and **Security alerts**, then click **Apply**.
2. Follow Sonar's customer security notices, and check upstream commits at least monthly.

### Bring the fix into the fork

1. Open [Declaration-Networks/customer_portal](https://github.com/Declaration-Networks/customer_portal) on GitHub.
2. Under the green **Code** button, GitHub shows "This branch is N commits behind SonarSoftwareInc:master".
   Click **Sync fork** → **Update branch**.
3. If GitHub reports a conflict, Sonar changed a file we also changed (usually `docker-compose.yml`, `install.sh`
   or this README). Resolve it on your workstation:

```bash
git clone https://github.com/Declaration-Networks/customer_portal.git && cd customer_portal   # or: git checkout master && git pull
git remote add upstream https://github.com/SonarSoftwareInc/customer_portal.git              # once per clone
git checkout -b sync-upstream
git fetch upstream
git merge upstream/master
# For each conflicted file: keep our multi-instance behaviour and add Sonar's change.
#   README.md: keep ours; copy useful upstream notes into docs/UPSTREAM_README.md
#   docker-compose.yml: keep ${INSTANCE}/${BIND_IP}/branding/no-watchtower; take new volumes, env vars or image versions
git add -A && git commit
git push -u origin sync-upstream
# open a pull request into master, review the diff, merge
```

### Deploy it

Deploy to one portal, check it, then the rest:

```bash
ssh sonar-portals-01
cd /opt/sonar/customer_portalNB && sudo ./update.sh
```

`update.sh` lists the incoming commits and asks to confirm. It then fast-forwards, rebuilds the image (a few minutes),
refreshes Redis and certbot, and restarts the portal, with about a minute of downtime. Check the portal: sign-in,
`/settings`, and `sudo docker compose logs --tail=50 app`. Then repeat in `customer_portalPZ` and any other portals.

To roll back, run the command `update.sh` printed at the end (`git reset --hard <previous commit> && sudo YES=1 ./update.sh`).
The next `update.sh` moves the portal forward again.

## Spinning up a new portal

About 45 minutes. The example adds organization **QR** as instance `qr` at `portalqr.example.ltd` on 172.16.0.13.

### 1. Pick the values

| Value | Rule | Example |
| --- | --- | --- |
| Instance id | lowercase letters, digits, hyphens; ≤ 20 characters | `qr` |
| Folder | `/opt/sonar/customer_portal<ID>` | `/opt/sonar/customer_portalQR` |
| Private IP | next free address in 172.16.0.11–.50 (`ip -4 addr show eth0`) | `172.16.0.13` |
| Public IP name | `pip-portal-<id>` | `pip-portal-qr` |
| Domain | the organization's portal name | `portalqr.example.ltd` |
| Sonar API user | `portal-<id>-api` | `portal-qr-api` |

### 2. Create the Sonar API user

In Sonar, create a dedicated user with the Customer Portal role (see
[docs/UPSTREAM_README.md](docs/UPSTREAM_README.md#define-a-role) and Sonar's
[customer portal checklist](https://docs.sonar.expert/baseline-config/customer-portal-configuration-checklist#api_user_permissions)).
Use a long random password **without `^`, `\` or `'`**, and store it in the password vault.

### 3. Azure: IP configuration and public IP

1. Go to **Virtual machines** → `sonar-portals-01` → **Networking** → **Network settings**, click the NIC name,
   then **Settings** → **IP configurations** → **+ Add**.
2. Set **Name** to `ipconfig-qr`, **Allocation** to **Static** and **Private IP address** to `172.16.0.13`.
3. Tick **Associate public IP address** → **Create a public IP address**. Set **Name** to `pip-portal-qr`,
   **SKU** to **Standard** and **Assignment** to **Static** → **OK** → **OK**.
4. Open **Public IP addresses** → `pip-portal-qr` and copy the **IP address**.
5. Optional but recommended: on `pip-portal-qr`, go to **Settings** → **Locks** → **+ Add**, choose
   **Lock type: Delete**, and click **OK**. Then the address can't be deleted by accident.

### 4. Azure: allow web traffic

Go to **Network security groups** → `nsg-sonar-portals` → **Inbound security rules** → **Allow-Portals-Web**.
Append `,172.16.0.13` to **Destination IP addresses/CIDR ranges**, then click **Save**.

### 5. Server: add the private IP (always `/32`)

```bash
ssh sonar-portals-01
sudo nano /etc/netplan/60-sonar-portals.yaml
#   under "addresses:" add a line, same indentation as the others:   - "172.16.0.13/32"
sudo netplan try                          # press Enter within 120 s to keep it
ip -4 addr show eth0 | grep 172.16.0.13   # must show 172.16.0.13/32
```

### 6. DNS

Make these changes in the DNS zone for the portal's domain, at whichever provider hosts it.
To find that provider, run `dig +short NS example.ltd` and look at the nameserver names.

1. Delete any existing record with the portal's name (A, AAAA or CNAME). An AAAA record makes Let's Encrypt try IPv6,
   and certificate issuance then fails.
2. Create the record:

   | Type | Name (host) | Value | TTL |
   | --- | --- | --- | --- |
   | A | `portalqr` (the full name is `portalqr.example.ltd`) | the public IP from step 3 | 600 seconds (10 minutes) |

   Some providers want the full name rather than just the host part. Most show TTL as a dropdown or in minutes.
3. If the domain has **CAA** records, one must allow Let's Encrypt: `0 issue "letsencrypt.org"`.
   With no CAA records at all, nothing is needed.
4. Check that the provider's own nameservers answer first, then a public resolver. The installer checks through 1.1.1.1:

```bash
dig +short NS example.ltd                                # e.g. ns1.your-dns-provider.net.
dig +short A portalqr.example.ltd @ns1.your-dns-provider.net   # the new IP right after saving
dig +short A portalqr.example.ltd @1.1.1.1               # the new IP once caches expire
dig +short AAAA portalqr.example.ltd @1.1.1.1            # must print nothing
```

When you change an *existing* record's IP, the old value can stay cached for up to its previous TTL.
Lower the TTL a day ahead if you are planning a move.

### 7. Clone and install

```bash
sudo git clone https://github.com/Declaration-Networks/customer_portal.git /opt/sonar/customer_portalQR
sudo install -d /opt/sonar/customer_portalQR/branding    # copy logo.png and cover.png in here now if you have them
cd /opt/sonar/customer_portalQR
sudo ./install.sh
```

Answer the prompts: instance id `qr`, private IP `172.16.0.13`, domain `portalqr.example.ltd`, the Sonar URL,
API user `portal-qr-api`, the Let's Encrypt contact email and the API password. The installer checks the IP, ports and
DNS, builds the image (first build 5–10 minutes), gets the certificate, starts the portal, and prints the
**settings key** and the **APP_KEY**. Save the APP_KEY in the vault.

To practise without using Let's Encrypt's rate limits, run `sudo STAGING=1 ./install.sh`, then remove the portal
([Removing a portal](#removing-a-portal)) and install again without `STAGING`.

### 8. Configure and verify

1. Open `https://portalqr.example.ltd/settings`, paste the settings key, and configure: SMTP relay on port **587**
   (Azure blocks 25), payment providers, policy links, FCC labels.
2. Test:

```bash
sudo docker exec -it sonar-portal-qr sh -c "cd /var/www/html && setuser www-data php artisan sonar:test:smtp you@example.ltd"
cd /opt/sonar/customer_portalQR && sudo docker compose run --rm --entrypoint certbot certbot renew --dry-run
sudo docker exec sonar-portal-qr curl -s https://ifconfig.me; echo      # must be pip-sonar-portals-01's address
```

3. Sign in as a test customer.
4. Add the nightly backup:
   `echo '40 2 * * * root /opt/sonar/customer_portalQR/backup.sh >> /var/log/sonar-portal-backups.log 2>&1' | sudo tee -a /etc/cron.d/sonar-portal-backups`
5. Add the portal to the table under [How it runs](#how-it-runs) (pull request) and to the runbook.

## Day-to-day operations

| Task | Command (on `sonar-portals-01`) |
| --- | --- |
| All containers | `sudo docker ps --format 'table {{.Names}}\t{{.Ports}}\t{{.Status}}'` |
| Follow a portal's log | `cd /opt/sonar/customer_portalNB && sudo docker compose logs -f --tail=100 app` |
| Laravel log | `sudo docker exec sonar-portal-nb tail -n 100 /var/www/html/storage/logs/laravel.log` |
| Restart a portal | `cd /opt/sonar/customer_portalNB && sudo docker compose restart app` |
| New settings key | `sudo docker exec sonar-portal-nb sh -c "cd /var/www/html && setuser www-data php artisan sonar:settingskey"` |
| Change logo / cover | replace `branding/logo.png` / `branding/cover.png`, then `sudo docker compose restart app` |
| Change API password | edit `.env` (keep the single quotes), then `sudo docker compose up -d` |
| Certificate expiry | `sudo openssl x509 -enddate -noout -in data/certbot/conf/live/<domain>/fullchain.pem` |
| OS updates | Automatic nightly with reboots at 04:00. Monthly: `sudo apt-get update && sudo apt-get -y full-upgrade && sudo reboot` |
| Disk cleanup | `sudo docker image prune -a && sudo docker builder prune` |

## Backups and restore

- **Nightly portal archives:** `/etc/cron.d/sonar-portal-backups` runs each portal's `backup.sh` around 02:30 and
  writes `/opt/sonar/backups/<instance>/<instance>-<timestamp>.tgz`, keeping 14 days.
  Each archive holds `.env`, the certificates, the branding and the settings database. **They contain secrets.**
  Log: `/var/log/sonar-portal-backups.log`.
- **Whole VM:** Azure Backup, Recovery Services vault `rsv-sonar`, daily.
- **Restore one portal:** follow "Back up and restore" in [MULTI_INSTANCE.md](MULTI_INSTANCE.md#back-up-and-restore).

## Removing a portal

```bash
cd /opt/sonar/customer_portalQR
sudo ./backup.sh                                   # last copy
sudo docker compose down -v                        # containers, network, settings volume
sudo docker image rm dn-customerportal:qr
cd / && sudo rm -rf /opt/sonar/customer_portalQR
```

Then remove its line from `/etc/netplan/60-sonar-portals.yaml` (`sudo netplan apply`), its cron line, its address
from `Allow-Portals-Web`, its IP configuration (and public IP, after removing any lock) in Azure, and its DNS record.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `/settings` shows "An Error has occurred. 401" after the key is accepted | Sonar rejected the API login: wrong password in `.env`, user disabled or missing the role, or outbound IP not allow-listed | `sudo docker exec sonar-portal-<id> sh -c 'curl -s -o /dev/null -w "%{http_code}\n" -u "$API_USERNAME:$API_PASSWORD" "$SONAR_URL/api/v1/system/tickets/ticket_groups"'` must print 200 |
| Portal calls leave from a portal IP, not `pip-sonar-portals-01` | A portal IP is `/24`, or cloud-init has rewritten netplan | Check `ip -4 addr show eth0`; portal IPs must be `/32` and 172.16.0.4 must not be `secondary` |
| install.sh: `is not configured on this host` | Private IP missing from netplan | Step 5 above |
| Certificate request times out | Public IP not attached, NSG missing the private IP, or DNS not updated | Check steps 3, 4 and 6, then `sudo rm .env && sudo ./install.sh` |
| update.sh: `local changes to tracked files` | Code was edited on the server | Commit the change to the fork instead; `sudo git checkout -- .` |
| Emails never arrive | Azure blocks outbound port 25 | Use the relay on port 587 |
| Locked out of SSH | Admin IP changed, or a bad SSH config | Update NSG rule `Allow-SSH-Admin`, or use the VM's **Help** → **Serial console** / **Reset password** → **Reset configuration only** |
