# Changelog

Corrections are made in the source data, checked on the page images, and published here as new versions.
Each file's `revisionDesc` records the changes to that file. Version numbers: the third digit for corrections of
readings and numbers, the second for additions to the encoding or larger revisions of the divisions, the first for
changes that affect how passages are cited.

## 1.3.0 (2026-12-22)

- Bekker numbers inside the text, CAG XXI.2 (the four commentaries on the *Rhetoric*). The edition prints them in square
  brackets in the running text, and they had been part of the text. All 2,084 are now `milestone unit="bekker"`, with the
  full number in `n` and the printed form in `rend`: Anonymus, *In Rhetorica* (`tlg4026.tlg001`) 1,761; the two fragments
  (`tlg4026.tlg002`, `tlg4026.tlg003`) 24 and 12; Stephanus (`tlg9020.tlg001`) 287.
  - Three misprints of the edition are given with the right number in `n`: `tlg4026.tlg001` p. 223 l. 3, printed
    `[1404 a 2]` for `1414a2`, and p. 229 l. 28, `[1405 a 1]` for `1415a1`; `tlg9020.tlg001` p. 285 l. 11,
    `[1371 a 21]` for `1373a21`.
  - Six numbers damaged in the transcription are given as printed: `tlg4026.tlg001` p. 17 l. 12 `[1361a1]`, p. 60 l. 22
    `[1369a5]`, p. 61 l. 15 `[1368b33]`, p. 61 l. 29 `[1369a2]`, p. 81 l. 20 `[1376a2]`, p. 122 l. 37 `[1392a4]`.
- Anonymus, *In Rhetorica*, pp. 204–259: the second folio count of the right margin (`[f. 65r]` etc., 84 places), which
  had been transcribed into the text, removed from it.
- Three lemma quotations that had taken in a line of the commentary now end before it: Olympiodorus, *In Meteora*
  (`tlg4019.tlg003`) p. 109 l. 21; Philoponus, *In De Generatione et Corruptione* (`tlg4015.tlg006`) p. 33 l. 24;
  Philoponus, *In Physica* (`tlg4015.tlg009`) p. 347 l. 28. They were found in a check of all lemma quotations.
- The lists of the numbers and of the folio marks are in `provenance/`.
- Totals: 14,335 Bekker references (12,251 in 1.2.0). The divisions, their numbers, the lines, the pages and the
  apparatus entries are unchanged.

## 1.2.0 (2026-12-16)

- The divisions of 25 places in 15 files corrected on the page images. After version 1.1.0 we searched all 59 files
  for three patterns: headings that are in fact lemmata or lines of text; Bekker references that do not stand at the
  head of a lemma division; and lemma divisions without a quotation in commentaries where the lemma is set apart.
  Every candidate was checked on the page image. Division numbers below are those of this version.
  - Lemmata that had been encoded as headings, now lemma divisions with the lemma as a quotation:
    Ammonius, *In Isagogen* (`tlg4016.tlg001`) p. 91 l. 20 (new section 2.60) and p. 117 ll. 9–10 (2.96; the same
    lemma is printed twice, ll. 3–4 and 9–10, and 2.95 is now the first of them with its commentary);
    Ammonius, *In Categorias* (`tlg4016.tlg002`) p. 15 l. 3 `1a1` (new lemma 1.1);
    Alexander, *In Topica* (`tlg0732.tlg006`) p. 372 l. 9 (new lemma 5.4, printed without a Bekker reference);
    Alexander, *In Metaphysica* (`tlg0732.tlg004`) p. 568 l. 38: the second line of lemma `1046a36`, now inside the
    quotation.
  - Lemmata that were not divisions of their own, or began at the wrong line; their Bekker reference had been put at
    the head of the page or inside the preceding division:
    Ammonius, *In Analytica Priora* (`tlg4016.tlg004`) p. 41 l. 8 `30a19` (new lemma 4.2), p. 47 l. 1 `32b9` (new
    7.10), p. 47 l. 37 `32b25` (new 7.19), p. 70 l. 1 `41b6` (new 20.1), p. 72 l. 31 `41b39` (20.8, which began one
    line early); p. 48: the reference `32b38`, given twice, stands once, and the heading before it is the heading of
    chapter 8;
    Ammonius, *In De Interpretatione* (`tlg4016.tlg003`) p. 54 l. 1 `16b19` (lemma 1.10, which began at l. 23 in the
    middle of the commentary);
    Eustratius et al., *In Ethica Nicomachea* (`tlg4031.tlg002`) p. 564 ll. 16–17 `1175a29` (new lemma 9.27).
  - Lemma quotations marked where the lemma and its commentary had been one paragraph:
    Ammonius, *In De Interpretatione* p. 123 ll. 1–14 (`17b38`), p. 203 l. 21 – p. 204 l. 14 (`20b31`), p. 219 l. 24 –
    p. 221 l. 10 (`21a38`), p. 238 l. 20 – p. 239 l. 16 (`22b29`);
    Simplicius, *In De Caelo* (`tlg4013.tlg001`) p. 116 ll. 3–4 `270b4` (the words "P. 270b4" taken out of the text).
  - Divisions removed where the print has no lemma (the continuation of the commentary after a page break or a
    figure): Simplicius, *In De Caelo* p. 529 l. 1; Simplicius, *In Physica* (`tlg4013.tlg004`) p. 457 l. 20;
    Alexander, *In Meteorologica* (`tlg0732.tlg008`) p. 161 l. 1.
  - A lemma split in two divisions, now one: Philoponus, *In Analytica Priora* (`tlg4015.tlg002`) p. 119 ll. 2–3
    `29b29` (lemma 2.1; there is no lemma 2.0 any more).
  - Lines of text that had been encoded as headings: Simplicius, *In De Anima* (`tlg4013.tlg005`) p. 327 l. 3; Elias,
    *In Categorias* (`tlg4020.tlg002`) p. 123 l. 12.
  - Misprints of the edition in two references, recorded with `<sic>` and `<corr>`: Philoponus, *In Physica*
    (`tlg4015.tlg009`) p. 77 l. 28, printed `185b31` for `186b31`; David, *In Isagogen* (`tlg4021.tlg002`) p. 175
    l. 18, printed `2,8` for `8,8` (the printed words "p. 2,8" stay in the text).
