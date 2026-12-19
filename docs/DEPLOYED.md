# Deployed state of the Fly app `paywall-optimizer`

## 2026-12-19 06:31 UTC — Fly release v3 (secret change only, no code deploy)

- Changed: `SUPABASE_SERVICE_ROLE_KEY` now holds a new Supabase secret API key (`sb_secret_…`, named
  `paywall_optimizer` in project `mlofjzlmncgnhxbiuemf`, created 2026-12-18 for this app only).
- Why: the old value was the project's legacy `service_role` JWT, which leaked in the public history of
  tsushanth/SummaryAI (commit ad39cec). Supabase legacy keys on that project were disabled on 2026-11-05, so
  since then every Supabase call from this app returned 401. Owner approved the rotation on 2026-12-18.
- Image unchanged: same image as release v2 (main at 187aa20 when v2 was made). `flyctl secrets import` restarted
  the machine on that image.
- Checks after the change: `/health` 200; a read of `experiments` from inside the machine with the app's env
  went from 401 to 200; no errors in the logs after the restart.
- claudevin: this repo is not enabled in its config, so there were no deploy-notes to check.
