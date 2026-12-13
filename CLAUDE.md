# Murphyys.github.io — Portfolio

Static portfolio site on GitHub Pages (user site, served from `main`). No framework, no build.

> Global rules (Thai replies, git identity, round-trip): `~/.claude/CLAUDE.md`. Dev rules: `dev/CLAUDE.md`.

## Rules

- **Content lives in `journey.json`.** Change `index.html` / `cv.html` only for layout/behaviour. A new career/research event usually needs both a timeline entry and its `cv` entry; bump `cv.updated`.
- **Public repo, public page.** Everything here is visible to anyone, including git history and this file.
  Add only facts that are already meant to be public. Before adding anything personal, check the
  privacy list in the vault note `wiki/meta/2026-10-07-session-portfolio-website.md` (private) — never copy that list here.
  Numbers must match the vault (`ice` entity family); check before writing them.
- **Private project repos** (cutkit, home-bot, gmail-discord-summary, claude-usage-dashboard, icebrain): `"private": true`, no GitHub link.
- **Finly** links to the live app, not GitHub.
- Unsubmitted papers stay "In preparation" — no venue results or content beyond what is public.
- Tone: English, plain, first person. Era names are epic, each with a plain subtitle. Formal: no hobby items on the timeline
  (JLPT N3 was removed 2026-10-08; Japanese stays only in `cv.languages`).
- **Certificates** live in the top-level `certs` list + `images/certs/` (see README) — all of them in that one section, cross-linked to
  their event via `event`. Before publishing a scan, mask anything beyond the name: done so far — ITPE (certificate no.), UEC (birth date,
  student ID, certificate no.) and Kushiro (birth date); those two are scanned PDFs with no text layer, so the masks are pixel boxes
  (re-check by eye after any re-render). `TESA_Team.pdf` is never published (teammates' names); use the single-name `TESA.pdf` only.
- **Hero cutout** (`images/portrait-cutout.webp`) was made with `hyperframes remove-background` from `dev/cutkit-hyperframes`
  (`--device dml`) on the 600² portrait, then trimmed to the alpha bounding box. A higher-resolution source would sharpen it; the round
  `portrait.jpg` stays as the fallback and `og:image`.
- **Photos** in `images/` are re-encoded copies (≤1600px, EXIF stripped), ≤4 per event, chosen for a formal page — the originals stay with Ice.
  Both themes share one warm palette: light sepia and its dark inversion (`--bg #15130f`, `--surface #1f1b16`, brass accents). Keep the two
  dark blocks in `index.html` identical, and `cv.html` in step; the CV print block always forces the light set.
- **Journey globe** (`globe.js`, "You are here"): data = `places` in `journey.json`, city centres only. Keep the jsDelivr versions pinned
  (`three@0.170.0`, `topojson-client@3.1.0`, `world-atlas@2.0.2`) and the import lazy — the first screen must not pay for Three.js.
  Colours come from the CSS tokens, so the theme rules above cover it. Reusable lessons: vault `wiki/concepts/threejs-on-static-sites.md`.
  Night shading follows the real sun (`subsolar()`, refreshed every minute); label de-overlap + SVG leaders run every frame — with only
  3 places it rarely triggers, so test it with extra nearby places on a scratch globe.
- **Thesis demo** (`ips3d.js` + `data/ips.json`, Thesis dialog): the public capstone dataset only — never ICECC paper content. Regenerate the
  data with `tools/export_ips.py` (README); it pins the published config and `kd_tree` because tied neighbours make the MDE depend on the
  search algorithm (2.226 m vs published 2.225 m — Ice accepted this run 2026-10-15). AP positions and floor outlines are estimates and the
  page says so; keep that wording. The 2D toy demo in `index.html` stays as the no-WebGL fallback.
- Test with a local server (`python -m http.server`) at desktop and phone width; no horizontal scroll. Globe/demo fallback: `?nowebgl=1`.
  In the Claude desktop browser pane, rAF and IntersectionObserver pause while the pane is hidden — take screenshots to drive frames.

## Credentials & access

> What this project holds or uses, by name only (never values). Revoke from the last column. Every Murphyys repo can also be read (and have issues opened) by the dashboard's fine-grained PAT `hermes-dashboard` — see hermes-jobs. Adding or removing a secret → update this table in the same commit.

| Credential | Kind | Stored where | Can do | Used by | Revoke / rotate at |
|---|---|---|---|---|---|
| `DISCORD_DEPLOY_WEBHOOK_URL` | Discord webhook | GitHub Actions secret (this repo) | post to #deploy_push-status | `deploy-notify.yml` | Discord #deploy_push-status → Integrations → Webhooks, then `gh secret set` (likely the same webhook as finance-app / home-bot) |

## Pending / Known issues

- [ice] P-znsc **Update LinkedIn:** the profile is outdated; update it (merged dual-degree Education entry, TA and PindAI lines; degree name is "IoT System and Information Engineering" with no "s" — Ice confirmed 2026-10-10, the vault's LinkedIn copy still says "Systems"; don't add the ICECC publication — withdrawn 2026-11-14), then consider a shorter custom URL and update `profile.linkedin`. Full to-do list: vault `wiki/meta/2026-10-07-session-portfolio-website.md` § Pending; ready-made text there: LinkedIn copy v2, the GitHub Bio line, the Publications list (merged from backlog B-56t4, 2026-12-13).
- [ice] P-n2ye **Demo clips:** when Ice sends a link for cutkit / Home bot / Gmail digest / Second brain, set `video` on that build.
- [ice] P-pyb4 **ITC-CSCC on IEEE Xplore → DOI + Google Scholar:** once the paper is listed (expected mid-September, still not on Xplore/Crossref on 2026-12-10), paper1 badge → "Published" + DOI link (timeline + CV), then add `profile.scholar` and show it in Contact (ORCID is done, `1e4252c`).
- [ice] P-4pb6 **Review CV Skills.**
- [todo] P-umxd **Resume for employers** (separate from the academic CV).
- [ice] P-5yyp **DC-HKNN accuracy figure on the site (2026-12-10):** `journey.json` quotes 2.225 m (thesis text + the `tools/export_ips.py` check), which comes from the notebook setup with the index leak; the clean RSSI-only result is ~3.9 m (vault `ICECC 2027` § Audit). Decide whether to change the number before the journal version is out.

## Gotchas

> Permanent rules and caveats moved out of Pending on 2026-11-26: they never close, so they don't belong on the dashboard's pending list.

- Hero: Ice tried the "pop-out" variant (photo inside the disc) and reverted to the plain cutout — don't re-propose it.
- YouTube: only the thesis presentation is linked; the two internship recordings and the channel stay in the vault by Ice's choice.

