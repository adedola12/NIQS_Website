# NIQS website: pause and restart runbook

The build was paused on **23 December 2026** at the owner's request, until NIQS are ready to
launch. Nothing was deleted. All times are WAT (UTC+1). All commands are for
**Windows PowerShell 5.1**; run them one at a time, in order.

> This repository is public. Never put passwords, keys or connection strings in this file.

## 1. What was paused

| Item | State now | When | What people see |
|---|---|---|---|
| API monitor (EventBridge rule `niqs-api-autofix-every-5-min`) | Disabled | 14:12 | Nothing. No restarts, no alert emails |
| Vercel project `niqsng-web-7k2m` (`niqs-website.vercel.app`) | Paused | 14:15 | Vercel "deployment paused" page (HTTP 503) |
| API (ECS service `niqs-api`, cluster `niqs`, eu-west-3) | Scaled to 0 servers | 14:23 | HTTP 503 from the load balancer |

**Not touched:** `niqs.org.ng` and `niqsng.org`. They run an older copy of the site on the
Institute's own web host, make no call to this API, and carry the Institute's email.
See `docs/GO_LIVE_DNS.md` before changing any DNS there.

**Kept as it was:** the database, the S3 bucket `niqs-assets-065634457992-eu-west-3` and its
CDN (`niqs.adlmstudio.com`), the secret `niqs/api`, all server images in ECR, and all four
CloudFormation stacks. The API keeps the same web address, so the client needs no change.

## 2. What still costs money

Measured 17 to 22 December 2026, before AWS credits.

| Item | About, per month |
|---|---|
| Load balancer | $19 |
| Its 3 public IP addresses | $11 |
| Alarms, secret, storage, images | $2 |
| **Remaining** | **$32** |
| Saved by the pause (server and its IP address) | $14 |

The load balancer is **shared with RichPort** (`richport-api`). It is expected to go only when
both services are deleted. Deleting `niqs-api` also gives it a **new web address** on return
(section 6). Do not delete either without the owner's yes.

The Atlas plan and its price could not be seen from this machine. Check them in Atlas.

## 3. Backups

Taken 23 December 2026, on the owner's PC: `D:\niqs-pause-backup\2026-12-23`
(readable by that Windows user and administrators only; it contains secrets).

| Folder | Contents |
|---|---|
| `db` | All 31 collections, 639 documents, with indexes and checksums. Test-restored the same day with no mismatches |
| `cloudinary` | All 470 images the database points to, and `url-map.json` |
| `git` | `niqs-all-branches.bundle`: every branch, including `feat/brand-palette` and `review/pr-2-merge`, which are not on GitHub |
| `local-files` | Files that were only on the PC: environment files, portrait-tool assets, site zips, the November 2026 handover files |
| `restore.js` | Restores `db`. It refuses a database that already holds data |

S3 files: `D:\aws-exit-kit\s3\niqs-assets-065634457992-eu-west-3`, 676 files, matched against
the live bucket by name and size. Last known good server image: `niqs-api:2026-11-01-1842`.

To restore the database, only if the live one is lost, into a **new, empty** database:

```powershell
Set-Location C:\Users\ADLM\source\repos\niqs-website\server; npm ci
```
```powershell
$env:TARGET_URI = Read-Host "Paste the new MongoDB connection string, including the database name"
```
```powershell
node D:\niqs-pause-backup\2026-12-23\restore.js C:\Users\ADLM\source\repos\niqs-website\server
```
```powershell
Remove-Item Env:TARGET_URI
```

Then put the new connection string in the `niqs/api` secret as `MONGO_URI`, in the AWS console.

## 4. Restart, in this order

**Step 1. Wake the database.** Sign in to MongoDB Atlas and open the NIQS cluster. If it says
Paused, click **Resume** and wait until it is ready. A free cluster pauses itself after 30 days
without activity, and connecting to it does not wake it.

**Step 2. Set the AWS profile and region for this window.**

```powershell
$env:AWS_PROFILE = "adlm-deploy"; $env:AWS_REGION = "eu-west-3"; $env:AWS_DEFAULT_REGION = "eu-west-3"
```

**Step 3. Allow the API to run again** (1 server minimum, 4 maximum, as before).

