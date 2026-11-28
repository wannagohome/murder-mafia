# Revision spec R3 — binding decisions (producer)

Source of the problems: `dev-records/fun-review.md`, which summarises three reviews. Apply EVERYTHING below. Where this spec and older files disagree, this spec wins.

All files live under `final/`.

## Writing rules for every Korean file you touch

1. Narration, rules and instructions end in "~다" (해라체).
   - Spoken lines (dialogue, suggested lines, calls, texts) stay natural spoken Korean (구어체).
   - Keep the existing voice and vocabulary of the surrounding text, and change only what the fix needs.
2. Player files (`final/player/**`) must contain ZERO creator-side text:
   - no IDs like CL-/D12/A07, no file names;
   - no design rationale, no "this proves", no GM notes;
   - no English jargon.
   GM files may contain all of that.
3. Use "진행자" in player files, never "GM".
   - Never use "그녀"; use the person's name.
   - Call 강석진 "강 선생" or "강 선생님" in player files, not "강 원장". "대표원장" stays and refers to the hagwon owner.
4. Do not invent facts beyond this spec and the bible.

## A. Stop the early solve

- **A1. Card 06** `[1막 · 부스 복도·계단 · 06]`: remove 정다은's 22:05 sighting. Keep only the stair-landing window (powder line and the torn foil corner). Retitle it accordingly. The 22:05 sighting stays only in 정다은's own 캐릭터북, as something she chooses whether to tell.
- **A2. Card 22**, the public CCTV log at 00:05: truncate it to the rows from 21:20 through 22:28:20 inclusive. That keeps 민서 leaving 04 at 22:28:04 and 한규식 leaving at 22:28:20.
  - Remove every row from 22:29 onward. Keep its header and the camera-coverage notes.
- **A3. NEW card 82** `[오민서 · CCTV 녹화 · 82]` holds the removed rows, 22:29–22:44, unchanged in content.
  - In-fiction it is footage that 오민서 pulled up on her phone through the 대표원장 app.
  - It is NOT in any deck and is NOT swept. The GM hands it privately to 오민서's player at 00:05.
  - It is a hand card, so she may show it, partly tell it, or hoard it. If she is voted, it is revealed along with her other hidden cards.