- A reading corrected: Ammonius, *In Analytica Priora* p. 72 l. 30, `διαφέρει.` (the full stop was missing).
- Divisions renumbered (328 divisions in nine files; v1.1.0 → 1.2.0). Divisions are numbered in sequence within
  their parent division, so the divisions after a corrected place have new numbers:
  - Alexander, *In Topica* (`tlg0732.tlg006`): 5.4–5.93 → 5.5–5.94.
  - Alexander, *In Meteorologica* (`tlg0732.tlg008`): 3.20–3.28 → 3.19–3.27.
  - Simplicius, *In De Caelo* (`tlg4013.tlg001`): 2.60–2.69 → 2.59–2.68.
  - Simplicius, *In Physica* (`tlg4013.tlg004`): 3.29–3.70 → 3.28–3.69.
  - Philoponus, *In Analytica Priora* (`tlg4015.tlg002`): 2.0 → 2.1 (joined with the former 2.1).
  - Ammonius, *In Isagogen* (`tlg4016.tlg001`): 2.60–2.126 → 2.61–2.127.
  - Ammonius, *In Categorias* (`tlg4016.tlg002`): 1.1–1.25 → 1.2–1.26.
  - Ammonius, *In Analytica Priora* (`tlg4016.tlg004`): 4.2–4.5 → 4.3–4.6; 7.10–7.17 → 7.11–7.18 and 7.18–7.19 →
    7.20–7.21; 20.1–20.16 → 20.2–20.17.
  - Eustratius et al., *In Ethica Nicomachea* (`tlg4031.tlg002`): 9.27–9.80 → 9.28–9.81.
- Totals: 12,369 lemma divisions (12,366 in 1.1.0) and 12,251 Bekker references (12,253: three that were given twice
  now stand once, and one is new). The lines, pages and apparatus entries are unchanged.

## 1.1.0 (2026-12-15)

