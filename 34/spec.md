# Spec — brothertown-language-com#34: Adopt the typeface of record — Charis SIL · Andika · DejaVu Sans Mono

## 1. Intent and Executive Summary

**Problem Statement.** The site carries no font adoption of record: it ships zero webfonts (no `@font-face` rules, no font preload, no font files in `static/`), and every rendered role resolves into the abridge theme's system-font defaults — the whole page through the sans system stack (`--ff`), code/keyboard surfaces through the local mono stack whose `"DejaVu Sans Mono"` entry fires only when the reader's own OS carries the face. The project family's typeface of record (snea-phonetics#274: Roman Charis SIL · Sans Andika · Typewriter DejaVu Sans Mono) is adopted nowhere on the site: the site's typography is unrelated to the family's recorded type system, and transcription-critical glyphs (the IPA Extensions letters the project's data discipline mandates — U+0259, U+025B) render correctly only by client-side coincidence.

**Root Cause / Motivation.** The theme's default font wiring is unwired-on-purpose (system stacks, commented-out font partials), and the site's own override (`sass/abridge.scss`) supplies no font variables, so no face of record loads anywhere. Font adoption was never scoped into an issue. Motivation: the developer directed the adoption on 2026-12-17, naming the family record as the source of the three fonts; the site's planned surfaces (dictionary, lessons) carry transcription-bearing text generated from the research repositories' validated data, whose codepoint discipline the family record names, and the faces of record are what make canonical codepoints render (file-level coverage of the IPA block verified 2026-12-17 for all recorded face sets).

**Approach Chosen.** Vendor the three families' variant sets of record as byte-exact copies from the recorded filesystem/apt package state (developer directive: "copy from the filesystem or from apt packages and integrate the font face with repo hosted and deployed font files"), serve them as site-deployed static assets under `static/fonts/`, register the faces through the theme's sanctioned seam (site-level `@font-face` partials, `font-display: swap`, preload array for the woff2 body faces), assign the recorded roles (Roman body, Sans chrome, Typewriter mono), and update the repo's records of record (`docs/sop-site-setup.md`).

**Alternatives Considered & Why Discarded.**
- *Upstream download pinning* (SIL `Charis-7.000.zip` / `Andika-7.000.zip`, verified live 2026-12-17): discarded — the developer's sourcing directive names the filesystem/apt state, which matches the family record's pinned baseline (6.200) exactly; 7.000 is additionally a family rename (Charis SIL→Charis) with an expanded 8-face set, superseding the recorded 6.x identity the record carries.
- *Converting TTF→woff2 for DejaVu Sans Mono*: discarded — no woff2 exists (upstream 2.37 packages verified TTF-only live 2026-12-17); a transform adds tooling the record never carried, and TTF is a valid `@font-face` src.
- *Remote font CDN* (Google Fonts or SIL-hosted preload): discarded — the repo's asset pattern is vendored/self-hosted, and the directive says "repo hosted and deployed font files".
- *Editing the vendored theme files in place*: discarded — `themes/abridge` is vendored plain-tracked with a recorded re-vendor procedure (`docs/sop-site-setup.md`), and the theme's own documented adoption path is the root `sass/abridge.scss` override plus `config.extra.fonts`.

