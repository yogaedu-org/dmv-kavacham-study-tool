# Documentation audit: yogaedu-org/dmv-kavacham-study-tool

> TL;DR Gap map of this repo's documentation, checked against its code, config and history on 2026-12-15. Proposals only: nothing in the docs was changed. Tracked in kaanchan/mooladhara epic #1284.

> **Correction, 2026-12-18 (KA on a call):** the push-to-a-branch rule is for Claude Duet's own work only. It does not override this repo's own push rules: KA works on main in some repos on purpose, for fast iteration. So every finding below that calls a push or commit to main "wrong", "stale" or "not compliant" is withdrawn. Steps that push to main here stay as they are.

- Default branch at audit: `main`, last commit 2026-11-12; 182 tracked files, 6 operational docs (README, CLAUDE.md/AGENTS.md, docs/, specs, setup guides; content such as chapters and transcripts excluded).
- Sources: a mechanical pass (`docaudit.py`, 0.1 s for this repo) over every operational doc, plus, where present below, a judgment pass by a Claude reviewer who read the main docs and checked claims against code. Mechanical leads are leads, not verdicts: in the repos reviewed by hand, roughly half of the path and push leads were false alarms (relative paths, other repos, runtime files).
- Full machine-readable findings: `claude-duet/reports/docs-audit-findings.json` on this branch.

## Judgment pass (claims checked by reading docs and code)

### What the docs say vs what is there
Yes for the app; partly for the repo. README describes the PWA, its data/config/i18n files, the eight `js/` modules and the three checks exactly as tracked (config.json drives categories and features as claimed). It does not mention `rnd/` (114 of 182 files: audio-alignment and sung-translation R&D) or `figures/`, the CHANGELOG still files the ES-module split as "Unreleased on branch fix/10-es-modules" though it is on main, and the deploy protocol in README and CLAUDE.md tells agents to push straight to `main`.

### Checked claims
| Doc:line | Claim (short) | Result | Evidence |
|---|---|---|---|
| README.md:1 | live demo at yogaedu-org.github.io/dmv-kavacham-study-tool/ | UNVERIFIABLE | proxy refused the host from this session |
| README.md:3, :40 | app fetches `data/verses.json`, needs HTTP(S) | OK | js/state.js:25 `fetch('data/verses.json')` |
| README.md:42 | config.json holds metadata, flags, locales, category registry | OK | config.json `app`, `features`, `categories` (key/dataField/cssVar/color) |
| README.md:45-55 | eight ES modules, entry js/main.js | OK | js/{config,controls,filters,i18n,main,render,state,util}.js tracked |
| README.md:78-80 | three node checks | OK | tests/validate-data.js, feedback-prefill.mjs, controls-overflow.mjs tracked |
| README.md:86, CLAUDE.md:11 | `python tools/stamp-version.py` rewrites buildWhen/buildCommit | OK | tools/stamp-version.py tracked; index.html:222 stamp `2026-10-16 ... 4196326` |
| CLAUDE.md:4, README.md:87 | deploy = `git push origin main` | WRONG (vs rule 1) | main waits for KA; the last unit arrived by PR #54 from branch wave29/fix-... (56f177e), not by a direct push |
| README.md:90-111 | file structure | PARTLY | omits rnd/ (114 files), figures/ (10), design/ (3), .github/ISSUE_TEMPLATE, i18n/review-flags.json |
| README.md:37 | Vite single-file build tracked in #33 | UNVERIFIABLE | no build config tracked (consistent with "not built") |
| CHANGELOG.md:8 | `[Unreleased] — on branch fix/10-es-modules` | STALE | js/ modules are on main; config.json version 2.1.0 has no CHANGELOG entry |
| .claude/pm/PENDING-TASK.md:1 | resume from FRESH-START-2026-10-16-post-43-hotfix.md | OK (dated) | file tracked; nothing newer although wave27-29 work landed 2026-11-10..12 |

### Missing documentation
- No CI: README "Checks" are manual; `.github/` holds only an issue template, so the three checks never run on push or PR.
- `rnd/` has two READMEs but the root README never points to them; rnd scripts depend on sister repos (navaratri-sadhana, shruti-transcript) at laptop paths (rnd/kavacham-audio-alignment/scripts/align_kavacham_padas.py:32-34).
- Release/versioning: config.json `version: 2.1.0` vs CHANGELOG with only an Unreleased head; no rule for when to bump.
- Pages source settings (branch/folder) not stated beyond "from main".