- The divisions and Bekker references of 15 places in nine files corrected on the page images. They were found by
  comparing the files with CleanedCAG (Zarakovitis 2026) and with the marginal Bekker numbers of First1KGreek, and
  each was then checked on the page image. We are grateful for both resources. Division numbers below are those of
  this version.
  - Bekker reference corrected: Alexander, *In Metaphysica* (`tlg0732.tlg004`) p. 286 l. 25, lemma 4.41: the print
    reads `1007a27`. Version 1.0.4 changed this reference to `1007a23`, which was wrong; we apologise for the error.
    The words "p. 1007ᵃ 27" that the transcription had left at the start of the lemma are taken out of the text.
  - Lemmata that the divisions had missed or left unmarked, now encoded with their Bekker reference and the lemma as a
    quotation (in a division of their own where there was none):
    Alexander, *In Metaphysica* p. 581 l. 12 `1048b35` (new lemma 9.11), p. 604 l. 30 `1052b1` (new 10.2), p. 618
    l. 35 `1055a6` (new 10.16, until now a heading inside the preceding lemma);
    Alexander, *In Topica* (`tlg0732.tlg006`) p. 538 l. 20 `158a7` (division 8.41, whose lemma had been left
    unmarked; the words "p. 158 a 7" taken out of the text);
    Elias, *In Categorias* (`tlg4020.tlg002`) p. 141 l. 17 `1a6` (new lemma 1.12; the garbled words "p. 1 1a6 6"
    taken out of the text);
    Olympiodorus, *In Categorias* (`tlg4019.tlg002`) p. 26 l. 5 `1a1` (new lemma 2.1; chapter 2 had only lemma 0).
  - Lecture headings: David, *In Isagogen* (`tlg4021.tlg002`) p. 121 l. 19, p. 142 l. 22, p. 172 l. 21, p. 204 l. 24.
    The headings of lectures θʹ, ιςʹ, κγʹ and λβʹ had been encoded as lemmata. They are now the headings of their
    sections, as in the other 29 lectures, and the division that split lecture ιςʹ after its heading is removed.
  - Divisions split in two where the print has one lemma with its commentary, now joined:
    Philoponus, *In Categorias* (`tlg4015.tlg001`) p. 80 (2.30);
    Philoponus, *In Physica* (`tlg4015.tlg009`) p. 635 (4.152);
    Olympiodorus, *In Meteorologica* (`tlg4019.tlg003`) p. 92 (1.14.1);
    Eustratius et al., *In Ethica Nicomachea* (`tlg4031.tlg002`) p. 294 (6.22).
- Divisions renumbered. In nine files, divisions are numbered in sequence within their parent division, so the lemmata
  after a corrected place have new numbers (446 lemma divisions in seven files; v1.0.4 → 1.1.0):
  - Alexander, *In Metaphysica* (`tlg0732.tlg004`): book 9, 9.11–9.25 → 9.12–9.26; book 10, 10.2–10.14 → 10.3–10.15
    and 10.15–10.27 → 10.17–10.29.
  - Elias, *In Categorias* (`tlg4020.tlg002`): 1.12–1.44 → 1.13–1.45.
  - Philoponus, *In Categorias* (`tlg4015.tlg001`): 2.32–2.34 → 2.31–2.33.
  - Philoponus, *In Physica* (`tlg4015.tlg009`): book 4, 4.154–4.357 → 4.153–4.356.
  - Olympiodorus, *In Meteorologica* (`tlg4019.tlg003`): 1.14.3–1.14.18 → 1.14.2–1.14.17.
  - Eustratius et al., *In Ethica Nicomachea* (`tlg4031.tlg002`): 6.24–6.125 → 6.23–6.124.
  - David, *In Isagogen* (`tlg4021.tlg002`): lecture ιςʹ, 2.16.3–2.16.9 → 2.16.1–2.16.7; lecture κγʹ, 2.23.2–2.23.12 →
    2.23.1–2.23.11; lecture λβʹ, 2.32.2–2.32.30 → 2.32.1–2.32.29. Lecture θʹ (2.9) had no lemma besides its heading and now has no
    lemma division, like the other 16 sections without lemmata.

  Citations by page and line (e.g. 286.25) and the `xml:id` of the lines are unchanged. A citation made by division
  number with version 1.0.4 points to a different passage within these ranges. Alexander *In Topica* and Olympiodorus
  *In Categorias* have no renumbered divisions.
- The text is unchanged apart from the three printed references taken out (Alexander *In Metaphysica* p. 286,
  *In Topica* p. 538, Elias p. 141); lines, page breaks, apparatus entries and older-edition references are unchanged.
- Recorded in each file's `revisionDesc`. `metadata/works.tsv` and the README follow: lemmata with Bekker reference
  12,249 → 12,253.

## 1.0.4 (2026-11-24)

- Bekker references of 13 lemmata in four of the 15 hand-divided files corrected on the page images
  (`milestone[@unit='bekker']/@n`; the text is unchanged). The divisions of these files had taken the reference from an
  earlier reading, not from the line printed before the lemma; a comparison of all 1,234 references of the four files
  with the print found these 13:
  Alexander, *In Metaphysica* (`tlg0732.tlg004`) p. 64 `988b22`, p. 179 `996a1`, p. 286 `1007a23`, p. 654 `1062b33`,
  p. 729 `1076b39`, p. 835 `1093b7`;
  Ammonius, *In Categorias* (`tlg4016.tlg002`) p. 24 `1a16`;
  Ammonius, *In De interpretatione* (`tlg4016.tlg003`) p. 54 `16b19`, p. 81 `17a26`, p. 188 `20a31`;
  Syrianus, *In Metaphysica* (`tlg4017.tlg001`) p. 119 `1079b31`, p. 176 `1090a2`, p. 183 `1091b16`.
