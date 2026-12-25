# Authentik on k3s (Flux CD + External PostgreSQL on `postgres` + Traefik ForwardAuth)

Deploys **Authentik** (`>=2026.11.0`, Redis-free) at `https://auth.swages.net`, backed by external **PostgreSQL 17** on `postgres` (`postgres.swage` / `10.59.20.11:5432`, managed with daily backups & automated recovery by `HomeLab-Infrastructure/Ansible/roles/postgres`), and exposes a reusable Traefik `ForwardAuth` middleware (`default-authentik-forwardauth@kubernetescrd`) guarding `https://descry.swages.net/`.

## 1. Prerequisites (Run on a machine with `kubectl` access to k3s)

1. **DNS:** Add a DNS record for **`auth.swages.net`** pointing to your Traefik ingress / Cloudflare tunnel (same target as `descry.swages.net`).
2. **Create the `authentik-secrets` Secret BEFORE pushing/merging to `main`** (so Flux's `valuesFrom` succeeds on first reconcile):
   ```bash
   kubectl create namespace authentik --dry-run=client -o yaml | kubectl apply -f -

   kubectl create secret generic authentik-secrets \
     --namespace authentik \
     --from-literal=secret_key="$(openssl rand -base64 60 | tr -d '\n')" \
     --from-literal=pg_password="$(openssl rand -base64 36 | tr -d '\n')"
   ```
   *(Save both values in 1Password under your `Home Lab` vault!)*

## 2. Reconcile & Initial Authentik Setup

After pushing to `main` (or merging your PR), watch Flux deploy Authentik:
```bash
flux get helmreleases -A
kubectl get pods -n authentik -w
```

Once `authentik-server` and `authentik-worker` are `Running`:
1. Visit **`https://auth.swages.net/if/flow/initial-setup/`** and create your `akadmin` account (enable MFA / Passkeys!).
2. Configure **Domain-Level Forward Auth** for `*.swages.net` (guards `descry.swages.net` and any future `*.swages.net` site with a single middleware):
   - **Applications → Providers → Create → Proxy Provider**
     - **Name:** `Swages Domain ForwardAuth`
     - **Authorization flow:** `default-provider-authorization-implicit-consent` (or explicit consent)
     - **Mode:** **Forward auth (domain level)**
     - **Authentication URL:** `https://auth.swages.net`
     - **Cookie domain:** `swages.net`
   - **Applications → Applications → Create**
     - **Name:** `Swages ForwardAuth` (or `Descry`)
     - **Slug:** `swages-forwardauth`
     - **Provider:** `Swages Domain ForwardAuth`
   - **Applications → Outposts → `authentik Embedded Outpost` → Edit**
     - Move `Swages ForwardAuth` into **Selected Applications** and click **Update**.
3. Test **`https://descry.swages.net/`** in a private browser window — Traefik should redirect you to `https://auth.swages.net` for login, then bounce you back to Descry once authenticated.

## 3. Guarding Additional Services Later (e.g., `hermes.swages.net`)
- **With ForwardAuth (any app):** Add one annotation to its `default`-namespace `Ingress`:
  ```yaml
  traefik.ingress.kubernetes.io/router.middlewares: default-authentik-forwardauth@kubernetescrd
  ```
- **With Native OIDC (recommended for Hermes Webapp):** Create an **OAuth2/OpenID Provider** in Authentik (Public client, PKCE S256, redirect URI `https://hermes.swages.net/auth/callback`) and point `dashboard.oauth.provider: self-hosted` in `~/.hermes/config.yaml` at Authentik's issuer URL.
