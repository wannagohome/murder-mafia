# Voice & Style Guide — "Daechi-dong, 11 PM" (`characters/_style.md`)

Owner: `writer`. Applies to all player-facing prose: player booklets (`characters/<name>.md`), clue card read-text (`clues.md`), GM read-aloud scripts (`gm-script.md`), and the final Korean café edition (`final/*.md`).

---

## 1. Core Tone & Atmosphere

- **Late-Night Daechi-dong Realism:** The setting is the 5th floor of an elite Daechi-dong math academy at 11:20 PM—fluorescent booth lights, soundproof glass, cold espresso, re-mortgaged apartments, and college-admission terror. Keep the prose grounded, contemporary, and culturally specific to ordinary Koreans.
- **Zero Detective Clichés:** Avoid Victorian murder-mystery tropes or melodramatic purple prose. Characters speak and think like real Daechi-dong students, mothers, teachers, managers, and TAs under extreme pressure.
- **Audit-Safe Factual Precision:** Never assert unprovable medical certainty, legal guarantees, or omniscient inner states in objective card text or booklet facts (`audit.md` A01, A05, A07, A21). State concrete sensory observations, timestamps, and physical traces; let the character's subjective belief live explicitly inside their own point of view (*"You assumed the pills would only make him faint,"* *"You saw him motionless on the floor and panicked"*).

---

## 2. Sentence Length & Table Ergonomics

Players read booklets and cards in dim room lighting under a ticking clock while six other players are talking. Prose must be effortless to parse on the first pass:

- **Sentence Length:** Average **12–18 words**. Hard ceiling of **25 words** per sentence.
- **One Beat Per Sentence:** Never pack two timestamps or two separate clues into one subordinate clause. Split them.
- **Concrete Nouns & Active Verbs:** Write *"You slipped the blue lanyard off Hook A"* rather than *"The master-key lanyard was removed from its usual placement by you."*
- **Whitespace First:** No paragraph in a booklet may exceed **4 lines**. Use bulleted beats whenever listing movements, items, or talking points.

---

## 3. Player Booklet Voice (`characters/<name>.md`)

- **Strict Second-Person POV (`"You"`):** Address the player directly (`"You are nineteen, ranked #2 at your high school, and exhausted."`). Filter the character's relationships and justifications through their own emotional lens so the player immediately feels how to inhabit the role.
- **Strict Knowledge Boundary & Zero Solution Leakage (`audit.md` A28/A29):**
  - A booklet may ONLY contain what that specific character saw, heard, did, or believes at 23:20.
  - **NEVER print the 6-digit tablet passcode (`041419`) or any unowned clue solution inside any player booklet.**
  - *Ji-woo* does **not** know who locked Booth #1 or that Kang's Verapamil made her dose fatal.
  - *Hye-jeong* does **not** know Ji-woo only intended to make Kang faint, nor that locking the door and tablet trapped Ji-woo outside.
  - **Sealed Act Gates:** Players read **only Sections 1–6 and the Act 1 Prompt** at setup (`23:20`). Act 2 prompts, Conditional Cards (e.g., Card 2b), Act 3 prompts, and Sealed Finale Cards must be gated behind explicit **`[STOP — DO NOT READ UNTIL ACT 2 / ACT 3 / 01:25 FINALE]`** dividers and phrased as character-perspective inferences/questions rather than omniscient spoilers.