- **A4. Public 00:45 folder**: only the grandmother call (card 42) stays public.
  - Card 43 (최도연's ledger) moves into 최도연's bag inner pocket and is relabelled `[가방 · 최도연 · 안주머니 · 43]`.
  - Card 44 (the bank slip) moves into 윤혜정's bag inner pocket and is relabelled `[가방 · 윤혜정 · 안주머니 · 44]`.

## B. Bags get two pockets (votes matter)

Each character's bag has an 앞주머니 (front pocket) and an 안주머니 (inner pocket).
- Vote 1 (23:54) opens the target's 앞주머니.
- Vote 2 (00:36) opens the target's 앞주머니 + 안주머니.
- The 00:43 sweep opens every unopened 앞주머니.
- The 01:08 sweep opens every unopened 안주머니.
- A token search of a consenting person's bag opens only the 앞주머니.

Card labels become `[가방 · <이름> · 앞주머니 · NN]` or `[가방 · <이름> · 안주머니 · NN]`.

| 인물 | 앞주머니 | 안주머니 |
|---|---|---|
| 서지우 | 45 (receipts ONLY: 22:02 cafe, 22:34 convenience store) | 81 NEW: the 15cm metal ruler with white powder, split out of 45; 46 planner |
| 윤혜정 | 29 check + memo | 27 pouch/pencil/sleeve; 28 foil (if not moved); 44 bank slip |
| 한규식 | 33 July exam original (Q14) | 41 confession draft |
| 정다은 | 34 workbook proof (14) | 35 cam-study setting sheet |
| 오민서 | 36 tablet issuance form | 37 1,500만 원 deposit |
| 최도연 | 38 sealed zolpidem | 39 parking stamp + fee sheet; 43 ledger |
| 박태민 | 40 비교과 확인서 draft | 47 연습장 memo |

## C. Accomplice actions with teeth

- **C1. Foil move (23:32)**: card 20 (the foil in the lounge bin) drops "회색 캔버스 천·흑연 섬유".
  - Instead, the pharmacy label on the foil is half torn: only "…서동 … 약국" is readable.
  - Keep the coffee stain.
  - The lounge is 최도연's spot, and she has zolpidem in her bag, so suspicion drifts to her. The trace is the half-label: 윤혜정 works at a 수서동 chain pharmacy, which is public.
- **C2. Midnight texts are PRIVATE**: each player reads only their own. Anyone may lie about their number. There is no automatic comparison.
  - Card 21 no longer says "#2 appears on no phone". It becomes 윤혜정's own inbox screen showing "00:00 수신 메시지 1건 — 삭제됨".
  - It exists only if she deleted, and it is revealed with her 00:43 designated phone record.
  - If she does not delete, she simply holds her own #2 text privately.

## D. The tablet and the final vote

- **D1.** A correct PIN unlocks the tablet for VIEWING only: the scheduled mail, the attachment, and the memo (cards 55, 56). Nobody can cancel early. This reverses the earlier "early cancel respected" ruling.
- **D2. Final vote**, held during the finale (see E):
  - Options:
    - `그대로 발송`: send at 01:30;
    - `발송 취소`: the mail goes to Drafts, and the detectives will still read it;
    - `영구 삭제`: the mail and attachment are deleted and the trash is emptied. This is destruction of evidence.
  - Any option needs 4 of 7 votes. Otherwise the default is `그대로 발송`.
  - If the tablet was never unlocked, there is no vote and the mail sends at 01:30.
- **D3. Vote stance**: every character gets a THIRD personal goal, worth 1 point: the final vote result they need, with a one-line in-character reason.

| 인물 | 원하는 결과 | 이유 (한 줄) |
|---|---|---|
| 서지우 | 그대로 발송 | 돈 주고 산 등수는 필요 없다 |
| 윤혜정 | 영구 삭제 | 딸의 이름까지 엮인 기록을 세상에서 지우고 싶다 |
| 박태민 | 그대로 발송 | 숨어서 받는 합격은 싫다 ("나도 같이 가자") |
| 최도연 | 영구 삭제 | 장부와 수수료가 드러나면 끝이다 |
| 한규식 | 발송 취소 | 메일이 멈춰야 자기 자수서가 먼저 접수된다 |
| 오민서 | 영구 삭제 | 학원을 살리려면 명단이 사라져야 한다 |
| 정다은 | 그대로 발송 | 첨부된 지시 기록이 나가야 민서가 조교에게 떠넘길 수 없다 |

- Scoring becomes: 최종 추리 용지 0–4, plus personal goals 0–3, for 0–7. It is for personal satisfaction, not ranking.

## E. The finale gets room

- 01:22: 최종 추리 용지 is handed out and collected. The GM does NOT score it yet.
- 01:25: the GM freezes the clock: "형사팀이 1층에서 엘리베이터를 기다리고 있다". Everything after runs untimed, about 15 real minutes. In order:
  1. Open the [E] envelopes.
  2. Final lobbying, about 3 minutes. 지우's optional line fits here.
  3. Secret final vote: count it and announce the result, but do not execute it yet.
  4. Confession window. Then the sealed statements are read (윤혜정, 서지우).
  5. The GM's truth summary, with two added sentences:
     - the mother pressed the power button to hide her daughter's name, and that button press is the only reason the mail could not be stopped;
     - at 22:25 she was texting to pay a man her daughter had already drugged.
  6. Execute the vote result. The clock resumes: 01:30, the detectives step out of the elevator.
  7. Epilogue, with three branches (발송 / 취소 / 삭제), plus "never unlocked = 발송".
     - In the 삭제 branch the deletion is discovered later from the account logs, and those who voted delete face 증거인멸 questioning.
  8. Scoring last.
- The 공동설정서 rule text must match this exactly.

## F. Side characters get real decisions

- **정다은**
  - New knowledge: at about 22:36, carrying the last stapled batch out of the print room, she saw 윤혜정 through the glass hurrying into 상담실 04호 with something blue clenched in her right fist. It was the lanyard, but she does not know that.
  - Her dilemma: telling helps 지우 but accuses 지우's mother.
  - She also still holds the 22:05 coffee sighting (A1).
  - Replace her "무한 루프" line with: *"그 사람은 그걸 ‘자습’이라고 불렀죠. 난 ‘재방송’이라고 불렀고요."*
  - Rewrite her three envelopes so each adds a new pressure, not a repeat.
- **오민서**
  - At 00:05 she receives card 82 (A3). Her book explains that she will get her CCTV footage at midnight, and that what she sees is hers to share or keep.
  - Her book also names card 36 (the tablet issuance form) as being in her bag front pocket. Phrase it as "가방 앞주머니에 아이패드 지급 확인서가 있다".
  - Rewrite envelopes 2 and 3 with real pressure.
- **최도연**
  - Add three things to her book:
    - the zolpidem: insomnia, not taken tonight, and if it is found she will be suspected;
    - she clearly remembers the first payment date, 11월 19일. That is the PIN's last pair, but do not say "PIN"; it is just her memory of the date;
    - from the lounge sofa at about 22:05 she saw 서지우 come out of the stair entrance carrying a coffee cup, hands shaking.
  - Rewrite her three envelopes with substance.
- **한규식**: his exam-paper line explicitly mentions "14번 킬러 문항".
- **박태민**: rewrite envelope 2 into a real beat (feeling, memory or doubt; no deduction handed over).
- **윤혜정**
  - Goal 1 becomes: "지우가 의심받거나 지목될 때 최소 두 번, 의심을 당신 쪽으로 끌어온다."
  - Her secret-action section now has only these two choices:
    - the foil move, with the new trace wording;
    - deleting her own midnight text, with the new trace: the deletion shows in her 00:43 phone record.
- **서지우**: goal 1 becomes: "민준이의 이름이 테이블에서 나온 뒤, 민준이는 이 일과 아무 관련이 없다고 모두 앞에서 밝힌다."
- **Every 캐릭터북** gets:
  - the third goal (D3);
  - the bag pocket wording;
  - the private-midnight-text rule where relevant.

## G. GM consistency

- **G1. Sweeps**:
  - Act-end sweeps (23:59, 00:43) reveal only UNDRAWN deck cards plus the designated phone records. They NEVER take cards from players' hands.
  - The bag sweeps are exactly as in B.
  - Hand cards are revealed only voluntarily or by a vote.
  - One authoritative sweep table goes in `gm-script.md`. `engine.md` and `clues.md` must agree with it.
- **G2. Deck order**: each location deck is stacked by card number, ascending, and the lowest number is drawn first.
- **G3.** Shorten 01:08–01:17 dead time. Act 3 runs 00:45–01:22. After the 01:08 sweep, play is free discussion plus PIN work until 01:22.
- **G4.** The GM gets a one-page timeline and a draw log in `gm-script.md`, either as an appendix or by replacing the old cheat-sheet.

## H. Plausibility

- **H1.** One 지구대 officer stays on duty at the 1층 entrance until the detectives arrive. The coffee cup is sealed in a police evidence bag and left on the front desk; it is still visible. The tablet is left with 오민서 because it is hagwon property.
  - Update §1 of the 공동설정서 (md and html), card 01, card 03 (the cup is now inside a sealed evidence bag; its contents are still visible), card 57 and the bible.
- **H2.** The 23:35 death news (card 05) is relayed by that officer coming up to the 5th floor. The hospital does not phone the hagwon.
- **H3.** In the 공동설정서 21:00 scene, change "잠긴 수업용 태블릿" to "수업용 태블릿".
  - The tablet was on and unlocked at 21:00, because auto-lock is off.
- **H4.** Remove "그녀" and replace "강 원장" everywhere in the player files.

## Ownership (each agent edits ONLY its files)

- **Agent CARDS**: `final/player/단서카드.md` and `final/gm/clues.md`.
  - Covers A1–A4, B (labels, the 45/81 split), C1, C2 (card 21), H1/H2 (cards 01, 03, 05, 57), H4 within cards, and G2.
- **Agent RULES**: `final/gm/engine.md`, `final/gm/gm-script.md`, `final/gm/bible.md` (append decisions D27+ and fix the affected sections), and `final/player/공동설정서.md` + `final/player/공동설정서.html`.
  - In the 공동설정서: rules §4–6, the §1 prose (H1, H3), and the §3 public intro if needed.
  - Covers B, C2 rule, D, E, G1–G4, H1–H3.
- **Agent CHARACTERS**: `final/player/캐릭터북/*.md` and `final/player/봉투/*.md`.
  - Covers F, D3, the bag-pocket wording, C2 wording, and H4.
