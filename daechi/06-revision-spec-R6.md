# Revision spec R6 — binding (producer)

This builds on R3, R4 and R5; R6 wins where they conflict. The writing rules have not changed:
- narration ends in ~다, dialogue is 구어체;
- keep the existing voice;
- player files contain zero creator-side text.

## MAJOR A — Card 24 must not speak for 정다은

Card 24 changes from "정다은 조교의 진술" to a physical trace: a sticky note on the front-desk monitor, in 다은's handwriting.

> "22:40 지우 — 부스1 열쇠? (폰은 손에 있었음) → 실장님께 여쭤보라 함"

- No quoted testimony.
- The title is something like "프런트 데스크 모니터의 포스트잇".
- Update the clues.md mirror.
- If any engine or gm-script trigger names "다은의 진술 24", reword it to "포스트잇 24".
- In 다은's book, one line says she jotted that memo at 22:40 out of habit, and that it is still stuck on the monitor.

## MAJOR B — 지우's scripted lie must not name the coffee

- 서지우's book, lie line: *"10시쯤 심부름으로 잠깐 들렀다가 바로 나왔어요."*
- Add one line of guidance: "커피라는 말은 먼저 꺼내지 않는다. 다은 언니가 봤을지도 모른다."
- Fix the 서지우 row of the bible §7 lie table to match.

## Minor fixes

1. **Bag custody.** The 진행자 keeps the bag envelopes.
   - An owner may voluntarily reveal a card from their own pocket at any time.
   - An owner may not take a pocket card into their hand.
   - Add this to engine §3 and 공동설정서 §5 ④ (md and html).
2. **No hand-offs at votes.** Cards cannot be passed to another player from the moment a vote is announced until its result is carried out.
   - A card passed earlier belongs to the receiver.
   - Add this to engine §3 and 공동설정서 §5 ③.
3. **Cup prop.** In 공동설정서 §1 (md and html) and the gm-script, the sealed evidence bag shows the cup from the outside only. What is inside is learned only by drawing card 03. Remove any "안이 보인다" wording.
4. **"Own mouth" goals.** Add to 공동설정서 §5 ⑥:
   > 카드가 먼저 공개되었더라도, 그 뒤 당신이 직접 인정하면 그 목표는 달성한 것으로 친다.

   Mirror this in engine scoring.
5. **22:55.** In 공동설정서 §1 (md and html):
   - At 10:55 PM, 한규식 tells 오민서 "안에서 대답이 없습니다".
   - At 11:00 PM, 오민서 opens the door.
   - Check that 공동설정서 §3 (한규식) and the gm-script opening agree.
6. **Timetable.** The 공동설정서 §4 Act 1 row adds "1막 끝 일부 휴대폰 기록 공개(`23:59`)".
7. **오민서's book:**
   - After opening the door at 23:00, she hung the lanyard back on the 예비 hook, where she had found it, so as not to disturb anything.
   - She knows the 아이패드 지급 확인서 in her front pocket records how 강 선생 set the passcode.
   - Envelope 3 gets one line: "취소라면 적어도 오늘 아침 기사는 막는다."
8. **윤혜정's book.** Her 23:32 foil-move advice rests on her own fear ("포장지에 붙은 약국 라벨이 마음에 걸린다면"), not on reading suspicion that doesn't exist yet.
9. **박태민's book.** His description of the 22:42 note must match card 47's text.
10. **정다은's goal 1.** Present evidence that the workbook was 강석진's instruction (the proof sheet or the work notebook) as a direct answer when someone, especially 오민서, says it was the TA's doing.
11. **Card 56.** "매일 밤 10시 커피" becomes "매일 밤 10시 심부름". Mirror the change in clues.md.
12. **GM documents.**
    - The drugger timing is stated honestly: "00:05 정황(카드 22·23), 00:36 2차 투표 또는 00:43 확인, 01:08 증명".
    - Engine §9-5: "21은 00:43에 30과 함께 나온다".
    - Engine §8 hint ladder: use the guaranteed sources (36; 33/34; 44/43; room 04 as public knowledge).
    - clues.md: §D-2 becomes 14 cards; replace stale "engine.md v4" and "bible v2 D1–D26" references with the current D58 and v6 (or later).
    - Bible: the Act 2 span follows the gm-script (00:05 start after the midnight event, or state 00:00–00:45 with the event 00:00–00:05; pick one and make every file agree).

## Ownership

- **CARDS** (`단서카드.md`, `clues.md`): A (card 24 and its mirror), 11, and 12 (clues parts).
- **RULES** (`engine.md`, `gm-script.md`, `bible.md` with D59+, `공동설정서.md` and `.html`): A (trigger wording), B (bible §7), 1–6, and 12 (engine and bible parts).
- **CHARACTERS** (`캐릭터북/*.md`, `봉투/*.md`): A (다은's book line), B, 7, 8, 9, 10.
