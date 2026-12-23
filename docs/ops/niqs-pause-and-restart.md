# NIQS website: pause and restart runbook

The build was paused on **23 December 2026** at the owner's request, until NIQS are ready to
launch. Later that day, also on the owner's yes, the API service was **deleted** to remove its load
balancer. A restart creates a new API with a **new address**. All times are WAT (UTC+1). All commands are for
**Windows PowerShell 5.1**; run them one at a time, in order.

> This repository is public. Never put passwords, keys or connection strings in this file.

## 1. What was paused

| Item | State now | When | What people see |
|---|---|---|---|
| API monitor (EventBridge rule `niqs-api-autofix-every-5-min`) | Disabled | 14:12 | Nothing. No restarts, no alert emails |
| Vercel project `niqsng-web-7k2m` (`niqs-website.vercel.app`) | Paused | 14:15 | Vercel "deployment paused" page (HTTP 503) |
| API (ECS service `niqs-api`, cluster `niqs`, eu-west-3) | Scaled to 0 at 14:23, then **deleted** with its stack `niqs-api` | 14:36 | The old address no longer exists |

**Not touched:** `niqs.org.ng` and `niqsng.org`. They run an older copy of the site on the
Institute's own web host, make no call to this API, and carry the Institute's email.
See `docs/GO_LIVE_DNS.md` before changing any DNS there.

**Kept as it was:** the database, the S3 bucket `niqs-assets-065634457992-eu-west-3` and its
CDN (`niqs.adlmstudio.com`), the secret `niqs/api`, all server images in ECR, and the other three
CloudFormation stacks (`niqs-foundation`, `niqs-build`, `niqs-api-autofix`).

## 2. What still costs money

About $2 a month on AWS, before credits: secret, storage and images. The load balancer that was
shared with RichPort, and its 3 public IP addresses (about $30 a month), went on 23 December 2026.

After a restart expect about $44 a month again: about $14 for the server and $30 for a new load
balancer.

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

Settings of the deleted service and stack: `aws-pre-delete` in the same backup folder.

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

**Step 3. Create the API again.** First bring `C:\Users\ADLM\source\repos\niqs-website` up to date
with `main`. The values below are the ones in use when the stack was deleted; the rest were
template defaults.

```powershell
aws cloudformation deploy --template-file C:\Users\ADLM\source\repos\niqs-website\infra\cloudformation\02-service.yml --stack-name niqs-api --parameter-overrides "ProjectName=niqs" "ImageUri=065634457992.dkr.ecr.eu-west-3.amazonaws.com/niqs-api:2026-11-01-1842" "ClientUrl=https://niqs-website.vercel.app,https://niqs.org.ng,https://www.niqs.org.ng,https://niqsng.org,https://www.niqsng.org,https://niqsng-web-7k2m.vercel.app,http://localhost:5173,http://localhost:5188" "IncludeStatsSecret=true"
```

Allow about 10 minutes.

**Step 4. Get the new address.**

```powershell
$api = aws cloudformation describe-stacks --stack-name niqs-api --query "Stacks[0].Outputs[?OutputKey=='ApiEndpoint'].OutputValue" --output text; $api
```

Then change `VITE_API_URL` in `client/.env.production` to that address followed by `/api`, and merge
it to `main`. Check first that no `VITE_API_URL` is set in the Vercel project, as it would win.

**Step 5. Check the API** (section 5, first two checks). Do not go on until they pass.

**Step 6. Unpause the website.** In Vercel, open project `niqsng-web-7k2m`; the paused notice
has the button to resume it. Or from PowerShell, after a one-time `npx vercel@65.9.0 login`:

```powershell
npx vercel@65.9.0 api "/v1/projects/prj_rGyEtBnyAkAwAaMKh0y6E0pnFw7T/unpause?teamId=team_QkP0U9VPIfrgg0Nl4HxFFEeN" -X POST
```

Unpausing brings back the 9 November 2026 build, which calls the **old** address. Vercel builds
nothing while paused, so now **redeploy `main`**.

**Step 7. Point the monitor at the new API, then turn it on, last.** Redeploy it with
`infra/autofix/README.md`, setting `ApiBase` to the new address (no `/api`) and `LogGroup` to the new
service's log group (find it with `aws logs describe-log-groups --log-group-name-prefix /aws/ecs/niqs`).
If it is on while the API is down, it sends emails. Then make sure it is on:

```powershell
aws events enable-rule --name niqs-api-autofix-every-5-min
```

Going live on `niqs.org.ng` is a separate job: follow `docs/GO_LIVE_DNS.md`, email steps first.

## 5. Is it healthy?

These use `$api` from step 4, in the same window.
```powershell
Invoke-RestMethod "$api/api/health"
```

Expect `status: ok` and `mongo: connected`. If mongo is disconnected, redo step 1, and check
that Atlas Network Access still allows `0.0.0.0/0`.

```powershell
(Invoke-WebRequest -UseBasicParsing "$api/api/past-presidents").StatusCode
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
aws logs tail (aws logs describe-log-groups --log-group-name-prefix /aws/ecs/niqs --query "sort_by(logGroups,&creationTime)[-1].logGroupName" --output text) --since 30m
```

## 6. The old API address

`ni-1f3bf703b9454759bba61dc4f166eb0f.ecs.eu-west-3.on.aws` is gone for good. Steps 3, 4 and 7 replace it
everywhere it was used. Other files in this repository may still mention it.

## 7. What can go stale during the pause

| Item | Check before launch |
|---|---|
| Database | A free Atlas cluster pauses after 30 days idle (late January 2027). Atlas emails the account owner a week before. If its version becomes too old to resume, use the backup |
| CDN certificate `niqs.adlmstudio.com` | Expires 15 February 2027. AWS renews it by itself while its DNS record in Route 53 stays in place. Do not remove that record |
| Domains `niqs.org.ng`, `niqsng.org` | Belong to NIQS. Ask them to confirm the renewal dates |
| Member statistics key | Issued by NIQS. If it is changed, member figures fall back to fixed text; update `NIQS_STATS_API_KEY` in the `niqs/api` secret |
| Cloudinary | Holds the portraits. Keep the account open and check it was not disabled for inactivity |
| Dependencies | Run `npm audit` in `server` and `client`. The server image uses Node 22, whose support ends in April 2027; move to a newer version if launching after that |
| CloudFormation | Step 3 starts a server at once (minimum 1). Do not run it before launch |
| Content | Names, chapters and events were last edited on 9 November 2026. Ask the Secretariat for changes |
| Unfinished work | None pending on 23 December 2026: the digital library, job portal and QS Connect reader are in `main`, and the server code had not changed since the running image was built. If `server/` changes later, build a new image (`infra/README.md`, step 3) |
