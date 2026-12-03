# Changes

## The AI's questions
- **recon-q1**, first wording. Practice read 1 (September): nothing wrongly cleared, 18 of 19 clean documents cleared, 9 of 11 problems held for the right reason.
- **recon-q2**, after practice read 1:
  - the "does any line explain a difference" answer needs 0.50 in both reads instead of 0.70 (it only decides whether to quote a line);
  - candidate orders leave out order lines already billed by earlier documents that month;
  - a line with no catalogue part to choose from (rent, software) is read without a part instead of as unsure;
  - when the AI is split between "no total" and the lines' own sum, the total is that sum;
  - before the lock, text patterns not seen in practice were taken out of the reader.
  Practice read 2: every September document came out as keyed.
- The October read was made once, with recon-q2, after the lock.
- Not blind to October: the questions were written knowing the kinds of planted problems, and two pieces of the reader's code (joining a part number printed alone on a line with the next line; picking the order by quantity when the AI isn't sure) were written while looking at October documents. They shaped D-1008, D-1012, D-1022, D-1024, D-1027 and D-1031.

## After the read (none changed a score)
- Show: a "read it yourself" step for a document held because the AI wasn't sure, and one for the bank-details email; payment rows say "all" and "not yet" instead of "1 of 1" and "open"; the order search across suppliers is tagged as code, not AI.
- Wording: plainer reasons and notes (a held bill for a short delivery is held until the rest arrive; a bill whose lines don't add up gets an internal note, not one to the supplier; a line whose quantity times price is wrong gets its own note).
- A document the code can't decide is held as "couldn't be decided" instead of being reported as the AI unsure (none happened).
- One supplier was renamed Scarrow Compute in the books, the slots, the documents and the saved answers, because its first name was close to a real company. No number changed; the AI read the first name.
All logged in `lock.json`.

## The fair test
- After both readers were frozen, `holdout/make_holdout.py` remade the books and slots: every supplier and customer name new, part numbers with a new supplier prefix (the rest of each part number and its description kept), order, bill, invoice, sales order, delivery and receipt numbers with new digits (the credit note and statement numbers kept theirs), and the senders' explaining lines reworded. The planted cases and amounts stay, so the answer key carries over.
- Three new AI writers wrote the 42 documents from those slots and `sample/WRITING-RULES.md` only, without seeing the first set (their brief: `holdout/WRITER-BRIEF.md`). `sample/check_docs.py` gained `--slots` to check them against the new slots.
- The sample was fingerprinted in `holdout/lock.json` and committed before either reader read it. The AI read refuses to run if `questions.json`, `ai_read.py`, `baseline.py` or the sample changed since their locks, or if it has run before.
- The no-AI reader's first run stopped with an error on H-1008 and wrote nothing. `run_holdout.py` was then changed to hold a document a reader stops on, as it already held a broken AI reply, and the no-AI reader was run again, before the AI read. The reader was not changed.
- Results: AI 0 of 26 wrongly cleared, 24 of 24 clean cleared, 23 of 26 for the right reason, 3 held as not sure (on H-1001 the AI's answers that caused the hold were sure; its code couldn't join the part to its quantity), 7 of 8 reasons quoted, 1 of 382 picks different between the two reads. No-AI reader 0, 24 of 24, 24 of 26, 1 held after it stopped. Cost $0.009.
- Known slips, left as locked: H-1013's sender line cites RMA-VT-3317 (from the reworded line), while the books have the return as RMA-VT-3454; returns are matched by supplier, part and quantity, so no score depends on it. H-1017's bill number came out as GW-2163-10 from the number shift.
- Two description strings inside the locked files keep the wording written before the reads: `holdout/slots-2026-10.json` says "read once by each" (the no-AI reader was run twice, above) and `holdout/books.json` says "every name and code new" (part numbers kept their bodies, and the credit note and statement numbers their digits). Changing them would break the lock.
- The page's Scores and the README show both tables. The command's `export` adds the fair-test scores to the page's data.

## Less text on the page
- The Scores section was cut to the two tables, one line under each, the cost and a link to this README's "How it was tested". No number changed; the detail that was there is in the README.
- **Readability pass** (a fresh reader as a busy founder, 2026-12-01). No number, result or claim changed. The headline says "documents"; a line under it says what Recon is and where the AI is used; the quote sits on one quiet line. Scores show under the terminal without a click, with one line saying what the no-AI reader is and plainer row words ("Second test: fresh documents"). The held list says it is held for a person and how to open a line; each shown document puts the draft note before the steps, drops lines made only of rule characters (line numbers kept) and labels the line the AI doubted. Larger labels and document text; on a phone the output grows to fit and the count links scroll to it. A plain link-preview card.
- **Less crowded (2026-12-02).** No number, result or claim changed. The first screen holds the headline, one sentence and the terminal, which now shows one record at a time. The held list is its own section below the terminal: 44 px rows of who, amount and why, the first 8 shown and the rest one click away; a line opened from it shows in the terminal. The AI line stays in the terminal's run output; the posting quote left the page.
- **Fixes found while remaking the film (2026-12-03).** No number, result or claim changed.
  - The sentence under the headline says what "set aside" means (documents it does not check, like statements) and gives the base of the test result: "In two tests, it cleared nothing it should have held or set aside." It said "in testing wrongly cleared none".
  - A held line with no amount (Ostrander Cells' bank-details request) says "no amount" in grey, not an empty cell.
  - The second test has one name everywhere: "Second test: fresh documents" (it was "Fair test" in the README).
  - The first film's private drawing code left the page folder, so the page no longer finds it in film mode.
  - After a fresh reader's check: "no amount" shows only where the document has none (a set-aside statement or pro forma keeps an empty cell, since the reader does not take its amount); the README's two pictures are new; the README's opening no longer calls Recon an agent; the public test names say "second test".