### KA rules
- Rule 1 (push): not compliant. CLAUDE.md:4-14 and README.md:87 make `git push origin main` the agent's deploy step; under the current rule agents push the working branch and main (= deploy) waits for KA. Needs rewording to "open a PR; KA merges, then stamp".
- Rule 2 (timing): not compliant. Mechanical `tests-no-runtime`; the three node checks print results without duration.
- Rule 3 (config): compliant for the app (config.json + i18n/*.json drive features and categories). Not compliant in rnd/: 10 hardcoded laptop paths (e.g. rnd/kavacham-audio-alignment/scripts/build_kavacham_review.py:17-21). No notification pipeline (static site).

### Mechanical leads reviewed
- hardcoded-setting rnd/kavacham-audio-alignment/scripts/* (10) -> confirmed (R&D scripts).
- broken-path rnd/kavacham-audio-alignment/dmv-kavacham/README.md:17 `bench/align.py` -> confirmed: refers to the shruti-transcript bench (see align_kavacham_padas.py:33), not a local path; README should say so.
- tests-no-runtime -> confirmed.

## KA rule 1: pushing is mandatory (old "never push" rule retired)

| File:line | Wording (short) | What it is |
|---|---|---|
| `README.md:87` | git commit -am "chore(deploy): stamp version" && git push origin main | names a push to main: check against "main waits for KA's gate" (may be an intended Pages deploy step; KA to confirm) |
| `CLAUDE.md:14` | 4. `git push origin main` → Pages rebuilds; verify the stamp is current on the live site. | names a push to main: check against "main waits for KA's gate" (may be an intended Pages deploy step; KA to confirm) |

## Mechanical findings

| Kind | Count |
|---|---|
| Doc names a path that does not exist at HEAD | 1 |
| Hardcoded path, host or port in code (KA standard: everything from config) | 10 |
| Tests exist but none report run time (KA standard) | 1 |

### Doc names a path that does not exist at HEAD

- `rnd/kavacham-audio-alignment/dmv-kavacham/README.md:17` `bench/align.py`: no file or folder with that path in the tracked tree at HEAD (and not a gitignored local file)

### Hardcoded path, host or port in code (KA standard: everything from config)

- `rnd/kavacham-audio-alignment/scripts/align_kavacham_padas.py:32` literal `C:\Users\kaanchan\Projects\Yoga\Navaratri Online Sadhana` (guess)
- `rnd/kavacham-audio-alignment/scripts/align_kavacham_padas.py:33` literal `C:\Users\kaanchan\Projects\AI\shruti-transcript\bench` (guess)
- `rnd/kavacham-audio-alignment/scripts/align_kavacham_padas.py:34` literal `C:\Users\kaanchan\bin\FFmpeg\ffmpeg-latest\bin\ffmpeg.exe` (guess)
- `rnd/kavacham-audio-alignment/scripts/apply_kavacham_review.py:24` literal `C:\Users\kaanchan\Projects\Yoga\Navaratri Online Sadhana` (guess)
- `rnd/kavacham-audio-alignment/scripts/apply_kavacham_review.py:26` literal `C:\Users\kaanchan\bin\FFmpeg\ffmpeg-latest\bin\ffmpeg.exe` (guess)
- `rnd/kavacham-audio-alignment/scripts/build_kavacham_review.py:17` literal `C:\Users\kaanchan\Projects\Yoga\Navaratri Online Sadhana` (guess)
- `rnd/kavacham-audio-alignment/scripts/build_kavacham_review.py:20` literal `C:\Users\kaanchan\bin\FFmpeg\ffmpeg-latest\bin\ffmpeg.exe` (guess)
- `rnd/kavacham-audio-alignment/scripts/build_kavacham_review.py:21` literal `C:\Users\kaanchan\miniconda3\envs\langseg\python.exe` (guess)
- `rnd/kavacham-audio-alignment/scripts/snap_kavacham_ends.py:18` literal `C:\Users\kaanchan\Projects\Yoga\Navaratri Online Sadhana` (guess)
- `rnd/kavacham-audio-alignment/scripts/snap_kavacham_ends.py:20` literal `C:\Users\kaanchan\bin\FFmpeg\ffmpeg-latest\bin\ffmpeg.exe` (guess)

### Tests exist but none report run time (KA standard)

- `tests/controls-overflow.mjs:0` `3 test files, no sign any of them report run time`: KA standard: every long-running test, harness or suite reports how long it took (guess)

## Proposed next steps (for KA to accept or decline)

1. Fix or remove dead path references (start with moved paths: the new location is known).
2. Make the test runner print its total run time (e.g. pytest --durations=0 plus a wall-clock line).

The common docs standard and the cross-repo summary are on kaanchan/mooladhara, branch `claude-duet/inbox`, folder `claude-duet/proposals/` (see the epic).