- **Standard Booklet Template (8 Sections, in order):**
  1. **Cover Banner & Public Intro** *(What everyone at the table already knows about you—read aloud in Act 1 intros)*
  2. **Who You Really Are (Private Backstory)** *(2–3 short paragraphs: what brought you to tonight's breaking point)*
  3. **Your Night: Minute-by-Minute (`21:00–23:20`)** *(Left-aligned bold timestamps; every movement, observation, and item touched)*
  4. **What You Hide & How to Lie** *(Skimmable table pairing `[THE TRUTH]`, `[YOUR COVER STORY]`, and `[WHEN TO FOLD / PIVOT]`)*
  5. **The Other Six in the Room** *(One crisp, opinionated bullet per person: who they are to you and how to treat them tonight)*
  6. **Your Goals & Personal Score (0–2 pts)** *(Checkboxes `[ ]` with concrete, achievable table actions—never dependent on blocking truth)*
  7. **Act-by-Act Play Guide (`Act 1`, `Act 2`, `Act 3`)** *(Bullet prompts telling the player what to push, what to guard, and how to react as secrets break open)*
  8. **Special Mechanics / Sealed Finale Card** *(For culprit/accomplice secret actions, plus the sealed confession text read in the 01:25 finale)*

---

## 4. Making Secrets & Timelines Easy to Skim Mid-Play

When challenged across the table (*"Where were you at 22:32?"*), a player has **3 seconds** to find their answer in their booklet:

1. **Bold Every Anchor:** Always bold **timestamps (`22:12`)**, **locations (`Booth #1`, `Counseling Room 04`)**, **people (`Park Tae-min`)**, and **evidence items (`engraved mechanical pencil`, `Lot #P-409 foil`)**.
2. **Side-by-Side Lie Callouts:** Never bury a lie inside a long narrative paragraph. Present every secret in a quick-reference block:
   - **Secret:** What actually happened.
   - **Alibi / Lie (Act 1):** The exact sentence you can say out loud right now.
   - **If Cornered by Evidence (Act 2–3):** What partial truth you concede so you don't stall the table.
3. **Distinct Character Registers (Dialogue Cues):** Give each character 2–3 ready-to-speak italicized sample lines (`"..."`) so shy or first-time players can drop straight into voice.

---

## 5. Clue Card Text Style (`clues.md`)

Every clue card's **"Text as the player reads it"** field must be ready to print on a physical A6/poker card:

- **Length:** **2–4 lines (35–75 words max)**. Readable in 5 seconds when passed around the table.
- **3-Part Card Structure:**
  1. **Header Line:** **`[ID · Artifact Name — Location / Source]`**
  2. **Verbatim / Sensory Body:** Exact text of a message, receipt, or log inside a blockquote/monospace block, or a crisp physical description of the object.
  3. **Observable Note:** One clean sentence highlighting the physical detail or comparison anchor (e.g., *The cap on Hook B's red whiteboard marker is loose, with fresh red ink smeared across the hook tip*)—never telling players the final deduction.

---

## 6. GM Read-Aloud Script Style (`gm-script.md`)

- **Spoken Cadence:** Written for the ear. Short clauses, clear breaths, zero nested parentheses.
- **Cold Open & Act Transitions:** 20–35 seconds each. Ground the players in the room clock (`23:20`, `00:00`, `00:45`, `01:25`) and the glowing countdown on Kang's locked class tablet.
- **Procedural Clarity:** Vote prompts, bag openings, and early-112 / early-PIN branches must sound calm, natural, and unambiguous so players never feel railroaded.

---

## 7. Final Korean Edition Standards (`final/*.md`)

After `showrunner` posts `FINAL`, all deliverables are adapted into natural, publication-ready Korean in `final/*.md`:

- **Real Korean Murder-Mystery Café Register:** Must read like an authentic commercial box set from a Seoul crime-scene café (*대치동 심야 자습실의 공기감이 살아 있는 자연스러운 한국어*), with zero English translation stiffness.
- **Terminology Consistency:**
  - *VIP Study Booth 1* → **VIP 자습 부스 1번**
  - *Counseling Room 04* → **상담실 04호**
  - *Hallway Monitor / Cam-Study Stream* → **복도 모니터 / 원장 직강 캠스터디 송출 화면 (`[녹화본 재생]`)**
  - *Class Tablet* → **수업용 태블릿 (아이패드)**
  - *Master-Key Lanyard (Hook A / Hook B)* → **5층 마스터키 목줄 (A 고리 / B 고리)**
- **Character Speech Levels in Quotes & Memos:**
  - *Ji-woo & Tae-min (19, high-school seniors):* Realistic 10대 입시생 register (반말 to each other, sharp/guarded 존댓말 to adults, raw shorthand in phone notes).
  - *Hye-jeong & Do-yeon (40s Daechi mothers):* Poised, high-tension 강남 학부모 존댓말 that turns sharp under pressure.
  - *Han Gyu-sik (58, veteran teacher):* Rigid, anxious 교무부장 tone (`~입니다만`, `교직 생활 30년...`).
  - *Oh Min-seo (34, manager) & Jung Da-eun (27, TA):* Crisp hagwon-staff register—Min-seo authoritative and damage-controlling; Da-eun tired, practical, and defensive.
