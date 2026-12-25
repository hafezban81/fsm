# FSM Fire Safety Checklist

Half-yearly tenanted-space fire safety inspection for SMIE and AMK Pk1. This page is the quick reference for the project: where things live and who uses them. Never put passwords or secret keys here.

## Links

| What | Where |
|---|---|
| Live app | https://fsm.snaplog.online |
| Code repo | https://github.com/hafezban81/fsm |
| Domain | fsm.snaplog.online |
| Hosting | GitHub Pages, from the `main` branch of this repo |
| Database | Supabase project **"Tech"**, same project as SnapLog |
| Database address | https://bhhpyhocacoldqiaxdql.supabase.co |
| Photo storage | Private `fsm-photos` bucket |

Sister apps: [SnapLog](https://snaplog.online) and [Photos](https://photos.snaplog.online).

## What it does

- Management dashboard for coverage, high-risk progress, open findings, overdue rectifications, and extinguisher / hosereel servicing alerts
- Unit directory for SMIE (Sin Ming) and AMK Pk1, with risk tiers High / Middle / Low / Vacant-Unchecked
- On-site checklist for the 9 inspection sections, with Pass / Fail / Pending / N/A, Yes / No screening, hazard checks (No = OK, Yes = Issue), due dates, photos, and follow-up visits
- Follow-up tracker and revisit schedule
- Editable checklist template
- Print / PDF and Excel export

## How it's set up

- The app is a single web page (`index.html`). Units, visits, answers, photos, and the checklist template are stored in Supabase.
- Hosting: GitHub Pages serves the page; `CNAME` points it to fsm.snaplog.online.
- Changes go in through a branch and a pull request, merged to `main`. Each change bumps `APP_VER` at the top of the script in `index.html`.
- SheetJS loads only when someone exports Excel, so the first page load stays small.

## Accounts

Only FSM accounts can open the data. Log in with a short name (`admin` or `ismail`) or a full email. The app tries `@snaplog.app` then `@snaplog.online`.

Current FSM users live in `fsm_users`:

- `admin@snaplog.app` — Hafez (admin)
- `ismail@snaplog.app` — Ismail (FSM)

A SnapLog or Photos login that is not in `fsm_users` is signed out with an unauthorized message.

To add a user: create the Auth user in Supabase, then insert the same email into `fsm_users`.

## Security

- The code is public. The Supabase address and publishable key in `index.html` are designed to be public.
- Data is protected by login and by Row Level Security on every `fsm_*` table and on the `fsm-photos` bucket.
- The Supabase secret (service role) key must never be put in the code or in this README.

## GitHub Pages

After this app is on `main`:

1. Open the repo **Settings**, then **Pages**.
2. Set the source to **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Confirm the custom domain is `fsm.snaplog.online`.