```powershell
aws ecs update-express-gateway-service --service-arn arn:aws:ecs:eu-west-3:065634457992:service/niqs/niqs-api --scaling-target "minTaskCount=1,maxTaskCount=4,autoScalingMetric=AVERAGE_CPU,autoScalingTargetValue=60" --query "service.status.statusCode" --output text
```

**Step 4. Start one server.**

```powershell
aws ecs update-service --cluster niqs --service niqs-api --desired-count 1 --query "service.desiredCount" --output text
```

Allow about 10 minutes. Repeat this until it prints `1  1  COMPLETED`:

```powershell
aws ecs describe-services --cluster niqs --services niqs-api --query "services[0].[desiredCount,runningCount,deployments[0].rolloutState]" --output text
```

**Step 5. Check the API** (section 5, first two checks). Do not go on until they pass.

**Step 6. Unpause the website.** In Vercel, open project `niqsng-web-7k2m`; the paused notice
has the button to resume it. Or from PowerShell, after a one-time `npx vercel@65.9.0 login`:

```powershell
npx vercel@65.9.0 api "/v1/projects/prj_rGyEtBnyAkAwAaMKh0y6E0pnFw7T/unpause?teamId=team_QkP0U9VPIfrgg0Nl4HxFFEeN" -X POST
```

**Step 7. Turn the monitor back on, last.** If it is on while the API is down, it restarts the
API and sends emails.

```powershell
aws events enable-rule --name niqs-api-autofix-every-5-min
```

Going live on `niqs.org.ng` is a separate job: follow `docs/GO_LIVE_DNS.md`, email steps first.

## 5. Is it healthy?

```powershell
$api = "https://ni-1f3bf703b9454759bba61dc4f166eb0f.ecs.eu-west-3.on.aws/api"
```
```powershell
Invoke-RestMethod "$api/health"
```

Expect `status: ok` and `mongo: connected`. If mongo is disconnected, redo step 1, and check
that Atlas Network Access still allows `0.0.0.0/0`.

```powershell
(Invoke-WebRequest -UseBasicParsing "$api/past-presidents").StatusCode
```

Expect `200`. Then:

```powershell
(Invoke-WebRequest -UseBasicParsing "https://niqs-website.vercel.app/").StatusCode
```

Expect `200`. In a browser, check the home page, a chapter page with portraits, a QS Connect
edition (its pages come from S3), the member figures, and an admin sign-in.

If the API does not start, read its log:

```powershell
$env:AWS_CLI_OUTPUT_ENCODING = "utf-8"
```
```powershell
aws logs tail /aws/ecs/niqs/niqs-api-d34e --since 30m
```

## 6. If the API service was deleted in the meantime

Redeploy it with `infra/README.md`, step 4, using image `niqs-api:2026-11-01-1842` and
`IncludeStatsSecret=true`. The address will be new. Update it in `client/.env.production`
(`VITE_API_URL`) and in the monitor stack's `ApiBase`, then let Vercel rebuild.

## 7. What can go stale during the pause

| Item | Check before launch |
|---|---|
| Database | A free Atlas cluster pauses after 30 days idle (late January 2027). Atlas emails the account owner a week before. If its version becomes too old to resume, use the backup |
| CDN certificate `niqs.adlmstudio.com` | Expires 15 February 2027. AWS renews it by itself while its DNS record in Route 53 stays in place. Do not remove that record |
| Domains `niqs.org.ng`, `niqsng.org` | Belong to NIQS. Ask them to confirm the renewal dates |
| Member statistics key | Issued by NIQS. If it is changed, member figures fall back to fixed text; update `NIQS_STATS_API_KEY` in the `niqs/api` secret |
| Cloudinary | Holds the portraits. Keep the account open and check it was not disabled for inactivity |
| Dependencies | Run `npm audit` in `server` and `client`. The server image uses Node 22, whose support ends in April 2027; move to a newer version if launching after that |
| CloudFormation | The `niqs-api` stack still records a minimum of 1 server, so **any deploy that changes that stack can start the API again** |
| Content | Names, chapters and events were last edited on 9 November 2026. Ask the Secretariat for changes |
| Unfinished work | None pending on 23 December 2026: the digital library, job portal and QS Connect reader are in `main`, and the server code had not changed since the running image was built. If `server/` changes later, build a new image (`infra/README.md`, step 3) |
