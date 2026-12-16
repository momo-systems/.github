# PROJECT_STATE — .github

**Version:** 0.1.0 (org brand assets)
**Scope:** Organization profile repo (`profile/README.md` directory table,
`profile/assets/` org banner and lockup from the Momo Systems brand kit).
**Authoritative docs:** `profile/README.md`,
`../momo-brand/BRAND.md`,
`../momo-engine/docs/adr/0007-org-and-repo-composition.md`.

## What this is

The `momo-systems/.github` profile repository. `profile/README.md` lists the 28
public/private org repositories (except local-only `momo-game-creator`). Org
brand assets were added from the Momo Systems brand kit (sourced from
`C:\Users\Sadik Pranto\Desktop\momo-logo-and-brand-kit.zip`, SHA256
`A5CED1FC80A485CAAAE821E0CA57F643CA14C016048053237B9FFFB7CBD49B82`), copied
byte-identical into `momo-brand/assets/org/` and into `profile/assets/`.

## Verified

| Check | Evidence |
|---|---|
| Assets | `profile/assets/org-banner.png` and `profile/assets/org-lockup-white-on-charcoal.png` copied byte-identical; SHA256 match to the zip extraction and to `../momo-brand/assets/org/` (`org-banner.png` = 1-cover.png A0AE997C..., lockup = momo-lockup-white-on-charcoal.png 31E8EB9C...) |
| Profile README | Keeps the full repository table and "All repositories" line; banner and lockup added via raw GitHub URLs for reliable org-profile rendering |
| Repo files | `profile/README.md`, `profile/assets/org-banner.png`, `profile/assets/org-lockup-white-on-charcoal.png`, `PROJECT_STATE.md` |

## Open

- Relative vs raw image URLs: raw GitHub URLs chosen for reliable GitHub org-profile rendering.

## Next action

None - profile is published; org brand kit home is momo-brand.
