# Deploying OpenBots Cloud

This is the runbook for standing up the managed service: the build in `ee/` running as `OPENBOTS_DEPLOYMENT=managed`. It is for whoever operates OpenBots Cloud. To run OpenBots for yourself, read [SELF_HOSTING.md](SELF_HOSTING.md) and [deploy/README.md](../deploy/README.md) instead.

**Nothing in this runbook has been run end to end.** The code is tested, but no step here has been carried out against a real Fly, Neon, Upstash, Cloudflare, Stripe, Apple, Resend or PostHog account. Each section ends with what to check, and [What has not been verified](#what-has-not-been-verified) lists the parts most likely to need a fix. Do the whole thing once in a staging setup with test accounts before you do it for production.

## What you are building

| Part                               | Where it runs                             | What it holds                                         |
| ---------------------------------- | ----------------------------------------- | ----------------------------------------------------- |
| The server (API, web app, workers) | Fly Machines, from `ee/server/Dockerfile` | Nothing lasting                                       |
| Postgres                           | Neon                                      | Accounts, organizations, conversations, billing       |
| Redis                              | Upstash                                   | Job queues and rate limits                            |
| Files                              | Cloudflare R2                             | Uploads, attachments, avatars, Artifact versions      |
| Each member's computer             | One Fly Sprite per member                 | That member's working files and coding agent sign-ins |
| Shared Artifacts                   | A Cloudflare Worker on its own domain     | Nothing; it forwards to the server                    |
| Payments                           | Stripe                                    | Subscriptions and invoices                            |
| Email                              | Resend                                    | Nothing                                               |
| Waitlist                           | A PostHog feature flag                    | Who is held                                           |

The server keeps no state of its own, so it can be replaced or run as several Machines.

## Before you start

You need:

- Two domains. One for the app, for example `app.example.com`. One registrable domain for shared Artifacts that is not the app's domain and not under it, for example `example-artifacts.com`. The server refuses an Artifact domain that is the app's host or sits under it.
- Accounts with Fly.io (with Sprites turned on), Neon, Upstash, Cloudflare, Stripe, Resend, and an Apple Developer account if you want Sign in with Apple. PostHog only if you want the waitlist.
- A checkout of this repository with Node 24, pnpm and Docker, and `flyctl` and `wrangler` installed.

Keep every secret in a password manager as you make it. The master key matters most: without it stored secrets and backups cannot be read.

The order below matters. The app's address has to exist before Stripe, Apple and the Artifact Worker can be pointed at it.

## 1. Choose the addresses

Decide these and use them throughout:

- `OPENBOTS_PUBLIC_URL`: `https://app.example.com`
- `OPENBOTS_ARTIFACT_DOMAIN`: `example-artifacts.com`

## 2. Postgres on Neon

1. Create a project in a US region near the Fly region you will use.
2. Copy two connection strings for the same database: the pooled one (its host contains `-pooler`) and the direct one.
3. Set `DATABASE_URL` to the pooled string and `DATABASE_DIRECT_URL` to the direct string. The server takes session locks on the direct connection and refuses to take them on a URL that looks pooled.

Migrations run when the server starts, as the user in `DATABASE_URL`. The server then works as `openbots_app`, a role that owns nothing and is held to row-level security between organizations. Set `OPENBOTS_DB_APP_PASSWORD` (16 to 128 letters, digits, `-` or `_`) so the app connects as that role directly.

Check: after the first start in step 9, the `openbots_app` role exists and the newest migration in `apps/server/drizzle` is recorded.

## 3. Redis on Upstash

1. Create a Redis database in the same region.
2. Set `REDIS_URL` to its TLS address (`rediss://...`).

Check: the server starts without a Redis error and `/readyz` answers 200.

## 4. Files on Cloudflare R2

1. Create a private bucket.
2. Create an API token that can read, write and delete objects in that bucket only.
3. Set:

```sh
OPENBOTS_STORAGE_DRIVER=s3
OPENBOTS_S3_BUCKET=<bucket>
OPENBOTS_S3_ENDPOINT=https://<account id>.r2.cloudflarestorage.com
OPENBOTS_S3_ACCESS_KEY_ID=<key id>
OPENBOTS_S3_SECRET_ACCESS_KEY=<secret>
```

Leave the region and path style unset; the defaults suit R2. The server checks these at start and stops with a message naming what is missing. [Object storage](SELF_HOSTING.md#object-storage) has the full table.

Check: upload an avatar in the web app and see an object appear under `orgs/<organization id>/` in the bucket.

## 5. Email through Resend

1. Add and verify the sending domain in Resend.
2. Set `RESEND_API_KEY` and `OPENBOTS_EMAIL_FROM`, such as `OpenBots <hi@example.com>`.

Without these, new accounts cannot confirm their email, so sign-up does not work. Never set `OPENBOTS_DEV_LOG_EMAIL_LINKS` in production: it writes verification codes to the log.

Check: sign up with a real address and receive the 6 digit code.

## 6. Computers on Fly Sprites

Each member gets one Sprite. The server provisions it from two files, `provision.sh` and `agent-bundle.tgz`, which it uploads into the Sprite.

1. Create a Sprites org token. Set `OPENBOTS_SPRITES_TOKEN`.
2. Build the provisioning files on Linux x86_64 with Node 24:

   ```sh
   bash docker/sprites/build-bundle.sh --source head
   ```

   It writes `agent-bundle.tgz`, `provision.sh` and `VERSION` to `docker/sprites/dist/`.

3. Put those three files where the server can read them and set `OPENBOTS_SPRITES_PROVISION_DIR` to that directory. **The managed image does not contain them.** Until that changes, build an image on top of it:

   ```dockerfile
   FROM ghcr.io/<you>/managed-server:<tag>
   COPY --chown=1000:1000 docker/sprites/dist /opt/openbots/sprites
   ENV OPENBOTS_SPRITES_PROVISION_DIR=/opt/openbots/sprites
   ```

4. If several installs share one Fly org, for example staging and production, give each its own `OPENBOTS_SPRITES_NAME_PREFIX`.
5. Leave `OPENBOTS_SPRITES_URL_AUTH=public`. Each computer's URL is open and guarded by that computer's own token.
6. Set `OPENBOTS_SPRITES_EGRESS` only if computers need hosts beyond the defaults and the model vendors.

Before trusting it, run the smoke test against the real account:

```sh
OPENBOTS_SPRITES_TOKEN=... pnpm --filter @openbots/computer sprites-smoke
```

Check: a signed in member starts their computer, it reaches "running", and a full reset deletes the old Sprite in the Fly dashboard. `openbots computers retired --org <organization id>` lists any that were not deleted.

## 7. Sign-in providers

Email sign-in needs nothing beyond step 5. Each of these is off until its settings are present:

- GitHub: `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, callback `<OPENBOTS_PUBLIC_URL>/api/auth/callback/github`.
- Google: `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, callback `<OPENBOTS_PUBLIC_URL>/api/auth/callback/google`.
- Apple: `APPLE_CLIENT_ID`, `APPLE_TEAM_ID`, `APPLE_KEY_ID`, `APPLE_PRIVATE_KEY`. The server refuses to start with only some of the four. Add `APPLE_APP_BUNDLE_ID` for the native button in the iOS app. Follow [Setting up Sign in with Apple](SELF_HOSTING.md#setting-up-sign-in-with-apple-managed-service) step by step; Apple needs the app's domain to be live on https first.

If people may hide their email from Apple, register the sending domain with Apple for email relay, or codes and invitations do not reach them.

## 8. Billing through Stripe

Do this in test mode first. Test and live mode are separate, so you will do it twice.

1. Make the products, prices, meter and webhook endpoint with the script. It prints every value below except the secret key:

   ```sh
   STRIPE_SECRET_KEY=sk_test_... pnpm --filter @openbots/ee-server setup-stripe --app-url https://app.example.com
   ```

2. Set `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_PRICE_PRO`, `STRIPE_PRICE_TEAM` and `STRIPE_PRICE_OVERAGE`.
3. Confirm in the Stripe dashboard that the webhook endpoint is `<OPENBOTS_PUBLIC_URL>/api/v1/billing/webhook` and receives `checkout.session.completed`, `customer.subscription.created`, `customer.subscription.updated`, `customer.subscription.deleted`, `invoice.paid` and `invoice.payment_failed`.
4. Turn on the customer portal in Stripe.

`OPENBOTS_BILLING=off` is refused with `NODE_ENV=production`, which the image sets. [ee/README.md](../ee/README.md#billing) explains the plans.

Check: with a test card, start a Pro trial, see the subscription in Stripe and the plan in Settings > Billing, then cancel it in the portal and see it change.

## 9. The server on Fly

There is no Fly configuration for the managed build in this repository yet, so these steps are a starting point.

1. Build and push the image from the repository root, then the image with the Sprites files from step 6:

   ```sh
   docker build -f ee/server/Dockerfile -t ghcr.io/<you>/managed-server:<tag> .
   ```

2. Generate the master key and store it somewhere safe:

   ```sh
   docker run --rm ghcr.io/<you>/managed-server:<tag> keygen
   ```

3. Create a Fly app in a US region, with an HTTP service on internal port 3000, a health check on `GET /readyz`, and Machines that are never stopped automatically. Workers and Routines run in the same process, so a stopped Machine stops scheduled work.
4. Set every setting from steps 1 to 8 and 10 to 11 with `fly secrets set`, plus:

   ```sh
   OPENBOTS_MASTER_KEY=<from keygen>
   OPENBOTS_PUBLIC_URL=https://app.example.com
   TRUSTED_PROXIES=<the address range Fly's proxy reaches the Machine from>
   OPENBOTS_CLIENT_IP_HEADER=fly-client-ip
   OPENBOTS_METRICS_TOKEN=<openssl rand -hex 32>
   ```

   The image already sets `OPENBOTS_DEPLOYMENT=managed`, `NODE_ENV=production`, `PORT=3000` and `OPENBOTS_ROLE=all`. Rate limits and webhook allowlists depend on `TRUSTED_PROXIES` being right: with it empty every request appears to come from Fly's proxy.

5. Deploy, then point `app.example.com` at the app and add the certificate (`fly certs add`).

To scale later, run separate process groups with `OPENBOTS_ROLE=api` and `OPENBOTS_ROLE=worker`. That only works with R2 from step 4, since the processes must share one file store.

Check: `https://app.example.com/healthz` and `/readyz` answer 200, and the sign-in page loads.

## 10. Shared Artifacts on Cloudflare

1. Add the Artifact domain to Cloudflare with a proxied wildcard DNS record, `*.example-artifacts.com`. Leave the bare domain unused.
2. In `apps/artifact-worker/wrangler.toml`, set `ARTIFACT_DOMAIN`, set `ORIGIN` to `OPENBOTS_PUBLIC_URL`, and add the route `*.example-artifacts.com/*`.
3. Generate a secret. Set it on the server as `OPENBOTS_ARTIFACT_EDGE_SECRET` and on the Worker:

   ```sh
   cd apps/artifact-worker
   wrangler secret put EDGE_SECRET
   ```

4. Set `OPENBOTS_ARTIFACT_DOMAIN=example-artifacts.com` on the server, restart it, then run `wrangler deploy`.

Public links are off for every organization until an owner or admin turns them on in Settings > Organization.

Check: share an Artifact with the organization, open its link while signed in, and confirm that a signed out browser is refused.

## 11. The waitlist (optional)

Skip this to let everyone in. To hold new accounts:

1. In PostHog, create a feature flag with the key `cloud-waitlist`, enabled, served to 100% of users.
2. Set `OPENBOTS_WAITLIST_POSTHOG_KEY` to the project API key. Set `OPENBOTS_WAITLIST_POSTHOG_HOST=https://eu.i.posthog.com` if the project is in the EU cloud.

To let people in, lower the rollout. Do not disable or delete the flag: the server treats a flag it cannot find as no answer and holds every account not yet let in. To let one person in by hand:

```sh
fly ssh console -C "openbots waitlist admit person@example.com"
```

Only the person's OpenBots user id is sent to PostHog. [ee/README.md](../ee/README.md#waitlist) explains how each answer is kept.

Check: with the flag at 100%, a new account sees the waitlist screen and `POST /api/v1/bots` answers 403 `WAITLISTED`. After `waitlist admit`, the same account can create a Bot.

## 12. The apps

The Mac and iOS apps take the Cloud address from their build:

- Mac: build with `OPENBOTS_CLOUD_URL=https://app.example.com` ([apps/desktop/README.md](../apps/desktop/README.md)).
- iOS: build with `EXPO_PUBLIC_OPENBOTS_CLOUD_URL=https://app.example.com`, and `OPENBOTS_IOS_APPLE_SIGN_IN=1` for the native Apple button ([apps/mobile/README.md](../apps/mobile/README.md)).

The server needs no setting for app sign-in. Apple requires account deletion inside an app that lets people create an account, and that is not built yet, so the iOS build cannot pass App Store review until it is.

## Final check

Run through this as a new person, on staging first:

1. Sign up by email and confirm the code.
2. Create an organization and start a trial with a Stripe test card.
3. Create a Bot, send it a message and get a reply.
4. Start the computer and run a coding session.
5. Upload a file and see it in R2.
6. Share an Artifact with the organization and open the link.
7. Invite a second address, accept the invitation, and see the seat count change in Stripe.
8. Do a full reset of the computer and see the old Sprite gone from Fly.
9. Sign in from the Mac app and the iOS app.
10. Revoke a device in Settings > Devices and see that app signed out.

## Upgrading

Deploy the new image. Migrations run at start, before the server takes requests. Migrations only add, so the previous image keeps working against the new schema while Machines are replaced, but rolling back to an image older than a migration is not tested.

When `docker/sprites` or the computer agent changes, rebuild the Sprites files (step 6) and ship them in the image. A new `VERSION` provisions each Sprite again at its next start.

## What has not been verified

- **Every external service.** No step has been run against a real account.
- **The Sprites adapter.** Run `sprites-smoke` before the first member does.
- **Neon with a pooled and a direct URL.** Tested locally with separate connections, not on Neon.
- **Upstash with the job queues.** The queues poll Redis, which may matter for request-based pricing.
- **The PostHog request format.** `POST <host>/flags?v=2` and the shape of its answer were written from knowledge of the API, not checked against PostHog's current documentation.
- **The usage reconciliation against Fly's bill.** The adapter is written from assumptions about the Sprites API. An export with `name` and `awake_seconds` columns works.
- **A Fly configuration for the managed server.** None exists in the repository, and the right `TRUSTED_PROXIES` value on Fly needs confirming.
- **The Sprites files in the image.** The managed image does not include them; step 6 works around that.
- **Storage in `/readyz`.** The readiness check does not test the bucket.

## Not built yet

- Deleting an organization or an account, and the job that deletes data 30 days after a subscription ends.
- A sweep for objects in the bucket that no row points at.
- Moving a self-hosted install to the managed service.
