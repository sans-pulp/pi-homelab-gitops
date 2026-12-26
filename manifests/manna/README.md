# Manna (namespace `manna`)

A private Bible reading app. The code is in the private repo `la-pulp/manna`; this folder runs it on
`pi-node-1`. Decision: [0006](../../docs/decisions/0006-manna-on-pi-node-1.md).

| What | Where |
|---|---|
| Argo CD app | `apps/manna.yaml` |
| The app | `manna.yaml`. An init container updates the database first |
| Its own Postgres 17 | `postgres.yaml`, on a `local-path` volume |
| Nightly backup, 03:30, kept 14 days | `backup.yaml`, on its own volume |
| Backup before each update | `backup-before-update.yaml`. If it fails, Argo CD doesn't update |
| Who can connect | `network-policy.yaml`: only Manna and the backup reach Postgres, and only the Pi itself reaches Manna |
| Keys, database password, image login, who is who | Secrets made by hand, never Git. An ExternalSecret replaces them in Lab 05 |

Tailscale Serve is the only way in, and tells Manna whose account is asking. Never give Manna an Ingress, a NodePort or
Tailscale Funnel. This repo is public: no keys, addresses, tailnet names or Bible text here.

`<pi>` below is the name you use to ssh to `pi-node-1`.

## First setup

1. **Image login.** On GitHub, make a **classic** token with only `read:packages` (GitHub's package
   registry doesn't accept the newer kind). Then on the Pi:

   ```sh
   kubectl create namespace manna
   read -rsp 'Token: ' TOKEN; echo
   kubectl -n manna create secret docker-registry ghcr --docker-server=ghcr.io \
     --docker-username=<github user> --docker-password="$TOKEN"; unset TOKEN
   ```

2. **Keys and database password.** On the laptop, in `manna/api`. This sends the two keys from `.env`
   straight to the Pi and makes up a database password:

   ```sh
   { grep -E '^(YVP_APP_KEY|API_BIBLE_KEY)=' .env | tr -d "\"'\r"; echo "DB_PASSWORD=$(openssl rand -hex 24)"; } |
     ssh <pi> 'kubectl -n manna create secret generic manna-secrets --from-env-file=/dev/stdin'
   ```

3. **Who is who.** On the Pi. The accounts are the ones shown in the Tailscale app. They are private, so
   they never go in this repo. Manna won't start without both:

   ```sh
   read -rp "Glo's Tailscale account: " GLO; read -rp "Joy's Tailscale account: " JOY
   kubectl -n manna patch secret manna-secrets \
     -p "{\"stringData\":{\"GLO_LOGIN\":\"$GLO\",\"JOY_LOGIN\":\"$JOY\"}}"
   ```

   To change one later, run it again, then `kubectl -n manna rollout restart deploy/manna`.

4. **Merge**, without `backup-before-update.yaml` in `kustomization.yaml` (there is no database to copy yet;
   add it afterwards). Then watch it start on the Pi. The first start restarts `migrate` until Postgres is ready:

   ```sh
   kubectl -n manna get pods -w
   curl http://localhost:8001/manna/api/healthz      # {"status":"ok"}
   ```

5. **Private address.** On the Pi. Port 8443 keeps Tailscale away from Traefik's 443:

   ```sh
   sudo tailscale serve --bg --https=8443 --set-path=/manna http://localhost:8001/manna
   ```

## Move the data from the laptop

This **replaces** what is in the Pi's database, so do it once, before using Manna on the Pi. On the laptop, in
`manna/api`:

```sh
docker compose stop api                              # nothing new is written while you copy
docker compose exec -T db pg_dump -U manna -Fc manna > ~/manna.dump
ssh <pi> 'kubectl -n manna exec -i postgres-0 -- pg_restore -U manna -d manna --clean --if-exists --single-transaction' < ~/manna.dump
ssh <pi> 'kubectl -n manna rollout restart deploy/manna'
```

It copies everything or nothing. Check your notes, plans and streak on the Pi before you use the laptop's
copy for anything else, and never run `docker compose down -v` before that.

## Update Manna

Each merge in `la-pulp/manna` saves an image named after its commit. Put that name in `newTag` in
`kustomization.yaml` and merge. Argo CD backs up the database first. To see how that went:
`kubectl -n manna logs job/backup-before-update`.

## Backups

They are on the same drive as the database, so they cover mistakes, not a dead drive. Until Lab 06 sends them
to GCS, copy one to the laptop now and then:

```sh
ssh <pi> 'kubectl -n manna exec postgres-0 -- pg_dump -U manna -Fc manna' > ~/manna-$(date +%F).dump
```

Back up now: `kubectl -n manna create job --from=cronjob/backup backup-now`.

Restore a night on the Pi, replacing what is there:

```sh
sudo ls -l /var/lib/rancher/k3s/storage/*_manna_backups/
sudo cat /var/lib/rancher/k3s/storage/*_manna_backups/manna-<date>.dump |
  kubectl -n manna exec -i postgres-0 -- pg_restore -U manna -d manna --clean --if-exists --single-transaction
kubectl -n manna rollout restart deploy/manna
```
