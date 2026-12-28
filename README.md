# PPIS Question Paper Maker

A single page that formats a question paper in the school appraisal worksheet layout,
checks it for mistakes and prints it as a PDF on the school letterhead.

Live: https://alishakanwar-crypto.github.io/ppis-question-papers/

The paper stays on the teacher own computer; nothing is uploaded.

A paper already typed in Word can be used too: under **2 Questions**, choose the `.docx` file.
The page reads it in the browser, checks it and opens the Save-as-PDF window. With **Keep my Word
layout** ticked (the default) the paper prints as it was laid out in Word: every box, table, text
box, drawn box and picture stays where the teacher put it; only the school logo, the page border and
the school font are added (Word's own letterhead logo is left out). Text boxes and shapes become boxes
of the same size just under their line. Unticked, the questions are rewritten in the maker's own
lines (`Q1.`, `a.`, `(a) … (b) …`, `MATCH:`, `BOX:`, `TABLE:`, `FRAME:`, `LINES:`, `PIC:`) and laid
out in the maker's format; editing box 2 after an upload also switches to that layout. The Word
layout is drawn with [docx-preview](https://github.com/VolodymyrBaydalka/docxjs) 0.3.6 (Apache-2.0)
and [JSZip](https://stuk.github.io/jszip/) 3.10.1 (MIT), kept in `vendor/`. Old `.doc` files must first be saved as `.docx` in Word.

**Tell the paper maker what to fix** (box 3) takes plain-English commands such as `font size 13`,
`bigger font`, `line spacing roomy`, `no indent`, `questions not bold`, `Q3 marks 2`,
`add 4 lines after Q5`, `remove lines from Q2`, `add a gap after Q6`, `delete Q7`, `renumber`,
`replace colour with color`, `make "not" bold`, `centre the word "or"`, `align questions left`,
`fix the cut-off text`, `format the questions properly`, `title Unit Test 1`, `fix errors`, `pdf` and `undo`,
one per line or joined with "and". They are worked out in the page by fixed rules (no AI service, nothing
is sent anywhere); anything not understood is listed in red. On a Word paper kept in its own layout the
change is made to that layout too (sizes scale the whole paper from Word's own body size), so its boxes and
pictures stay.

## English Answer Checker

`checker.html` (live: https://alishakanwar-crypto.github.io/ppis-question-papers/checker.html) is a
phone page for marking students' handwritten English. Scan a notebook page or answer sheet with the
camera; each photo is sent to the school server (`POST /api/answer-check` on `ppis-whatsapp-bot`),
which boxes every handwritten word, asks ChatGPT to read the page and list the spelling,
punctuation, capital-letter, grammar and word-use errors, and returns them with their positions.
The page draws each error in red on the photo with the correction, lists them with a short reason,
lets the teacher remove any mark with ✕, and saves the marked page as a JPG or all pages as a PDF.
Photos are not stored. Add `?api=http://127.0.0.1:8077` to test against a local server.

## Live Worksheets (Retain Bridge)

Interactive worksheets that mark themselves, made from a teacher's Word file.

- `worksheet-maker.html` — the teacher uploads a .docx (with its answer key) or pastes the text.
  The page reads it in the browser (text, tables, pictures) and the school server
  (`POST /api/lw/convert` on `ppis-whatsapp-bot`) asks ChatGPT to turn it into multiple-choice,
  true/false, fill-in-the-blank, match-the-following and one-word questions. The teacher checks and
  edits them (answers ChatGPT had to work out are shown in yellow), saves, and gets a private edit
  link plus the student link. Results per question, with "Revisit" below 60%, show in the same
  page and download as a CSV for Excel/Sheets.
- `worksheet-review.html?key=REVIEW_KEY` — the reviewer lists every worksheet, tries it as a
  student and approves it or sends it back with a comment. Students can open a worksheet only after
  it is approved; any teacher edit sends it back for review. `REVIEW_KEY` is the Fly secret
  `LW_REVIEW_KEY`.
- `worksheet.html?id=…` — the student page (phone or computer). Answers are marked on the server,
  so the answer key never reaches the student's browser.

Add `&api=http://127.0.0.1:8000` to any of them to test against a local server.