**Key Design Decisions.**
- *Variant set of record = the four recorded faces per family* — Charis SIL Regular/Italic/Bold/BoldItalic; Andika Regular/Italic/Bold/BoldItalic; DejaVu Sans Mono Regular(Book)/Oblique/Bold/BoldOblique. Tradeoff: upstream 7.x's new Medium/SemiBold faces stay unadopted; the family record's baseline is the 6.200 state and the machine's package state carries exactly this four-face shape (verified 2026-12-17). Recorded as the future upgrade note (R-8), never as this change's scope.
- *Served formats: woff2 for both SIL families, TTF for DejaVu Sans Mono.* The Debian packages ship the SIL webfont payload (`/usr/share/fonts-sil-{charis,andika}/woff2/`, ~275–322 KB per file); DejaVu ships TTF only. Tradeoff: the theme's preload contract hard-codes `type="font/woff2"`, so the mono faces register through `@font-face` without preload entries (code surfaces are below-the-fold readers' content, not LCP-critical).
- *Andika's rendered role = headings (h1–h6) and the site navigation menu.* The sans face of the record maps to the structural chrome; body prose stays Roman (Charis SIL). Tradeoff: a fully-serif alternative exists, but then the record's sans face would carry no rendered role at all, and abridge's single-stack design currently puts chrome and prose in the same family — the mapping gives each of the three recorded faces a defined role without extending the theme's engine.
- *Preload set = CharisSIL-Regular.woff2 + Andika-Regular.woff2* — the two faces that lead above-the-fold text under the body-chrome mapping; every-face preloading would waste bytes, and the mono faces are covered by the TTF/woff2 decision above.

