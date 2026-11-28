# Producer verification — player set

## Global (apply to ALL 7 캐릭터북)
- G1 LAYOUT: Sealed envelopes and extra cards are printed separately, so they must not be in the 캐릭터북 file. Move each into its own file under `final/player/봉투/`:
  - `<한글이름>-1-자정.md`
  - `<한글이름>-2-0045.md`
  - `<한글이름>-3-0125.md`
  - extra cards: `<한글이름>-추가.md`
  Delete the "⛔ 잠깐! 여기서 멈추세요 / 아래부터는 봉인된 봉투의 내용입니다" block.
  Each envelope file opens with only its cover line, e.g. `# 서지우 — 봉인 봉투 1 · 자정 00:00에 여세요`.
- G2 FILE NAMES: rename the 캐릭터북 files to Korean names: `서지우.md`, `윤혜정.md`, `박태민.md`, `최도연.md`, `한규식.md`, `오민서.md`, `정다은.md`. Do it last, after all edits.
- G3 NO PRE-DIGESTED CONCLUSIONS: "자정 전에 생각할 것" and envelope text may give the character's feelings, doubts and questions. They must never state a deduction the character cannot know, or point at what a clue proves.

## Per file
- 한규식
  - l.81 states 22:15 is "the last moment Kang was alive" and that the text "proves" it. Han can't know that. Rewrite as his own fear, e.g. that admitting the 22:15 text puts him in Booth 2, right beside the wall.
  - Envelope 1, l.96: unclear. Meaning: if someone else reveals what #1 means before he confesses, he loses the chance to be the one who came forward first. Rewrite plainly.
- 오민서
  - "자정 전에 생각할 것": delete "(복도 녹화 영상은 … 자정 직후에 확보돼요.)". It leaks the game schedule.
  - Envelope 1: "당신이 … 사이에 누군가 가져다 쓴 거예요" asserts a conclusion. Make it her suspicion as a question: "…내가 계단참에 있던 그 10분이었을까?"
- 정다은
  - "자정 전에 생각할 것": delete "강석진은 … 훨씬 오래전부터 그 방 안에 홀로 쓰러져 있었던 셈이에요". Replace it with her unease that the screen everyone trusted was her button.

## 공동설정서 (writer)
- C1 SPOILER, major: the public intro of 윤혜정 says she takes medicine for 심계항진. That is her private fact, and it points straight at the drug's source. Remove it from the public intro. "약사" stays.
- C2 Use "진행자" everywhere; never "GM". This applies to all player files, including "추가 카드 — GM이 건네면 여세요" → "추가 카드 — 진행자가 건네면 여세요".
- C3 Phone rule:
  - The in-story agreement ("nobody takes another's phone") and the table rule ("some phone records open at fixed times") contradict each other in one bullet. Split them: put the in-story agreement under ③ as story, and state the fixed reveals as a plain table rule ("이 게임에서는 일부 휴대폰 기록이 정해진 시각에 공개돼요").
  - Delete "오늘 밤의 진실을 밝히기 위해" and "사건 해결에 꼭 필요한 단서들". The 01:08 line becomes: "01:08에는 아직 열리지 않은 소지품 봉투와 휴대폰 기록 일부가 공개돼요."
- C4 MISSING rule: 행동 봉투. Every player hands in an identical 행동 봉투 at 23:32 and at 00:00, so nobody can tell who did something secret. Explain it plainly, without saying who has actions.
- C5 MISSING rule: what happens to the email if the tablet is never opened (it sends at 01:30).
- C6 MISSING: what the 최종 추리 용지 asks and how it is scored (reconstruction 0–4 + personal goals 0–2; for personal satisfaction, not ranking). Source: final/gm/engine.md §9. Players need the questions, not the answers.
- C7 Remove the editorial "누군가의 잘못을 폭로하는 것보다 … 중요한 목표가 되기도 해요". Just say each 캐릭터북 has two personal goals worth 1 point each.
- C8 ① must not reference the "⛔ 잠깐!" divider (G1 removes it). Say: 캐릭터북은 지금 읽고, 봉투는 진행자가 말할 때 여세요.

## 캐릭터북 — more
- 서지우
  - Delete "*(끝까지 숨기는 것은 목표가 아니며 아무런 점수도 주지 않아요.)*".
  - Last envelope: delete the "진행자가 … 가장 먼저 자리에서 일어선다고 묘사할 수 있어요" line.
  - "봉인된 진술서 본문" is jargon in every book. Use "진행자에게 대신 읽어 달라고 할 글".
- 윤혜정
  - Delete "*(당신은 게임에서 이기려는 것이 아니에요 …)*".
  - Secret actions:
    - Rewrite "*(포장지에 커피와 필통 흔적이 남아요.)*" and "*(다른 사람들의 번호를 통해 추론될 수는 있어요.)*" as in-story risks ("버린 포장지에는 커피 얼룩이 그대로 묻어 있어요", "다른 사람들이 번호를 맞춰 보면 빈 번호가 드러날 수 있어요").
    - Rewrite "고의적인 보호용 거짓 자백" in plain words ("딸을 지키려고 하는 거짓 자백").
- 박태민
  - Envelope 2 asserts "지우는 지금 누군가를 감싸고 있어요". Make it his doubt: "지우가 뭔가를 숨기고 있어. 누구 때문일까?"
  - Last envelope: delete "당신에게는 별도의 자백 의무가 없어요".
- 최도연
  - Last envelope: delete "태민이는 원하는 대로 답할 거예요" (it is about another player's freedom).
- FORMAT: books use two different templates ("나는 누구인가" vs "당신은 누구인가 (모두가 아는 모습)"). Use one template for all 7.

## 단서카드 (architect)
- K1 Delete the file intro line "각 카드는 … GM이 공개하거나 …". Title only, with no "인쇄본".
- K2 Delete narrator notes that interpret the evidence: card 05 "※ 전화상으로는 … 확정되지 않았다." and card 23 "※ 22:08:14의 소스 전환은 … 직접 클릭되었다." (the log line already says it).
- K3 Card 57 says the 지구대 officers accompanied the ambulance, but card 01 has them at the scene, taping at 23:16. Remove "동행". One officer staying and one leaving is fine, but the card must agree with card 01 and 공동설정서.
- K4 Card 56 is Kang's own memo but reads like a narrator ("엄마를 명단에서 빼고 동생 민준(14)을 지키기 위해 … 따르기로 함"). Write it in Kang's terse voice, e.g. "10/13 서지우 — 엄마 2번인 거 알려 줌. 빼 주는 조건으로 매일 밤 10시 커피."
- K5 Card 22 (CCTV): say who produced the printout in story terms (e.g. "대표원장 앱으로 확보한 영상을 보며 오민서가 정리한 기록"), since a raw CCTV log doesn't come with names.

## STYLE (client instruction, applies to EVERY file in final/player/)
- Narration, descriptions, rules and instructions are written in Korean literary written style, ending in "~다" (해라체 평서문: "~했다", "~이다", "~한다", "~않는다").
- No "~이에요/~해요/~세요" anywhere outside quoted speech.
  - Instructions also take ~다 form ("봉투는 진행자가 말할 때까지 열지 않는다.").
  - Second person stays "당신" ("당신은 22:05에 커피를 들고 로비를 가로질렀다.").
- Quoted speech, text messages and documents keep their own natural register.
- Scope: fix the problems in the player files only. Do not change facts, add content, or touch final/gm/ beyond the card-number mapping.

- Dialogue: every spoken line (quotes, suggested lines, calls, voicemails, texts) stays in natural spoken Korean (구어체). Only narration, descriptions, rules and instructions use ~다.
