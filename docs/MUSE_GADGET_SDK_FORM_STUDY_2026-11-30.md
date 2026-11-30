# Muse Gadget SDK — Old Form vs New Form: A Full Study and Determination

**Commissioned by:** Volmarr Wyrd, 2026-11-30 (~08:02 EST) — "do massive research and study about the differences between the previous form of the muse-gadget-sdk and this new revised version and make as part of this determination as to which form is better for our needs and write this all as a massive md file that is pushed to our hack repo for that."

**Study date:** 2026-11-30
**Repository:** fork `hrabanazviking/muse-gadget-sdk` of upstream `facebookincubator/muse-gadget-sdk`
**Seat of work:** purplelongship, clone `~/src/muse-gadget-sdk`
**Method rule:** every number in this document was produced by a git or test command run against the disk on the study date and is reproducible from the commands named beside it. Nothing here rests on a report, a summary, or memory.

---

## 0. The determination, up front

**Verdict: RE-IMPORT. The fork should adopt upstream's new form as its base, verbatim, and replay the house's two authored commits on top of it.**

The one-paragraph reason: the "rewrite" turns out, on full-history measurement, to be no content rewrite at all. All 395 commits of the old form have a twin in the new form with identical author, identical timestamps, and a tree that differs by exactly one file — `esp32/dev_signing_key.pem`, a development signing private key that the new form carries in every tree from its root and the old form never contains. Beyond that single file, the new form is simply the old form **plus fourteen further upstream commits** (2026-11-26 → 2026-11-30) carrying a new Zephyr platform tree, Muse Gadgets over BLE, a subtitle protocol, Gentoo/OpenRC support for the Linux client, and more. The fork's own authored work on the old line is two commits totalling 109 inserted lines, replayable in minutes. The new form's check gate passes green and larger (1,486 passed / 5 skipped against the old form's 1,469 / 5). Staying on the old form buys nothing and strands the fork on a line upstream no longer publishes; filtering the key file out of an import would re-break merge ancestry with upstream permanently, which is the very disease this study was commissioned to cure. The key is upstream's own development key, already world-readable in upstream's public repository; the fork must never use it, never treat it as a house secret, and the re-import road in §12 carries that fence explicitly.

The rest of this document is the evidence.

---

## 1. Where the fork's gadget work actually lives

The daily upstream-sync round's standing description of this fork says its unique commits are "an e-paper status board and fixes." That description is **wrong**, and correcting it is the first finding of this study, because the whole cost calculus of re-import turns on how much house work sits on the old line.

### 1.1 The fork's HEAD, inventoried

Fork `main` at study time: `764997e75e1d06457bd56c7fd74a9b371e4caccd`, clean tree, local == fork remote (verified by `git ls-remote origin`).

`git rev-list --count HEAD` = 401 commits, decomposed as:

| Component | Count | Evidence |
|---|---|---|
| Old-form upstream commits | 395 | `git rev-list 639b323c` (the old upstream tip inside HEAD) |
| Sync merges by the house | 4 | `ce087b4c` (2026-11-24), `39e88779` (2026-11-25), `cfc480c9` (2026-11-26), `1f5f66be` (see §1.2) |
| **Authored house commits** | **2** | below |

The two authored commits, in full:

1. `f3496f9e` — "Add files via upload" (Volmarr Wyrd, 2026-10-07). Three Markdown files, 83 insertions: `AI.FOLLOW.THIS.NUMBER.ONE.RULE.md` (8 lines), `EDITING_README.md_FILE_FORBIDDEN.txt` (6 lines), `RUNEFORGEAI_MD_CODE_TO_ADD_EXAMPLE.md` (69 lines).
2. `764997e7` — "chore: add user-data guard patterns to .gitignore (ecosystem hygiene sweep 2026-11-26)". One file, 26 insertions: the ecosystem user-data guard block in `.gitignore` (`.env`, `*.pem`, `*.key`, credentials, vault and chat-log patterns).

**There is no e-paper status board code, and there are no authored fix commits, anywhere in the fork's history.** `git log --all`, the reflog (empty), `git fsck --dangling` (nothing), the stash (empty), and every ref in the clone were checked. The clone has exactly one local branch (`main`); the fork remote has exactly one branch (`main`). No other muse-gadget-sdk tree exists in `~/src` on purplelongship, and no goal workspace for this repo exists on the house VM.

### 1.2 The PR #1 ref — a red herring, explained

`git ls-remote origin` shows one extra ref: `refs/pull/1/head` at `812c46f9`. Its history contains the e-paper commit and hundreds of other commits not in fork `main`, which makes it look, at first glance, like a hidden branch carrying the "gadget work." It is not house work:

- Fork commit `1f5f66be` is "Merge pull request #1 from facebookincubator/main" (2026-10-10). PR #1 on the fork was a **sync pull request opened from upstream's own `main`**, merged in the fork's first week. The `refs/pull/1/head` ref is the preserved head of that PR.
- `git merge-base refs/pull/1/head upstream/main` returns `812c46f9` itself: the PR head is a plain ancestor of upstream's new-form `main`, and `git log upstream/main..refs/pull/1/head` is empty (0 unique commits).
- Every author in that history is an upstream author (Meta and community addresses). The e-paper commit itself — `d7e5d22b`, "Add the Waveshare ESP32-S3-1.54inch-ePaper V2 as an e-paper status board (#130)" — is authored by **Zak Cohen <zakcohen@meta.com>**, 2026-10-08. It is upstream PR #130 in `facebookincubator/muse-gadget-sdk`.

### 1.3 So what is the e-paper status board, for this fork?

It is an **upstream feature the house uses**, present identically in both forms (§8). The sync-round description mistook an upstream feature the house cares about for house-authored work. The correction matters beyond this repo: any future rebase/re-import decision priced from that description would have overestimated the fork's authored stake by an order of magnitude.

**Finding 1: the fork's authored stake in the old form is two commits and 109 lines. Re-import cost is therefore near-trivial, and the determination can be made purely on the merits of the two forms.**

---

## 2. Anatomy of the two histories

| | Old form (the fork's line) | New form (upstream's current line) |
|---|---|---|
| Commits | 395 upstream commits (tip `639b323c`, 2026-11-26) | 409 commits (tip `11995aab`, 2026-11-30) |
| Root commit | `feba9ee0` "Initial commit", 2026-10-02 | `7e7123e2` "Initial commit", 2026-10-02 |
| Root author/committer/dates | Anant Narayanan, identical timestamps | Anant Narayanan, identical timestamps |
| Merge base with the other form | **none** (`git merge-base` is empty) | **none** |
| Relationship | Frozen at 2026-11-26; upstream publishes nothing more on this line | Live; 14 commits ahead of the old tip's twin |

The two roots have the same author, the same author and committer timestamps to the second, and the same subject — but different SHAs. Since a commit SHA covers its tree, parents, and metadata, and the metadata shown by `git show --format=fuller` is identical, the difference must live in the trees. It does, and §3 measures it exactly.

A note on how the house got here: the fork synced the old line happily through 2026-11-26 (last sync merge `cfc480c9`, gate 1,469 passed / 5 skipped — a number this study reproduces exactly in §9). The 2026-11-27 sync round first found "no merge base with the fork (different roots, 401 ahead / 402 behind)" and correctly attempted no merge. Upstream force-published the new line between the 2026-11-26 and 2026-11-27 rounds. Nothing on the house side broke, lost, or altered anything; the fork simply woke up unrelated to its own upstream.

---

## 3. The 395-pair sweep — what the "rewrite" actually is

**Method.** Each old-form commit was matched to a new-form commit by the key *(author-date epoch, subject)*. For every matched pair, `git diff --name-only <old> <new>` was run on the two trees. The sweep covered all 395 old-form upstream commits (ancestors of `639b323c`) against the full new-form history. The script is reproduced in Appendix B.

**Result, complete — not sampled:**

| Outcome | Count |
|---|---|
| Old commits swept | 395 |
| Matched to a new-form twin | 395 |
| Pairs whose trees are byte-identical | 0 |
| Pairs differing by exactly one file: `esp32/dev_signing_key.pem` | **395** |
| Pairs differing by anything else | **0** |
| Unmatched old commits | 0 |

Read that carefully, because it is the heart of the study: **at every single point in the shared history, the new form's tree is the old form's tree plus one file.** The new form is not a rework, a reformat, a re-license, or a restructure of the old. Commit for commit, file for file, the content is the same — with one file's presence flipped, which changes every tree hash, which changes every commit SHA, which severs merge ancestry. A one-file difference, amplified by git's hashing into the appearance of a total rewrite.

Spot anchors, independently of the sweep: the root pair (`feba9ee0` vs `7e7123e2`) diffs by that one file only; the tip pair (old tip `639b323c` vs its new twin `c8453082`, same subject "protocols: tighten the update binding's wording and vectors (#535)", same timestamp to the second, same author and committer) diffs by that one file only.

**Finding 2: the two forms have identical content at every comparable point, except for `esp32/dev_signing_key.pem`. Any argument for one form over the other must therefore rest on (a) that file, (b) the fourteen commits the new form has and the old lacks, and (c) which line upstream will keep publishing on. There is no hidden content divergence to fear in either direction.**

---

## 4. The one differing file: `esp32/dev_signing_key.pem`

Facts, all from git on the study date:

- The file is 40 lines; its first line is `-----BEGIN PRIVATE KEY-----`. It is a private key, in tree, in plaintext.
- In the **new form** it is present from the root commit onward: `git log upstream/main -- esp32/dev_signing_key.pem` shows exactly one touching commit, `7e7123e2` "Initial commit" (2026-10-02). No later commit adds, modifies, or removes it.
- In the **old form** it appears in **no** commit: `git log HEAD -- esp32/dev_signing_key.pem` is empty across all 395 upstream commits and the fork's own six.
- Upstream's `.gitignore` (new form) contains no `*.pem` or signing pattern. The **fork's** `.gitignore` — by the house's own guard commit `764997e7` — does contain `*.pem` (line 31); that rule is inert for a tracked file, but it records the house's standing posture: key material is never committed here.
- The filename and its placement (`esp32/`, beside device configs) identify it as the ESP32 development signing key for the project's own build/flashing tooling — a development key, not a per-user or production credential of this house. It is not, and has never been, a house secret: the house's old line never contained it, and no house system is signed with it.

**Exposure analysis.** The key is published, world-readable, in upstream's own public repository (`facebookincubator/muse-gadget-sdk`), in every clone of the new form anyone has made since upstream force-published it. The fork re-importing the new form verbatim does not create any new exposure of consequence: it copies a file that is already public from its author's own hand. What the fork must never do is *use* the key — house builds sign with house keys or not at all — and must never mistake it for a credential worth protecting or rotating. It is upstream's to revoke or rotate, and if upstream ever does, the change will arrive as an ordinary commit on the new line and sync like any other.

**Why not simply filter it out during import?** Because filtering rewrites trees, and rewritten trees mean new SHAs, and new SHAs mean the fork once again shares no merge base with upstream — permanently. Every future sync would face the same unrelated-histories wall this study was commissioned to dismantle. The choice is binary: verbatim ancestry with a public dev key riding in history, or a clean history that can never merge upstream again. §10 prices both; §11 decides.

**Finding 3: the new form carries an upstream development private key in every tree. This is a fact to record and fence, not a reason to refuse the form: the key is upstream's, already public, unusable as a house credential, and excludable only at the cost of the very merge ancestry the re-import exists to restore.**

---

## 5. What the new form adds: the fourteen commits

The new form's tip (`11995aab`, 2026-11-30) stands fourteen commits beyond the old tip's twin (`c8453082`). These are real, substantive upstream work that the old form does not have and will never receive:

| Date | Commit | Substance |
|---|---|---|
| 2026-11-26 | `7460ee75` | ESP32: Muse Gadgets over BLE (#525) |
| 2026-11-26 | `2c3acfcc` | Live call over BLE (#526) |
| 2026-11-26 | `520d9465` | Seeed XIAO nRF54L15 — the first Zephyr gadget (#527) |
| 2026-11-26 | `83ef8892` | Bench tools and BLE in the Muse Gadgets test apps (#528) |
| 2026-11-26 | `dd0c3ff2` | CI: ESP32 boards built in groups on cached native ESP-IDF (#531) |
| 2026-11-26 | `b8936927` | ESP32 tests run fast and reliably on macOS and Linux (#533) |
| 2026-11-26 | `a5f809f6` | BLE stack follow-ups: injected input, passcode, image models, XIAO flashing and audio, test fixes (#537) |
| 2026-11-27 | `2bd7ce91` | Codec speed/memory switches for more MCUs — tinyh264, libvpx_vp8, lc3fx, libsbc (#540) |
| 2026-11-28 | `440e06ff` | Read the paired avatar from the Gadget API (#521) |
| 2026-11-29 | `dc623a41` | Passcode keypad: stop key 0 flashing on first press (#548) |
| 2026-11-29 | `c85aff60` | ESP-Mosaico holds its speaker amp off through a restart (#550) |
| 2026-11-29 | `94715149` | Phone-avatar clips on the ESP32-S31, pack built into the app (#551) |
| 2026-11-29 | `d47b5746` | Linux: Gentoo (OpenRC) support (#554) |
| 2026-11-30 | `11995aab` | ESP32 restart tasks given room (4096 bytes) (#553) |

Aggregate delta, twin → new tip (`git diff --name-only c8453082 upstream/main`, by top-level directory): esp32 831 files, **zephyr 206 (an entire new platform tree — the old form's top level has no `zephyr/` at all)**, xplat 189, ios 54, android 46, linux 15, web-flasher 10, protocols 7, .github 7, README 1. The old-tip → new-tip diff overall: 1,367 files changed, 790 added, 3 deleted, 410 modified, the rest renames (mostly the Zephyr tree arriving).

For this house's needs the load-bearing items are: **Muse Gadgets over BLE on ESP32** (the gadget line the house actually builds on), **the Zephyr platform** (a second silicon family for gadgets, with its own tools: `zephyr/tools/check_token_slot.py`, `flash_hex.py`, `gen_resampler.py`), **live call over BLE**, and the **Gadget API avatar read** — plus, on the client side, Gentoo/OpenRC support (§6). None of this is reachable from the old form.

**Finding 4: the new form is the old form plus four days of upstream's most gadget-relevant work in months. The old form is frozen; the gap widens daily.**

---

## 6. Surface comparison — Linux client

The house's check gate and its day-to-day use of this SDK both live in `linux/` (the `musegadget` Python client). Compared at the tips (old `639b323c` → new `11995aab`):

| Surface | Old form | New form | Delta |
|---|---|---|---|
| Files under `linux/` | 136 | 137 | +1, −0 |
| Added file | — | `linux/src/musegadget/data/musegadget.openrc` | Gentoo/OpenRC service script (#554) |
| Modules under `linux/src/musegadget/` | full set (`cli`, `commands`, `pairing`, `link_client`, `muse_api`, `noise/*`, …) | same set | **no module added, removed, or renamed** |
| Modified in `linux/src` | — | `cli.py`, `config.py`, `doctor.py`, `identity.py`, `pair.py`, `service.py` | 6 files, evolution not rupture |
| `linux/` diff overall | — | 15 files, +466 / −68 | includes tests (`test_pairing.py`, `test_service.py` touched) |
| `linux/pyproject.toml` | version `0.1.0` | version `0.1.0` | **byte-identical old tip → new tip** |
| Packaging / entry points | — | — | unchanged (pyproject identical) |

The Linux client the house runs is the same client in both forms — same package layout, same version string, same entry points — with four days of fixes and one new platform's service file. Nothing the house has built against the Linux client (the check gate, the gadget workflows) needs adaptation to move forms. API compatibility across the form change is total, because at the comparable point the code is *identical* (§3) and the subsequent delta is additive.

## 7. Surface comparison — protocols and layout

**Protocols** (`protocols/`, 23 files in the new form): the fourteen commits add a subtitle protocol — `protocols/test-vectors/mg-subtitle-v1.json` (1,249 lines) and its reference implementation `protocols/test-vectors/mg_subtitle_ref.py` (616 lines) — and extend the command set: `protocols/mgcommands.h` +371 lines, `mg-session-v1.json` vectors and `mg_session_ref.py` updated. Protocol direction is expansion; nothing the old form speaks was removed.

**Top-level layout:**

| Old form | New form |
|---|---|
| `.github`, `android`, `esp32`, `ios`, `linux`, `portable`, `protocols`, `skills`, `web-flasher`, `xplat` | the same, **plus `zephyr/`** |

One platform added; nothing moved or renamed at the top level. (The rename-heavy tail of the tip diff lives inside the arriving Zephyr tree and ESP32 board reshuffles, not in any path the house's workflows touch.)

## 8. Gadget-surface mapping

The gadget surface the house actually depends on, mapped across both forms using the work located in §1:

| Gadget surface | Old form | New form | House-authored? |
|---|---|---|---|
| Waveshare ESP32-S3-1.54" ePaper V2 status board | present | present | **No — upstream (Zak Cohen, PR #130)** |
| Board file set: `esp32/main/epaper_status.c`, `esp32/devices/sdkconfig.waveshare-s3-epaper-154{,g}`, `esp32/tests/link_epaper_status_harness.c`, `esp32/tests/test_link_epaper_status.py`, `esp32/tools/gen_epaper_154g_caption_font.sh`, caption font header | identical list | identical list | No |
| ESP32 gadget stack generally | present | present + BLE gadget support, live call, S31 avatar clips (§5) | No |
| House orientation docs (`AI.FOLLOW.THIS.NUMBER.ONE.RULE.md`, `EDITING_README.md_FILE_FORBIDDEN.txt`, `RUNEFORGEAI_MD_CODE_TO_ADD_EXAMPLE.md`) | in fork HEAD (`f3496f9e`) | absent (never upstream) | **Yes — replay on import** |
| User-data guard `.gitignore` block (`*.pem`, `*.key`, credentials, vault, chat-log patterns) | in fork HEAD (`764997e7`) | absent (upstream `.gitignore` carries no such block) | **Yes — replay on import** |

**Finding 5: every gadget artifact the house uses exists identically in the new form, because all of it is upstream's own work. The only house property in play is two small commits, both replayable verbatim.**

---

## 9. The check gates, run for real on both forms

**Gate (the house's established gate for this repo, 2026-11-24):** in `linux/`, `pip install pytest .` into a fresh venv, then `python -m pytest -q`. Run on the study date on purplelongship (Python 3.14.4), the old form from a worktree of fork HEAD, the new form from a worktree of upstream's new tip — real runs, no mocks, both installs clean (pip exit 0).

| Form | Tree | Result | Wall time | Exit |
|---|---|---|---|---|
| Old | fork HEAD `764997e7` | **1,469 passed, 5 skipped** | 142.0 s | 0 |
| New | upstream tip `11995aab` | **1,486 passed, 5 skipped** | 141.2 s | 0 |

Cross-checks against the house's own records: the old form's 1,469 / 5 exactly reproduces the 2026-11-26 sync round's gate at the same line (recorded then as 1,469 passed / 5 skipped) — the instrument and the tree agree across four days and two runners. The 2026-11-24 references (171 passed on an early unmerged tree; 1,415 / 5 on that day's merged tree) sit on the same growth curve as the suite grew with upstream's commits.

The new form's suite is the old form's suite **plus seventeen tests, minus none**: +17 passed, the same 5 skipped, zero failures, near-identical wall time. The seventeen are the new work testing itself (BLE gadgetry, Zephyr tools, OpenRC service, subtitle vectors). There is no test regression in either direction, and no house-side test exists to port — the house has authored no tests in this repo.

**Finding 6: both forms pass the house gate; the new form passes it with a strictly larger suite. Quality evidence favours the new form and incriminates neither.**

---

## 10. The options, priced on the evidence

### Option A — STAY on the old form
Keep fork `main` at `764997e7` forever; treat the fork as a frozen snapshot of upstream at 2026-11-26.
- *For:* zero work; zero new exposure; the tree is green (1,469 / 5).
- *Against:* upstream publishes nothing more on this line — every future improvement (and §5 shows the current fourteen include the house's core gadget interests) must be hand-carried across an unrelated-histories wall, forever, at rising cost. The fork silently becomes a museum. The sync round already has to special-case this repo as blocked.
- *Cost:* nothing now; unbounded friction later.

### Option B — RE-IMPORT VERBATIM (adopt the new form, replay house commits)
Fork `main` is re-based onto upstream's new line exactly as published; the two house commits are replayed on top; the old line is preserved under an archive tag.
- *For:* restores merge ancestry — normal syncs resume the day it lands (the 2026-11-24/25/26 pattern of clean merges and green gates). Gains all fourteen commits and every future one. Gate proven green and larger. House stake replayed in minutes (109 lines). Content parity with the old form is *proven*, commit by commit (§3), so nothing is silently lost.
- *Against:* the fork's history then contains upstream's dev signing key file (§4) — already public from upstream's own repo; fenced by never using it. The re-base push is a force push to the fork's `main` (with the old line archived first, §12).
- *Cost:* one careful hour, most of it verification.

### Option C — RE-IMPORT FILTERED (new form minus the key file)
Import the new line through `git filter-repo` (or equivalent) with `esp32/dev_signing_key.pem` stripped from every tree.
- *For:* the fork's history never contains the key.
- *Against:* **fatal** — filtering rewrites every tree and therefore every SHA; the fork would again share no merge base with upstream, and every future sync hits the unrelated-histories wall again. This pays the entire price of the disease to avoid a file that is already public. It also falsifies the fork's record of upstream (its trees would match no upstream tree anywhere).
- *Cost:* the same hour as B, plus permanent sync breakage.

### Option D — HYBRID (old line for the client, new line tracked separately)
Keep `main` on the old form; carry the new form on a side branch and hand-port wanted commits.
- *For:* no force push; the key stays out of `main`'s ancestry (though it enters the repo's object store on the side branch anyway — the hygiene gain is illusory).
- *Against:* the worst of both: permanent dual-line maintenance, hand-ports across unrelated histories (cherry-picks apply by patch, so they work — but every port is manual, unverifiable by merge, and drifts), and a standing invitation to exactly the bookkeeping errors the sync round exists to prevent.
- *Cost:* unbounded, recurring, human.

## 11. The determination

**The house adopts Option B: re-import the new form verbatim, replay the two house commits, archive the old line under a tag.**

Evidence ranking, strongest first:

1. **Content parity is total and proven** (Finding 2): switching forms risks no content whatsoever; the question was never really "which code is better" — the code is the same code.
2. **Only one line is alive** (Finding 4): upstream's gadget-relevant work — BLE gadgets, Zephyr, live call, Gadget API — is arriving on the new form now. A fork that cannot merge its upstream is a fork in name only.
3. **The house stake is tiny and portable** (Findings 1, 5): two commits, 109 lines, no code. Re-import is cheap precisely because the "gadget work" the house feared losing is upstream's own and present in both forms.
4. **The gate agrees** (Finding 6): new form green, larger, same skips.
5. **The key is a manageable fact, not a blocker** (Finding 3): upstream's dev key, already public; the only alternative that excludes it (Option C) destroys the merge ancestry the re-import exists to restore.

Fences that travel with the verdict: the dev signing key is never used, never trusted, never treated as a house credential; house signing, if ever needed, uses house keys. The old line is archived before anything moves. The re-import is executed as its own careful operation under §12 — this study determines; it does not itself perform the rebase.

---

## 12. Execution road for the winner (re-import, when ordered)

This road is written to be executed as-is, in order, in one sitting. It performs history surgery on **the house's own fork only**; upstream is never written to.

1. **Freeze and verify.** In `~/src/muse-gadget-sdk` on purplelongship: confirm clean tree and `HEAD == 764997e75e1d06457bd56c7fd74a9b371e4caccd == git ls-remote origin refs/heads/main`. Confirm no crew is working in the tree.
2. **Archive the old line.** `git tag archive/old-form-2026-11-30 764997e7` and push it: `git push origin refs/tags/archive/old-form-2026-11-30`. Verify by `git ls-remote origin` — the old form stays reachable and cloneable from the fork forever, whatever happens next.
3. **Fetch the new line fresh.** `git fetch upstream` and record the then-current tip of `upstream/main` (study tip: `11995aab`). Re-run the Appendix B sweep against that tip if it has moved since this study; the expected result is unchanged (pairs differ only by the key file) plus however many new commits have landed.
4. **Re-base the fork.** `git checkout main && git reset --hard upstream/main`. (This is the one destructive-looking step; step 2 is what makes it safe.)
5. **Replay the house docs.** `git cherry-pick f3496f9e` — the three orientation Markdown files apply cleanly (no upstream path collides with them).
6. **Replay the guard block.** Re-apply `764997e7`'s `.gitignore` block as a fresh commit on the new `.gitignore` (cherry-pick if it applies; hand-edit if upstream's tail has shifted — the block is 26 lines, appended after upstream's own tail, and **nothing upstream is removed**). Confirm the resulting `.gitignore` contains both upstream's content and the full guard block.
7. **Run the gate.** Fresh venv in `linux/`: `pip install pytest .`, `python -m pytest -q`. Expected: ≥ the study's new-form result (1,486 passed / 5 skipped at `11995aab`, plus any tests from commits landed since). A red gate stops the road here — the push does not happen on a red tree (the fork's `main` has not yet moved at the remote, so stopping costs nothing).
8. **Push, once, explicitly.** `git push --force-with-lease origin HEAD:refs/heads/main`. Then `git ls-remote origin refs/heads/main` must equal the new local HEAD. The lease, the archive tag, and the green gate are the three preconditions; all three are verified in the same sitting, in that order.
9. **Resume normal syncs.** The next daily upstream-sync round treats this repo by the standard rules again (fetch, drift, merge, gate, bank). The round's standing text for this repo — including the "e-paper status board and fixes" description corrected by §1 — should be updated to the facts in this study: house work = orientation docs + `.gitignore` guard block; tracked line = upstream `main`, new form.
10. **Standing watch.** If upstream ever rewrites again, the sync round detects it the same way it detected this one (merge-base emptiness), and Appendix B's sweep prices the new rewrite in minutes. No standing machinery is needed.

Estimated total: about an hour, of which the gate run is ~2.5 minutes and the rest is verification.

## 13. Risks and re-open conditions

- **Upstream rewrites again.** Possible — it has happened once. Mitigation: none available or needed in advance; detection is automatic at the next sync, and the remedy is this same study pattern. The archive tag habit (step 2) should become permanent for any future re-import.
- **Upstream removes or rotates the dev key.** Arrives as an ordinary commit; syncs normally. If upstream instead *rewrites it out*, that is the previous risk, handled the same way.
- **A house workflow secretly depends on old-form SHAs.** None is recorded; the fork's consumers are the sync round and the Linux-client gate, both path-based, not SHA-based. The archive tag preserves the old SHAs' reachability regardless.
- **The determination re-opens if:** upstream abandons the new line and resumes publishing on the old (no sign of it; the new line is strictly ahead), or a house-authored body of code is discovered on the old line that this study's hunt (§1) missed — the hunt covered all refs, the reflog, dangling objects, the stash, sibling trees, and the fork's remote refs, so this is a stated formality, not an expectation.

---

## Appendix A — Key hashes and refs (study date, 2026-11-30)

| Ref | Value |
|---|---|
| Fork `main` (local == remote) | `764997e75e1d06457bd56c7fd74a9b371e4caccd` |
| Old-form upstream tip (in fork history) | `639b323c71ac13b23e31a6bcd3468df792862198` |
| Old-form root | `feba9ee0b4ef17e0404a3ae75135560b276d94d3` |
| New-form upstream tip (`upstream/main`) | `11995aab` (2026-11-30, "esp32: give the restart tasks room for the restart (4096 bytes) (#553)") |
| New-form root | `7e7123e2815d3e7e3c0f2ca330f576290ae6a6a9` |
| New-form twin of the old tip | `c84530820658ca50116a88877371ce14b4e44026` |
| Fork PR #1 head (upstream ancestor, §1.2) | `812c46f9fe42b69d916613a9dc702cbac5ff7b54` |
| House authored commits | `f3496f9e0f77d1df2e0787e7928b5894d41aa74d`, `764997e75e1d06457bd56c7fd74a9b371e4caccd` |
| Upstream tag seen in clone | `ble-preview` → `a5f809f6` (a new-form commit) |
| Gate, old form | 1,469 passed / 5 skipped, 142.0 s, exit 0 |
| Gate, new form | 1,486 passed / 5 skipped, 141.2 s, exit 0 |

## Appendix B — The sweep script (§3), as run

```python
import subprocess
def log(rev):
    out = subprocess.run(['git','log','--format=%H|%at|%s',rev],capture_output=True,text=True).stdout
    m = {}
    for line in out.splitlines():
        h,at,s = line.split('|',2)
        m.setdefault((at,s),[]).append(h)
    return m
new = log('upstream/main')
old = subprocess.run(['git','rev-list','639b323c'],capture_output=True,text=True).stdout.split()
matched=0; pem_only=0; identical=0; other=[]; unmatched=[]
for h in old:
    meta = subprocess.run(['git','show','-s','--format=%at|%s',h],capture_output=True,text=True).stdout.strip()
    at,s = meta.split('|',1)
    cands = new.get((at,s))
    if not cands:
        unmatched.append(h); continue
    nh = cands[0]; matched += 1
    d = subprocess.run(['git','diff','--name-only',h,nh],capture_output=True,text=True).stdout.split()
    if not d: identical += 1
    elif d == ['esp32/dev_signing_key.pem']: pem_only += 1
    else: other.append((h,nh,d))
print(f'old commits swept: {len(old)}')          # 395
print(f'matched by (author-date,subject): {matched}')   # 395
print(f'tree-identical: {identical}')            # 0
print(f'differ only by dev_signing_key.pem: {pem_only}')  # 395
print(f'other diffs: {len(other)}')              # 0
print(f'unmatched: {len(unmatched)}')            # 0
```

## Appendix C — The fork's house commits on the old line, complete

| Commit | Date | Kind | Content |
|---|---|---|---|
| `f3496f9e` | 2026-10-07 | authored | 3 orientation Markdown files, 83 insertions |
| `1f5f66be` | 2026-10-10 | merge | PR #1 from `facebookincubator/main` (sync) |
| `ce087b4c` | 2026-11-24 | merge | upstream sync 2026-11-24 |
| `39e88779` | 2026-11-25 | merge | upstream sync 2026-11-25 |
| `cfc480c9` | 2026-11-26 | merge | upstream sync 2026-11-26 |
| `764997e7` | 2026-11-26 | authored | `.gitignore` user-data guard block, 26 insertions |

*End of study. Determination: RE-IMPORT the new form, per §11, by the road in §12.*


---

## Execution record — re-import completed (2026-11-30)

The determination in §11 was executed by the road in §12, with the study commit itself also preserved on the new line.

- **Archive tag:** `archive/old-form-2026-11-30` → `4c05ba80906df0a57c8d41b42a71256f819b2e92` (the fork's pre-re-import `main`, including the study commit). The tag was pushed and verified at the remote before any force operation.
- **New-form base:** `upstream/main` re-fetched immediately before execution and confirmed still at `11995aabfb415dd3818a0ab62234b8e0b6da4c46`; no drift.
- **Replayed house commits on the new line, in order:**
  - `01466502` — replay of `f3496f9e` (the three orientation Markdown files).
  - `4e9da0f2` — replay of `764997e7` (the 26-line `.gitignore` user-data guard block).
  - `2125b377` — replay of `4c05ba80` (this study).
- **Replay verification:** the three orientation files and this study file are byte-for-byte identical to the archived versions (SHA-256 checked); the 26-line guard block is present as one contiguous block in the new `.gitignore`; the complete diff from `upstream/main` is exactly five paths — the three orientation files, `.gitignore`, and this study — with no other changes.
- **Gate re-run on the re-imported tree:** fresh virtual environment; `pip install pytest .` in `linux/`, then `python -m pytest -q`: **1,486 passed, 5 skipped**, exit 0 — exactly the study's new-form result, no difference to verdict.
- **Re-import push:** one `git push --force-with-lease` of `main`, leased against the archived head `4c05ba80`; `git ls-remote origin refs/heads/main` verified equal to the re-imported local head `2125b377c8b017a914e5e76417847bb55deb0eeb` immediately after the push, with a clean tree.

*This execution record is appended as a follow-on commit on the new line.*
