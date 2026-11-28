# Polish brief (Gemini) — make the player text read beautifully

You are the prose polisher. Many player files were rewritten quickly in several revision rounds. Your job: make every player-facing Korean text read as naturally, smoothly and atmospherically as a well-made Korean murder-mystery café product, without changing a single fact.

## Files (edit in place, in this order)
1. `final/player/공동설정서.md`
2. `final/player/캐릭터북/*.md` (7 books)
3. `final/player/봉투/*.md` (24 envelopes)
4. `final/player/단서카드.md`: polish only narration and descriptions. Do NOT touch the content inside document, log, receipt or message boxes (``` blocks, quoted texts, tables of times).

Do NOT edit anything under `final/gm/` and do NOT edit `공동설정서.html` (the producer syncs it).

## What to improve
- Flow and rhythm: vary sentence length, remove repetition, cut clumsy or translation-like phrasing, and keep the tone consistent within each file.
- Character voice: each book should feel like its own person (a 19-year-old student, a pharmacist mother, a 58-year-old teacher, a hagwon manager, a TA, a broker mom).
- Envelopes should hit emotionally. They should be short and vivid, with no padding.

## Hard rules (violating any of these = failure)
1. **Facts are frozen.** Never change any of the following:
   - times, dates, numbers, amounts, card numbers or labels;
   - names, places, item names, who did, saw or knows what;
   - goals and their conditions;
   - rule mechanics.
   Never add a new fact, clue, thought, or deduction a character could not know. Never remove a fact.
2. **Quoted lines** (anything in quotes / `*"..."*` / blockquotes that a character says, texts, calls, notes) keep their exact wording, unless the line is clearly unnatural spoken Korean. Even then change it only minimally and keep its meaning.
3. **Style:**
   - narration, descriptions, rules and instructions end in "~다" (해라체 문어체);
   - spoken lines stay natural 구어체;
   - say "진행자"; never use "GM", "그녀", internal IDs or English jargon;
   - write nothing from the creator's side.
4. **Structure:** keep the headings, section order, tables, bullet structure and markdown formatting. You may merge or split sentences inside a paragraph.
5. **Scope:** keep the length roughly the same, within ±15%.

## Process
- Work file by file.
- After each folder, append one line to `room.md`: `@producer POLISHED <folder>`.
- Do not self-verify beyond rereading your own sentence; the producer verifies with a fact diff.
- If the quota runs low, finish the current file cleanly before stopping.
