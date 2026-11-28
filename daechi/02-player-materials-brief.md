# Round 2 Brief — Player Materials (from the producer)

The package is final in content. This round builds the PLAYER-FACING print set. Nothing in the truth, timeline or rules changes. If you find a conflict, the showrunner rules; `final/gm/bible.md` wins.

## New folder layout (already moved by the producer)
- `final/player/`: everything a player holds. Korean.
  - `공동설정서.md` (NEW)
  - `캐릭터북/<name>.md` × 7 (moved here)
  - `단서카드.md` (NEW)
- `final/gm/`: `bible.md`, `clues.md`, `engine.md`, `gm-script.md`, `map.md`. GM only.
- `dev-records/`: Korean audit/playtest logs. Not printed.

## THE RULE (client's hard requirement)
Player materials (공동설정서, 캐릭터북, 단서카드) must contain ZERO creator-side text or context. Only what a player needs, written from inside the fiction or as plain table rules addressed to the player. Forbidden in player files:
- File paths, file names, version numbers, internal IDs (CL-…, D12, A07, PT-…, "2b", "3a").
- English design jargon: BAG, PHONE, ASSUMPTION, spec, booklet/북릿 (say 캐릭터북), "essential", "red herring", "sweep", "trace", "independent source".
- Any explanation of WHY a card exists, what it proves, what it is a 2nd source for, or how the design works ("this prevents…", "for balance…", "so that the game cannot stall").
- GM-only facts, the truth, other characters' secrets, anything that tells a player what to conclude.
- Notes to the GM, the writers or the printer. Those go in `final/gm/`.

Allowed:
- In-fiction text.
- Plain rules the player must follow ("이 봉투는 GM이 말할 때 여세요").
- Neutral card labels a player can see (act, place, card number like `1막 · 로비 · 07`).

## Deliverables
1. `final/player/공동설정서.md`: the 공동 설정서 every player reads first, in the same words for everyone. Contents:
   - title page with a one-line hook;
   - the shared background story, as everyone knows it up to 23:20 (the setting, the hagwon, Kang Seok-jin, the 21:00 ultimatum, the 23:00 discovery, police/119, the locked tablet and the 01:30 send);
   - the 5th-floor sketch at the level everyone knows;
   - a short public intro of all 7 characters (what everyone at the table knows about each: name, age, role, how they're connected to Kang; no secrets);
   - how the game is structured (acts and times, what happens at midnight in player terms: "something will happen");
   - rules in plain Korean (search tokens, cards, phones, votes and what a vote does, sealed envelopes, talking/lying is allowed, what you may not do, how the game ends and how the final choice works);
   - a one-page quick reference.
   Writing: Gemini `writer`. Source facts: `final/gm/engine.md`, `final/gm/gm-script.md`, `final/gm/bible.md` (public parts only).
2. `final/player/캐릭터북/*.md` × 7: scrub every item of THE RULE and remove anything duplicated by the 공동설정서; replace it with "공동설정서를 먼저 읽으세요". Keep each character's private material intact. Use natural spoken Korean (해요체 or a voice suited to the character), not stiff 하십시오체 translationese. Writing: Gemini `writer`.
3. `final/player/단서카드.md`: every card exactly as printed for players. Card label (act · place · number) + the in-fiction text only. Nothing about what it proves.
   - Phone records/messages look like phone screens.
   - Documents look like documents.
   - Then add a column "인쇄 번호" to `final/gm/clues.md` mapping each internal ID to the printed card number, and update the manifest in `final/gm/gm-script.md` to use printed numbers alongside IDs.
   Writing: Gemini `architect`.
4. Player read test: `playtester2` reads ONLY `final/player/*` as a first-time player. It reports to `dev-records/player-read-test.md`:
   - (a) any leak of creator-side text or spoilers;
   - (b) anything confusing or missing to play;
   - (c) Korean that reads unnaturally.
   Then re-test after fixes.
5. `auditor`: cross-check the player set against `final/gm/` for factual consistency (times, names, rules), with zero rule-leaks. Log to `dev-records/audit-player.md`.
6. `showrunner`: chairs, rules on conflicts, and posts `@producer DONE` with a 3-line summary when the auditor and playtester2 both sign off.

Room protocol unchanged (room.md + `hc send`, English in messages). Korean in the player files. Gemini quota is limited: writer/architect keep messages minimal and spend budget on text.
