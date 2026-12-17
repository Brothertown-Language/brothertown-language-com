<!-- Local issue store agent guidance: spec for brothertown-language-com#36. See README.md. -->
# Spec — brothertown-language-com#36: publish the Prince-Speck 1904 retypeset edition as a blog entry

Status: implemented (branch `feature/blog-ps1904-edition`, PR pending at filing).
Provenance: developer-directed session, 2026-12-17; directives quoted below are
the developer's own words in that session.

## 1. Scope

A draft blog entry on brothertown-language.com presenting the Prince-Speck
1904 retypeset edition only — "no cognates; I only want the fucking
spec-prince doc blogged about" (developer, 2026-12-17) — with the retypeset
PDF and a picture; plus the SOP image rule of record.

## 2. Requirements (SCs = behavioral/structural by nature; verified by build + serve)

1. **Draft status.** `draft = true`; the draft→published flip requires an
   explicit developer publish instruction (repo content rule). The Mastodon
   thread URL placeholder (`MASTODON_THREAD_URL`) fills at publish, together
   with the discussion-thread anchor the widget rule references.
2. **PDF carried.** `prince-speck-1904.pdf` (33 pp., 147 KB, the tracked
   edition of record from `snea-phonetics/docs/research/editions/
   prince-speck-1904/`) as a post-folder asset, linked from the body.
3. **Picture mandatory.** Per the SOP amended in the same change: every
   published blog entry carries a picture. This entry: p. 18 plate — display
   crop + uncropped original kept alongside; credit line in the
   credit-line-register form, naming the Internet Archive as download source
   (`https://archive.org/details/jstor-659295`, live-verified 2026-12-17);
   "downloaded from the Internet Archive (1904 text, public domain)".
4. **Sample entries.** Real 1904 entries, three-column HTML table, two rows
   per entry: row 1 = 1904 print | /IPA/ | practical (header row, cells bare);
   row 2 = gloss | note spanning cells 2–3. Grounding:
   - /IPA/ computed strictly from Prince's printed pronunciation key
     (p. 18), referenced to 1904-era English (his "not" = /ɑ/ unrounded era
     American, "aw" = /ɔː/).
   - Prince's "English values" consonants analyzed not as phonemes of the
     language: his ⟨j⟩ (recorder's [dʒ]) carries /tʃ/; ⟨sh⟩ = /ʃ/;
     ⟨ch⟩ = /tʃ/; light breathing ʻ = /h/.
   - Practical column in Costa/BL letter conventions: schwa → ⟨u⟩, â → ⟨ô⟩,
     ū → ⟨o⟩, ĭ → ⟨i⟩, ĕ → ⟨e⟩, ⟨j⟩ → ⟨č⟩, sh → ⟨š⟩, ch → ⟨č⟩,
     breathing ʻ → ⟨h⟩; **⟨b⟩, ⟨g⟩, ⟨d⟩ are not Costa letters — the set
     carries one unaspirated stop letter apiece (p, k, t)** (developer
     rulings: "'b' is NOT a valid letter", "the fucking 'b' is not a fucking
     Costa letter", "'j'" rejected — the working table's practical cells were
     corrected cell by cell until the set matches, developer rulings
     2026-12-17). No blank readings: every printed parenthetical yields a
     reading (⟨Bosu⟩ resolves via the edition's breathing-mark note).
5. **Notation key** explaining the three positions inline.
6. **Check our work.** Reader-invitation section: double-check against the
   scanned original; report discrepancies via the post's Mastodon thread;
   corrections land in the tracked edition record.
7. **Provenance caveats** (developer, 2026-12-17): (a) historical entries may
   change form under the PSNEA comparative analysis — languages listed:
   Mohegan-Pequot, Narragansett, Quiripi, Wampanoag (Massachusett);
   (b) the project is currently setting up the PSNEA comparative analysis,
   which must happen before the Brothertown Language can be properly
   compiled for general use; (c) Modern Mohegan dictionary comparison shown,
   not silently reconciled (⟨táput ni⟩ / ⟨Wiqáhsun⟩ / ⟨aquy⟩ / ⟨mutáh⟩ —
   tracked corpus record).
8. **Entry mechanics** (repo rules of record): site tags populated
   (Brothertown, Linguistics, Indigenous — Mastodon API volume check run
   2026-12-17), hashtags block after the sign-off, community "we" voice,
   byline "Brothertown Language", TOML bare-Z front-matter date.
9. **SOP rule** (developer: "update SOP as a part of this. *all* blog entries
   get a picture"): `docs/sop-site-setup.md` Blog images section opens with
   the required-form rule checked at the PR review gate.

## 3. Out of scope

- The #261 no-cognate research note as blog content (developer exclusion, above).
- Draft→published flip; Mastodon thread URL replacement; per-entry widget
  anchor — all ride the later publish instruction.

## 4. Verification record

- `./zola check`: clean (done in 8.4s, site content 3 pages — session log).
- `./build.sh`: green; `public/blog/the-1904-mohegan-pequot-glossary/`
  carries `index.html`, the PDF, and both PNGs (BUILD-OK / PDF-OK / IMG-OK).
- Served review (`./zola serve --drafts --port 1111`) presented to the
  developer throughout the session; every table layout and notation rule was
  developer-reviewable and corrected interactively (session record).
- Fresh-context verify dispatch: filed with the PR (one dispatch, per the
  verify card's rule).