- Bekker references misprinted in the CAG volumes themselves (15, found when the lemmata were linked to the text of
  Aristotle and checked on the page images) are now kept and given with the right reference,
  `<choice><sic><milestone unit="bekker" n="…"/></sic><corr><milestone unit="bekker" n="…"/></corr></choice>`
  at the start of the lemma (see `docs/encoding.md` §3):
  Ps.-Alexander, *In Sophisticos elenchos* (`tlg0732.tlgX01`) p. 141 `117a20` for `177a20`;
  Olympiodorus, *In Meteorologica* (`tlg4019.tlg003`) p. 65 `324b26` for `344b26`, p. 140 `353a32` for `355a32`;
  Philoponus, *In Analytica priora* (`tlg4015.tlg002`) p. 176 `33b14` for `34b14`, p. 476 `29a22` for `69a22`,
  p. 477 `26a37` for `69a37`;
  Philoponus, *In Analytica posteriora* (`tlg4015.tlg004`) p. 87 `73b27` for `74b27`, `73b28` for `74b28`,
  p. 311 `38a16` for `88a16`;
  Philoponus, *In Physica* (`tlg4015.tlg009`) p. 125 `288b28` for `188b28`, p. 280 `297a30` for `197a30`,
  p. 863 `132b14` for `232b14`;
  Eustratius et al., *In Ethica Nicomachea* (`tlg4031.tlg002`) p. 8 `194a3` for `1094a3`, p. 562 `1178a18` for `1175a18`;
  Michael, *In Parva naturalia* (`tlg4034.tlg002`) p. 17 `151a8` for `451a8`.
- Recorded in each file's `revisionDesc`. The counts are unchanged (a misprinted reference counts once).

## 1.0.3 (2026-11-23)

- The Greek text of 57 of the 59 files corrected on the page images. The four translations made for the Humanitext
  Reader were reviewed by a language model, and the review questioned about 3,190 readings of the Greek. Each was
  collated with the page image (read independently, at least twice wherever the print does not have the proposed form,
  by a language model, Claude; the 28 places it could not settle were read by the editor):
  - 2,349 errors of the transcription (OCR) corrected;
  - 457 evident misprints of the edition kept and given with the correct form (`<choice><sic>…</sic><corr>…</corr></choice>`);
  - 188 evident misprints in a word broken at the line end, which cannot carry `choice`, corrected in the text;
  - 49 lines that are not text (letters of a diagram, a mark at the foot of the page, a line of the apparatus) taken
    out of the text, and one line of text restored.
  Where the print has the questioned form and it is no evident misprint, the text is left as printed.
  Recorded in each file's `revisionDesc` with the counts for that file.
- Not changed: `tlg2034.tlg006` and `tlg4026.tlg003` (nothing to correct).
- `metadata/works.tsv` and the counts in the README follow (lines 474,795; apparatus entries 217,044).

## 1.0.2 (2026-11-18)

- Bekker references of 13 lemmata, misread by the OCR, corrected on the page images
  (`milestone[@unit='bekker']/@n`; the text is unchanged):
  Alexander, *In Metaphysica* (`tlg0732.tlg004`) p. 284 `1007a8`, p. 547 `1042b9`, p. 683 `1071a11`;
  Philoponus, *In Categorias* (`tlg4015.tlg001`) p. 17 `1a1`, p. 68 `3a29`;
  Philoponus, *In Analytica priora* (`tlg4015.tlg002`) p. 379 `52a24`;
  Ammonius, *In De interpretatione* (`tlg4016.tlg003`) p. 29 `16a19`, p. 266 `23b32`;
  Syrianus, *In Metaphysica* (`tlg4017.tlg001`) p. 146 `1084a2`, p. 148 `1084a18`;
  Eustratius et al., *In Ethica Nicomachea* (`tlg4031.tlg002`) p. 38 `1096a5`, p. 296 `1139b33`, p. 516 `1170a25`.
  Recorded in each file's `revisionDesc`.
- Not changed: references that are misprinted in the CAG volumes themselves are kept as printed
  (e.g. Ps.-Alexander, *In Sophisticos elenchos* p. 141 "p. 117a20" for 177a20).

## 1.0.1 (2026-11-17)

- Michael of Ephesus, *In libros de animalium motione commentarium* (CAG XXII.2, `tlg4034.tlg004`): the last page,
  p. 131, was missing from the transcription. Its five lines (131.1–5) and two apparatus entries are restored from the
  page image and collated with the First1KGreek text; the two disagreements were decided on the image. Recorded in the
  file's `revisionDesc`.
- `metadata/works.tsv` and the counts in the README follow (lines 474,843; apparatus entries 217,043).

## 1.0.0 (2026-11-17)

First public release: 59 TEI files (CAG I–XXIII), `metadata/works.tsv`, `docs/encoding.md`.
All files validate against TEI `tei_all` (P5 version 4.12.0).