**User Intent / Original Prompt.**
- 2026-12-17: "we need to adopt these 3 fonts and their variants for this site. https://github.com/Brothertown-Language/snea-phonetics/issues/274" — "file a spec".
- 2026-12-17: "you can copy from the filesystem or from apt packages and integrate the font face with repo hosted and deployed font files."
- Referenced record (snea-phonetics#274 R-1), the source this adoption implements on the site: "the font set of record … Roman: Charis SIL (the vendored 6.200-1 baseline, loaded by file …); Sans Serif: Andika …; Typewriter: DejaVu Sans Mono"; its charset note: "Charis SIL 6.200-1 deliberately omits the Greek-epsilon codepoint … while the IPA open-e U+025B is the linguistics letter the print's ink actually shows".

## 2. Not Included

- **The upstream 7.000 upgrade** (family rename, 8-face sets, new Medium/SemiBold weights) — the family record's baseline and this repo's recorded machine state are the 6.200/2.37 shape; the upgrade rides a future issue (recorded as R-8's upgrade note).
- **The content sections** (dictionary, lessons, apps, methodology) — they land under their own issues per the no-stub rule; this spec adopts fonts, not content.
- **Removing the theme's KaTeX payload or demo Roboto woff2 from `themes/abridge`** — theme files stay byte-unchanged (R-3).
- **Data-side codepoint corrections** (the wrong-script stand-in class, e.g. U+03B5 for U+025B) — those are the data repositories' concern; this change makes the canonical codepoints renderable by serving faces that cover them.
- **Page-performance tuning beyond R-4's preload set** (subsetting, font-variation tuning, additional preloads).

## 3. Requirements

- **R-1 — Typeface of record adopted.** The site's font set of record SHALL be Roman/reading face Charis SIL, Sans face Andika, Typewriter/mono face DejaVu Sans Mono, per the family record (snea-phonetics#274 R-1). The compiled site's role mapping SHALL be: body prose and general text resolve to Charis SIL first; the theme's existing mono selector set (`pre, code, kbd, samp, tt, var`) resolves to DejaVu Sans Mono first; headings (h1–h6) and the site navigation menu resolve to Andika first.
- **R-2 — Vendored set of record.** The repository SHALL carry, as tracked files, the byte-exact font set of record — Charis SIL {Regular, Bold, Italic, BoldItalic} as woff2, Andika {Regular, Bold, Italic, BoldItalic} as woff2, DejaVu Sans Mono {Regular, Bold, Oblique, BoldOblique} as ttf — copied from the recorded filesystem/apt state of 2026-12-17 (the exact source–target inventory is the one carried in SC-1's instrument), each family directory also carrying its license record of record (a byte-exact copy of the package's `copyright` file, which embeds the full license texts: OFL-1.1-RFN for the SIL faces, Bitstream Vera + public domain for DejaVu).
- **R-3 — Sanctioned-seam registration.** The faces SHALL register through the site's own override surfaces only: one `@font-face` rule per served face with `font-display: swap`, in the site sass (following the theme's `sass/fonts/_<Face>.scss` partial pattern), family stacks through the site override variables, the Andika role through site-level rules; no file under `themes/abridge` SHALL change.
- **R-4 — Preload wiring of record.** The site config's font preload array (`config.extra.fonts`) SHALL carry exactly the two woff2 regular faces of record — CharisSIL-Regular.woff2 and Andika-Regular.woff2 — as local URLs resolving to the vendored files; the ttf mono faces SHALL NOT enter the array (the theme's preload contract hard-codes `type="font/woff2"`; a ttf entry would be a dead preload).
- **R-5 — Repo-hosted deployment.** The built site SHALL serve the faces of record from its own origin: every face file the served pages request SHALL return HTTP 200 from the deployed `public/fonts/` paths, and no font SHALL load from any remote origin (no remote font URL in the site config, sass, templates, or compiled CSS — the "repo hosted and deployed" directive).
- **R-6 — Coverage of record.** Every vendored face file SHALL cover the full IPA Extensions block U+0250–U+02AF, including the transcription characters of record U+0259 (schwa) and U+025B (open-e) — the file-level property verified in the recorded machine state 2026-12-17 and claimed by the upstream charset records.
- **R-7 — Preserved behaviors.** The change SHALL NOT alter the quill-ornament rule (issue 23 SC-11's font-independent SVG mask), the palette/mode `@use` parameters of `sass/abridge.scss`, the theme's inert KaTeX font payload behavior, or the site build's health: `./build.sh` SHALL complete green and `./zola check` SHALL produce no new ERROR lines beyond the recorded warning baseline.
- **R-8 — Records of record updated.** `docs/sop-site-setup.md` SHALL record the adoption in its repository-artifacts/vendored-provenance area: (a) the font set of record with its role mapping; (b) the vendored inventory (12 face files + 3 license records, served formats, byte-exact sourcing provenance: package names and versions — fonts-sil-charis 6.200-1, fonts-sil-andika 6.200-1, fonts-dejavu-mono 2.37-8build1 — plus copy paths); (c) the licenses of record (SIL OFL 1.1 with Reserved Font Names for Charis/Andika — the family names of record are used as-is, which the RFN terms permit; Bitstream Vera for DejaVu) with the copyright copies named as the vendored license records; (d) the upgrade note (upstream 7.000 exists: family rename + expanded face set — a future issue); (e) the font-asset surface named in the verification-gate area (the emitted `public/fonts/` files present in the built-output check); (f) the artifacts-of-record table row for `sass/abridge.scss` extended from its palette/mode-only description to cover the font variables it now carries.

Behavior-space negation enumeration: R-5 carries the must-not (no remote-origin font loading); R-3 carries the must-not (no vendored-theme file changes); R-7 carries the preservation set (ornament, palette/mode, KaTeX behavior, build health); R-4 carries the must-not (no ttf preload entries). The data-side wrong-script rule is out of scope per §2 — its rendering-side prerequisite is carried by R-6.

## 4. Success criteria

| ID | Criterion | Class | Instrument |
|----|-----------|-------|------------|
| SC-1 | The vendored set of record exists as tracked files — `static/fonts/charis/CharisSIL-{Regular,Bold,Italic,BoldItalic}.woff2`, `static/fonts/andika/Andika-{Regular,Bold,Italic,BoldItalic}.woff2`, `static/fonts/dejavu-mono/DejaVuSansMono{,-Bold,-Oblique,-BoldOblique}.ttf` — each byte-identical to its recorded source path, with each family directory carrying its `copyright` license record (byte-exact copy of the package file). | structural | git-tracked file assertion + `cmp` per file against the recorded source paths (the copy-source inventory of record, 2026-12-17: `/usr/share/fonts-sil-{charis,andika}/woff2/`, `/usr/share/fonts/truetype/dejavu/`, `/usr/share/doc/fonts-{sil-charis,sil-andika,dejavu-mono}/copyright`) |
| SC-2 | The site override sass carries one `@font-face` rule per served face (12: Charis ×4, Andika ×4, DejaVu Sans Mono ×4) with `font-display: swap`, and this change touches no file under `themes/abridge`. | structural | grep the site sass per face (`font-family: "Charis SIL"`/"Andika"/"DejaVu Sans Mono" + `font-display: swap`); `git diff --stat themes/abridge` empty on the work branch |
| SC-3 | The role stacks of record hold in the compiled stylesheet: `--ff` leads with `Charis SIL`; `--fm` leads with `DejaVu Sans Mono` over the pre/code/kbd/samp/tt/var rule; the heading + nav rule set resolves Andika first. | structural | grep the built `public/abridge.css` for the three role assignments and the mono selector rule |
| SC-4 | On a served build, the rendered roles resolve to the faces of record: body prose computed `font-family` leads `Charis SIL`; each present heading level (h1–h6) and the site-nav elements lead `Andika`. (The mono role's computed check activates with the first mono-rendering surface — §9.) | behavioral | Playwright against `./zola serve`: `getComputedStyle` assertions over enumerated elements (body paragraph, each present heading level, nav links) |
| SC-5 | The built pages' heads emit preload links for exactly the two woff2 regular faces of record — `<link rel="preload" as="font" type="font/woff2" href="…CharisSIL-Regular.woff2">` and `…Andika-Regular.woff2` — each URL resolving to a tracked vendored file, and no ttf preload entry exists. | structural | grep the built HTML head; resolve each href to `static/fonts/…`; assert the preload array contains exactly the two woff2 entries |
| SC-6 | The served pages load faces from the site's own origin only: every font request the page makes resolves 200 from `public/fonts/…`, and no cross-origin font request or remote font URL exists in the config, sass, templates, or compiled CSS. | behavioral | Playwright network capture of font requests (origin + 200 assertion) + grep over `zola.toml`, `sass/`, `templates/`, built `abridge.css` for remote font URLs (zero) |
| SC-7 | Every vendored face file covers the IPA Extensions block: cmap presence of U+0250–U+02AF, incl. U+0259 and U+025B, in each of the 12 files. | structural | fontTools 4.66.1 cmap assertion per file (cross-checked once per family against the file-level fc-list `:family=…:charset=…` matching used for the recorded evidence) |
| SC-8 | Preserved behaviors hold: the quill-ornament rule and palette/mode `@use` parameters of `sass/abridge.scss` are intact; `./build.sh` completes green; `./zola check` shows no new ERROR lines beyond the recorded warning baseline. | structural | the recorded composite grep for the preserved rules + `./build.sh` + `./zola check` output compared against `docs/sop-site-setup.md`'s baseline record |
| SC-9 | `docs/sop-site-setup.md` records the adoption: set of record + role mapping, vendored inventory with sourcing provenance (packages, versions, copy paths), licenses of record with the embedded-text copyright records, the 7.000 upgrade note, the font-asset surface in the verification-gate area, and the extended `sass/abridge.scss` artifacts-table row. | structural | read/grep the SOP section, one row per element (a–f of R-8) |

## 5. Dependencies

| Reference | Relationship | Status |
|---|---|---|
| snea-phonetics#274 (remote issue body) | Requirement source — the typeface-of-record clause this spec implements on the site | satisfied — read live via gh, 2026-12-17 |
| Machine package state (dpkg + fc-list, 2026-12-17) | Sourcing source of record for the byte-exact copies (packages + woff2 payload paths) | satisfied — verified on this machine (§7) |
| fontTools 4.66.1 (installed) | SC-7's coverage instrument | satisfied — verified importable 2026-12-17 |
| Playwright tooling | SC-4/SC-6's browser instrument | satisfied — established verification practice in this repo (issue 23 SC-11 ran Playwright element/network checks) |
| `docs/sop-site-setup.md` verification-gate + pre-PR preview procedures | SC-8/SC-9's gate instruments run through them | satisfied — procedures of record in the SOP |

## 6. Traceability

| Requirement | Success criteria |
|---|---|
| R-1 (typeface of record + roles) | SC-3, SC-4 |
| R-2 (vendored set + license records) | SC-1, SC-7 |
| R-3 (sanctioned seam; theme unchanged) | SC-2 |
| R-4 (preload wiring) | SC-5 |
| R-5 (repo-hosted deployment) | SC-6 |
| R-6 (coverage of record) | SC-7 |
| R-7 (preserved behaviors) | SC-2, SC-8 |
| R-8 (records of record) | SC-9 |

## 7. Documentation Sources

| Source | Type | Location | Verification |
|---|---|---|---|
| Typeface-of-record clause + charset note | remote issue body | https://github.com/Brothertown-Language/snea-phonetics/issues/274 | read live via gh CLI, 2026-12-17 |
| Package versions + variant face sets, file sizes | local package state | `dpkg -l` fonts-sil-charis 6.200-1 / fonts-sil-andika 6.200-1 / fonts-dejavu-mono 2.37-8build1; `fc-list` face inventory `/usr/share/fonts/truetype/{charis,andika,dejavu}` | executed 2026-12-17 |
| Sil webfont payload paths (woff2) | local filesystem | `/usr/share/fonts-sil-charis/woff2/`, `/usr/share/fonts-sil-andika/woff2/` (package doc-symlink targets) | `ls` + sizes read, 2026-12-17 |
| License texts of record | package copyright files | `/usr/share/doc/fonts-sil-charis/copyright`, `/usr/share/doc/fonts-sil-andika/copyright` (embed full OFL-1.1-RFN text), `/usr/share/doc/fonts-dejavu-mono/copyright` (Bitstream Vera) | read 2026-12-17 |
| IPA coverage (file level) | fontconfig query | `fc-list ':family=<family>:charset=250,252,254,259,25b,2af' file` over all 12 files | executed 2026-12-17 |
| Upstream release facts | live web | software.sil.org/charis (7.000; 6.200 legacy archived), software.sil.org/andika (7.000; Andika Six 6.210), dejavu-fonts.github.io (2.37 latest, TTF-only packages) | research dispatch, live 2026-12-17 |
| IPA coverage claims (upstream) | live web | software.sil.org/charis/charset/ + /andika/charset/ — "IPA Extensions U+0250..U+02AF fully supported" | research dispatch, live 2026-12-17 |
| Theme font machinery | vendored theme files | `themes/abridge/templates/partials/head.html` L100–106 (preload contract, `type="font/woff2"` hard-coded for local entries); `themes/abridge/sass/abridge.scss` L8–17, L154–167 (font variables, default stacks, `--ff`/`--fm`), `sass/fonts/_Roboto.scss` (the partial pattern) | read (site sweep) 2026-12-17 |
| Site state | tracked + built files | `zola.toml` (no font keys), `sass/abridge.scss` (no font variables), `templates/` (no font wiring), `static/` (no font files), built `public/abridge.css` (`--ff` sans stack, `--fm` mono stack) | site sweep 2026-12-17 |
| SOP records | tracked docs | `docs/sop-site-setup.md` L12 (artifacts-of-record table), L251–268 (vendored provenance), L91–110 (verification gates), `docs/cloudflare-facts.md` F-8 (25 MiB/file cap — the set's largest file is 343 KB) | read 2026-12-17 |
| Vendor-copy path convention | copy-source paths of record | `/usr/share/fonts-sil-{charis,andika}/woff2/` (fonts), `/usr/share/fonts/truetype/dejavu/` (mono ttf), `/usr/share/doc/fonts-{sil-charis,sil-andika,dejavu-mono}/copyright` (license records) | pinned in R-2/SC-1 instrument; byte-compare at implementation |

Note on the sourcing of record: the developer's directive fixes font-file sourcing to filesystem/apt copies; the spec never fetches from any remote for the font set itself. The upstream facts above (versions, formats, licenses) are recorded for the SOP's provenance and upgrade notes — live-verified 2026-12-17, never assumed from training data.

## 8. Cost Frame

- SC-1: acting — one `cmp` script per file, minutes; skipping — a mis-tracked or drift-corrupted byte makes "vendored of record" false and the served fonts unfaithful to the record.
- SC-2: acting — one grep + one diff; skipping — a missing face registration silently drops a variant (e.g. italic) and text falls back unrecorded; a theme edit would break the vendoring procedure's records.
- SC-3: acting — one grep of built CSS; skipping — wire-through can be wrong even with files present (stacks never resolve to the faces).
- SC-4/SC-6: acting — one Playwright session each against the served build; skipping — the adoption would be claimed from config content alone with no runtime or origin-load evidence (the class of defect the system-font coincidence produces).
- SC-5: acting — one grep of built HTML; skipping — dead preloads (wrong type) or wrong faces ship silently.
- SC-7: acting — one cmap script; skipping — a variant with stripped coverage would render tofu exactly on the transcription characters the site exists to carry.
- SC-8: acting — baseline comparison after build/check; skipping — the change quietly breaks ornament/palette or build health.
- SC-9: acting — one read/grep of the SOP; skipping — the adoption is invisible to the records of record and undiagnosable later.

## 9. Edge Cases

- **Copy-source drift at implementation time**: if a recorded source path is missing or altered (e.g. the machine's packages upgraded since 2026-12-17), the vendoring step is a cannot-continue state — report-with-evidence-and-halt; re-basing the pin onto a new package state is a spec revision (the record's inventory moves), never implementation discretion.
- **Fresh builds and deployments consume only tracked files**: the byte-exact copies live in the repository; neither the Cloudflare build image nor any deploy step reads apt state (the sourcing of record is the vendoring-time machine, recorded in the SOP).
- **Preload / TTF contract**: the theme hard-codes `type="font/woff2"` for local preload entries — the mono TTF faces stay out of the array (R-4); a future preload need for a TTF face is a theme-contract change, recorded, not silently added.
- **Reserved Font Names**: "Charis SIL" and "Andika" are the faces' reserved names, used as-is for `@font-face` family names — permitted under OFL-1.1-RFN (the restriction bans renaming, not original-name usage); recorded in the SOP so a later "rename for caution" edit is diagnosed correctly.
- **The mono role's behavioral check timing**: no current page carries `pre`/`code`/`kbd` content (blog posts are prose), so SC-3 verifies the mono role structurally in the compiled CSS today, and the computed-style check for the mono selectors activates when the first mono-rendering surface lands (its content issue's verification set) — recorded here so the activation isn't mistaken for a gap.
- **Reader-side fallback**: readers' browsers without the faces render through the stacks' system fallbacks with `font-display: swap` (the theme partial pattern) — expected behavior; no criterion beyond the swap declaration (SC-2).
- **Client-rendered text follows the body face**: the Mastodon thread-reply widget's rendered replies inherit the page CSS (`--ff`, now leading Charis SIL) — a natural consequence of the adoption, not a separate role assignment; the widget's behavior (fetch, failure modes, silence) is governed by its own record (issue 32) and is untouched by this change.
- **The woff2 symlinks**: the SIL doc payload exposes woff2 through doc-directory symlinks (`…/doc/fonts-sil-*/web/*.woff2` → the payload) — the copy instrument must dereference (cp follows links); the payload paths of record in §7 are the dereferenced targets.

## 10. Completion gate

Every success criterion SC-1 through SC-9 passes before this deliverable is complete; partial implementation is not permitted. The spec's approval is the developer's human gate preceding any plan or implementation.
