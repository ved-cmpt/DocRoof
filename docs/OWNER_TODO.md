# Owner-only actions

These steps need the repository owner's accounts, money decisions or judgement.

**Remaining:** review the open Dependabot PRs (section 1) and the optional decisions in section 4. Deployment is
done: https://docroof.onrender.com.

## 1. Publish the repository on GitHub — DONE (2026-11-15)

- `gh search repos docroof` returned no repositories, so there was no name conflict.
- Public repository: https://github.com/ved-cmpt/DocRoof. Description, topics and homepage
  (https://docroof.onrender.com, set 2026-12-15) are set.
- CI is green on `main`. The first run failed because `Infrastructure/Data` was ignored; PR #4 fixed it.
- `main` is protected: PR required (0 approvals), required check `ci-ok`, force-push and deletion blocked.
  Admins are not included in the rules ("Do not allow bypassing" is off). Turn that on in Settings → Branches if
  every change, including your own, should go through a PR.
- Release: https://github.com/ved-cmpt/DocRoof/releases/tag/v1.0.0
- **To do:** open Dependabot PRs #1 (docker), #2 (actions) and #8 (npm). Review them and merge each one once
  `ci-ok` is green. After merging, redeploy on Render (Manual Deploy, `autoDeploy` is off) and rerun the smoke test.

## 2. Set the GitHub link on the site — DONE (2026-11-15)

`GITHUB_URL` in `web/src/app/shared/site.ts` is `https://github.com/ved-cmpt/DocRoof` (PR #4).

## 3. Deploy (free tier) — DONE (2026-12-15)

Live at https://docroof.onrender.com (Render free web service + Azure SQL Database free offer, database `docroof`).
The smoke test passed against it and the result is in docs/STATUS.md; the repository homepage points to it.
Keep the Azure free-offer limit behaviour on **auto-pause** so the database cannot bill.

## 4. Optional decisions

- Language-model extraction stays disabled unless you choose a provider and set the `Extraction__*` variables
  (docs/EXTRACTION.md). It may cost money; keep the daily quota small.
