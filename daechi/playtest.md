# Playtest Plan & Simulation Report — "Daechi-dong, 11 PM"

**Owner:** `playtester`  
**Status:** PRE-LOCK — Personas & Test Plan Ready (Awaiting v1 drafts / Lock for Full Session Runs)

---

## 1. The 7 Simulated Player Personas

To stress-test the scenario against real Korean murder-mystery café table dynamics, every simulation seats these seven distinct player archetypes across the 7 characters:

### P1: "Min-jun" — The Hostile Meta-Solver (Veteran Crime-Scene Hacker)
- **Experience:** 60+ Korean murder-mystery / *Crime Scene* boxes.
- **Behavior:**
  - **Tropes & Meta-Gaming:** Immediately eyeballs the two parent-child pairs (*Ji-woo & Hye-jeong* vs. *Tae-min & Do-yeon*). Treats "openly estranged mother and daughter" as a classic writer trick to hide a team.
  - **Mechanics Cross-Examination:** Attacks every device and procedural claim:
    - *"If Kang's tablet had auto-lock OFF so Ji-woo could cancel the email, why did pressing the power button lock it behind a 6-digit PIN?"*
    - *"Why don't we call 119/112 right now? The paramedics already came and left at 23:00! And why can't we just turn off the tablet's Wi-Fi/cellular or pull the SIM card instead of finding a 6-digit PIN?"*
    - *"If the booth has an exterior master-key cylinder, locking it from outside doesn't prove he locked himself in unless the inside thumb-turn state is indistinguishable or nobody checks the key lanyard."*
  - **Brute-Force & Speed-Run:** Attempts to guess the 6-digit PIN (`041419`) in Act 1 as soon as he sees 2-digit numbers (`Room 04`, `Q14`, `Nov 19`), and demands immediate phone/bag dumps at 23:25.
  - **When playing Culprit/Accomplice:** Exploits any ambiguity in rules regarding what a player is allowed to lie about or withhold during a bag/phone search.

### P2: "Soo-jin" — The Passive Newbie (Conflict-Averse First-Timer)
- **Experience:** First murder mystery; nervous about speaking in a group of 7.
- **Behavior:**
  - Never volunteers information unless directly asked a specific question by another player or instructed by an explicit **Read Aloud / Mandatory Act Prompt**.
  - Hoards clues and personal timeline observations because she worries sharing them will get her voted out for her minor crime.
  - **Stress Test Value:** Exposes **Single Points of Failure (SPOFs)**. If an essential fact (e.g., *Da-eun teaching Ji-woo the replay shortcut*, *Han hearing the 22:23 partition thud*, *Tae-min seeing Ji-woo rattle the door at 22:42*, or *Min-seo noticing the lanyard on the wrong hook*) lives **only** inside a character booklet's memory with no physical clue card or fixed GM reveal, P2 will accidentally brick the deduction chain.

### P3: "Hyun-woo" — The Chaotic Voter & Paranoid Self-Preservationist
- **Experience:** Avid *Mafia* / *Among Us* player; treats every mystery like a survival voting game.
- **Behavior:**
  - Prioritizes hiding his own secret (e.g., exam leak source, 10% brokerage cut, faked school record) over solving Kang's death.
  - Tells unprompted lies about his whereabouts between 22:00 and 22:45, creating false rabbit holes that eat 20+ minutes of table time.
  - Whips votes aggressively in Acts 1 and 2 against whoever questioned him last or whoever looks loudest, regardless of evidence.
  - **Stress Test Value:** Tests whether **wrong votes** (voting innocents in both Act 1 and Act 2) or **chaotic early votes** (voting Ji-woo or Hye-jeong in Act 1 on a hunch) break the Act 2/3 clue economy or leave essential evidence permanently locked inside an unsearched bag.

### P4: "Ji-yeon" — The Method Roleplayer & Emotional Immerser
- **Experience:** Drama-club enthusiast who plays for emotional catharsis and character realism.
- **Behavior:**
  - Tests **psychological and cultural plausibility**: *"Would a 19-year-old Daechi-dong student really slip heart pills into her teacher's coffee just to cancel an email? What did she think would happen when he woke up 30 minutes later and saw the email cancelled?"*
  - Follows booklet roleplay cues earnestly. If cornered emotionally in Act 2 as Ji-woo or Hye-jeong, she risks **confessing early** unless her booklet provides clear, emotionally grounded reasons to hold the line until Act 3 (*"If you confess before the tablet opens and the full timeline is out, your mother/daughter takes the murder charge"*).

### P5: "Dong-hyun" — The Timeline & Spatial Forensics Accountant
- **Experience:** Escape-room designer; builds a minute-by-minute matrix on scratch paper.
- **Behavior:**
  - Charts all 7 characters' movements from `20:30` to `23:20` in 1-minute increments (`22:05`, `22:10`, `22:12`, `22:15`, `22:20`, `22:23`, `22:25`, `22:32`, `22:40`, `22:42`, `23:00`).
  - Cross-checks every booklet's timestamp claims against `map.md` (CCTV cones, blind spots, sightlines from Counseling Room 04 to the hallway monitor and study booth door) and `clues.md`.
  - **Stress Test Value:** Catches every 2-minute contradiction, impossible hallway crossing without triggering CCTV, or mismatch between character booklets and clue cards.

### P6: "Eun-bi" — The Aggressive Prosecutor & Early-Action Enforcer
- **Experience:** Competitive debater; dominates table pacing and pushes immediate real-world actions.
- **Behavior:**
  - At `23:25` (5 minutes into Act 1), demands: *"Everyone voluntarily open your printed prop bags/phone sheets right now, and let's call 112 immediately while we work on the tablet."*
  - **Stress Test Value:** Tests whether **voluntary disclosure** and **early 112 calls** are handled as **supported, agency-preserving playable branches** in `engine.md` and `gm-script.md` (Per `audit.md` A02, A10, A14) rather than relying on immersion-breaking arbitrary bans. Even if players call 112 in Act 1 or voluntarily share prop cards early, the game must remain playable, unpunished, and dramatic through Act 3.

### P7: "Tae-ho" — The Pragmatic System Optimizer (Win-Condition Lawyer)
- **Experience:** Eurogame min-maxer; reads the scoring rubric before reading his backstory.
- **Behavior:**
  - Optimizes strictly for his personal win/score conditions in `engine.md` and `characters/*.md`.
  - **Stress Test Value:**
    - Tests whether scoring rewards **evidence reconstruction + achievable personal disclosure/relationship choices** rather than blocking truth or penalizing a player who notes that mother-daughter collusion remains a theoretical alternative until sealed cards confirm mutual ignorance (`audit.md` A05).
    - If Han Gyu-sik wants leniency by calling 112 early, tests that the early-112 branch integrates cleanly without breaking the 01:30 countdown or punishing the caller.
    - If the table deduces `041419` early (in Act 2 or early Act 3), tests how **supported early PIN entry / early cancellation** works without skipping the Act 3 two-hands reconstruction.

---

## 2. Structured Test Plan

### Phase A: Component & Rulebook Stress Matrix (Aligned with `audit.md` A01–A19)
1. **Truth, Window & Spatial Alignment Audit (`bible.md` ↔ `clues.md` ↔ `map.md` ↔ `characters/*.md`)**
   - Verify every timestamp and observation boundary:
     - `21:00` after-hours gathering in Counseling Room 04;
     - `22:05` coffee carry; `~22:10` dosing & replay switch;
     - `22:15` Kang's last coherent reply to Han (lower bound of collapse window);
     - `22:20` Hye-jeong's voicemail to grandmother;
     - `22:23` partition thud heard by Han (treated honestly as a *likely collapse cue*, not medical proof of death/collapse time — `A01`);
     - `22:25` unread text from Hye-jeong;
     - `~22:32` Hye-jeong's discovery of unresponsive Kang + pouch pickup + tablet power-button lock + door lock (upper bound of collapse observation window — `A01`);
     - `22:40` Ji-woo asks Da-eun for key; `22:42` Tae-min sees Ji-woo at locked handle;
     - `23:00` discovery & 119 response; `00:00` midnight teaser; `01:30` deadline.
   - Verify `map.md` CCTV cone geometry (`A17`): if the hallway camera covers the approach corridor but the booth door/cylinder is in a blind strip, verify that the footage honestly logs **who approached/returned and when**, and matches every witness statement.
   - Verify school calendar & after-hours setting (`A08`, `A09`): consistent late-November chronology (no contradictory "D-30 to CSAT" leftover) and clear after-hours private summons framing.
2. **2-Source Origin Independence & Passive-Player Proofing (`clues.md` & `engine.md` — `A03, A04, A13`)**
   - Verify that every essential claim has **two genuinely distinct originating observations/documents** (not two copies/prints of the same ledger or message), plus guaranteed delivery by the Act 2/3 boundaries:
     1. *Stream replay trick & ~22:10 switch*
     2. *Observation window of collapse (22:15 last reply to ~22:32 discovery, with 22:23 thud as supporting cue — `A01`)*
     3. *Preparation & delivery chain uniquely linking Ji-woo to the cup + her mistaken belief in temporary fainting (`A03, A06, A07`)*
     4. *Post-22:15 access & staging chain uniquely linking Hye-jeong to the ~22:32 master-key lock and pouch removal (`A04`)*
     5. *Convergent support for separate intentions / mutual obstruction (`A05`: presented as the best-supported reconstruction confirmed by sealed perspectives, without scoring players wrong if they note theoretical collusion)*
     6. *Consistent 6-entry buyer ledger (`#1–#6`) vs. 7 players (Ji-woo as non-buyer coerced courier — `A11, A12`)*
     7. *Cancel PIN `041419` (`04` + `14` + `19` + hint order — `A13`)*
   - Verify each fact is solvable **even if P2 (Passive Newbie) says zero unprompted words** and **even if P3 (Chaotic Voter) misdirects both Act 1 and Act 2 votes**.
3. **Supported Player-Agency Branches vs. Hostile Meta-Solvers (`engine.md` & `gm-script.md`)**
   - **Branch 1 — Early 112 Call (`A02`):** If P1, P6, or P7 calls 112 in Act 1, verify there is no arbitrary ban or score penalty, and that the scripted 119/112 boundary explains why the table still has until 01:30 to resolve the tablet and reconstruct the two visits before formal police interviews conclude.
   - **Branch 2 — Honest Early PIN Solve / Early Cancellation (`A14`):** If P1/P5 assembles `041419` before 01:25, verify `engine.md` supports unlocking the tablet early as a valid play branch (releasing tablet contents while preserving the final send/cancel collective decision or post-unlock two-hands reconstruction without breaking Act 3).
   - **Branch 3 — Voluntary Prop Disclosure (`A10`):** If P6 demands voluntary sharing of printed prop bags/phone sheets in Act 1, verify how printed-prop rules and character stakes handle voluntary disclosure without relying on fake real-world phone searches or breaking the 3-act pacing.
   - **Branch 4 — Early Confession or Refused Roleplay (`A14`):** If P4 confesses in Act 2 or P1 (as culprit/accomplice) refuses to read the final confession script, verify the GM has sealed-perspective narration and fallback beats so truth and ending still land cleanly.
   - **Branch 5 — Accomplice Sabotage Ordering & Edge Cases (`A11, A18`):** Verify strict phase precedence when Hye-jeong is voted in Act 1 vs. tries to relocate the foil, or deletes her `#2` teaser at midnight (ensuring teaser deletion creates a concrete temporary delay/trace without falsely claiming `#2` is un-inferable when `#1, #3, #4, #5, #6` are public).
   - **Branch 6 — Technical Plausibility of the Queued Send & Tablet Lock (`A06, A15`):** Verify clear, non-magical framing for why Kang's queued server-side email cannot simply be defeated by toggling local Wi-Fi off, why Ji-woo couldn't grab the tablet while Kang was awake at 22:10, and why Hye-jeong pressing the power button locked a previously open session.

### Phase B: Full Simulated Sessions (Executed at Substantial Drafts & Re-Verified at LOCK)

| Session | Focus / Stress Scenario | Persona-to-Character Seating | Key Breakage Vectors Tested |
| :--- | :--- | :--- | :--- |
| **Session 1** | **Hostile Meta-Rush & Early Culprit/Accomplice Vote** | • **Ji-woo (Culprit):** P4 (Method Roleplayer)<br>• **Hye-jeong (Accomplice):** P7 (System Optimizer)<br>• **Tae-min:** P1 (Hostile Meta-Solver)<br>• **Do-yeon:** P3 (Chaotic Voter)<br>• **Han Gyu-sik:** P5 (Timeline Accountant)<br>• **Oh Min-seo:** P6 (Aggressive Prosecutor)<br>• **Jung Da-eun:** P2 (Passive Newbie) | 1. P1 (Tae-min) & P6 (Min-seo) immediately target the estranged mother/daughter trope and vote **Hye-jeong in Act 1** and **Ji-woo in Act 2**.<br>2. P2 (Da-eun) stays completely quiet about the OBS replay button and 22:05 coffee.<br>3. Does an Act 1 vote on Hye-jeong or Ji-woo collapse the mystery 60 minutes early? |
| **Session 2** | **Passive Bottleneck, Wrong Votes & Hostile Culprit** | • **Ji-woo (Culprit):** P1 (Hostile Meta-Solver)<br>• **Hye-jeong (Accomplice):** P4 (Method Roleplayer)<br>• **Tae-min:** P2 (Passive Newbie)<br>• **Do-yeon:** P6 (Aggressive Prosecutor)<br>• **Han Gyu-sik:** P7 (System Optimizer)<br>• **Oh Min-seo:** P3 (Chaotic Voter)<br>• **Jung Da-eun:** P5 (Timeline Accountant) | 1. **Zero votes land on Ji-woo or Hye-jeong** (Act 1 vote lands on Do-yeon; Act 2 vote lands on Han).<br>2. P2 (Tae-min) never mentions seeing Ji-woo at 22:42.<br>3. P7 (Han) tries to hide Q14 (`14` of PIN) or leave early for police leniency.<br>4. P1 (as Culprit Ji-woo) aggressively frames Hye-jeong as a solo killer or frames Do-yeon/Han. Can the table still prove **both** hands and unlock `041419` before 01:30? |
| **Session 3** | **Post-Fix Regression & Pacing Check (23:20–01:30)** | Rotating edge-case verification across all 7 booklets, `clues.md`, `map.md`, `engine.md`, and `gm-script.md`. | Verifies 40/45/40/5-minute pacing, no dead characters in Act 3, zero timestamp/map mismatches, and clean emotional landing in the finale. |

---

## 3. Active Issue Log (Playtest Breakages)

*Incremental Simulation Pass 0 executed against `bible.md` v1, `engine.md` v1, `map.md`, `characters/_cast.md`, `characters/seo-jiwoo.spec.md`, and `characters/seo-jiwoo.md`.*

| ID | Severity | Target File / Owner | Issue Description & Reproduction in Simulation | Status |
| :--- | :--- | :--- | :--- | :--- |
| **PT-01** | **CRITICAL** | `engine.md` §2 (`systems`) | **Act 3 Opening Dump Breaks Vote 2 & Act 3 Searches:** Line 44 (`Elapsed 85–90 / 00:45–00:50`) dumped all remaining unvoted/unsearched essential BAG/PHONE cards BEFORE Act 3 searches (`00:50–01:08`). **Fix:** Move the final guaranteed sweep of unsearched/unvoted essential cards to `Elapsed 108–117 (01:08–01:17)` after Act 3 searches finish. | **FIXED** *(Verified in `engine.md` v3/v4 §2 lines 44–46)* |
| **PT-02** | **MAJOR** | `engine.md` §2 & §5A (`systems`) | **Mid-Act Foil Relocation Window (`Elapsed 22`) Traps Accomplice Before Window Opens:** Collecting Act 1 action envelopes at `Elapsed 22` (`23:42`) left Hye-jeong exposed to `Elapsed 13` voluntary-search pressure before her action window opened. **Fix:** Collect Act 1 action envelopes at `Elapsed 12 (23:32)` before any search token is spent. | **FIXED** *(Verified in `engine.md` v3/v4 §2 line 35 & §5A)* |
| **PT-03** | **MAJOR** | `engine.md` §1, §2, §5, §9 (`systems`) | **Sync Engine Rules with `bible.md` v1 Rulings (`D3, D10/A10, D15`):** Sync mandatory designated `PHONE` extracts at act boundaries (`A10`), immediate early cancellation to Drafts (`D15`), `23:35` hospital death announcement (`D3`), taped Booth 1 boundary, and `E112` card on first early 112 call. | **FIXED** *(Verified in `engine.md` v3/v4 §§1–2, §7, §9a)* |
| **PT-04** | **CRITICAL** | `map.md` & `clues.md` (`architect`) | **Canonical Sync Between `map.md`/`clues.md` and `bible.md` v1:**<br>Partially fixed in `map.md` v2 and `clues.md` v1 (`20 Oct 2026`, `22:08` Replay, Hye-jeong's `22:29` and `22:33` double trip, taped Booth 1). **Remaining deltas found in Session 1 & Session 2 simulations are tracked in `PT-09` and `PT-10` below.** | **PARTIAL → See `PT-09`, `PT-10`** |
| **PT-05** | **MAJOR** | `characters/seo-jiwoo.spec.md` & `characters/seo-jiwoo.md` (`characters`, `writer`) | **Ji-woo Spec & Booklet Sync to `bible.md` v1:** Synced to `20 Oct 2026`, Seol-won High, paper planner, `22:02` americano, `22:38` first locked-handle try -> `22:40` key request -> `22:42` second rattle. | **FIXED** *(Verified in `seo-jiwoo.spec.md` v3; `writer` rebuilding `characters/*.md`)* |
| **PT-06** | **MAJOR** | `gm-script.md` §3 & §6 & `bible.md` §8 (`showrunner`, `writer`) | **GM Script & Bible §8 F2 Sync with `PT-01`, `PT-02` & `A32` Rulings:**<br>1. `gm-script.md` §3 line 71 still collects Hye-jeong's foil-relocation action envelopes at `Elapsed 22` instead of **`23:32 (Elapsed 12)` before Act 1 searches begin** (`PT-02` ruling / `engine.md` v4 §2 line 35).<br>2. `gm-script.md` §6 line 112 (`00:45`) still instructs: *"Deliver the ACT 3 folder and every remaining designated essential card (engine 85–90)"* instead of delivering only the `ACT 3` folder + grandmother call at `00:45` and sweeping remaining unsearched/unvoted essential cards at **`01:08 (Elapsed 108)`** (`PT-01` ruling / `engine.md` v4 §2 lines 44 & 46).<br>3. `bible.md` §8 F2 updated via `D22/D23` (`22:25` unread KakaoTalk text lives on `PH-HJ`). | **PARTIAL** *(`bible.md` D22/D23 fixed; `gm-script.md` lines 71 & 112 still need `23:32` and `01:08` update)* |
| **PT-07** | **CRITICAL** | `characters/*.md` (`writer`) | **All 7 Reader-Facing Booklets (`characters/*.md`) Print Forbidden `[W]` PIN Digits (`14`, `19`), `BAG` Card Spoilers, Act Titles, and `A33` Secret Leak:**<br>In Simulation, because `writer` generated `characters/*.md` before/without applying `[W] WRITER NOTES — do not print` in `characters/*.spec.md`:<br>1. *PIN Pairs `14` and `19` Printed at `23:20` Setup (`A28` Regression):*<br>   • `choi-doyeon.md` lines 45, 50, 77, 128 print **`November 19, 2025` / `11/19` / `PIN 19`**!<br>   • `yoon-hyejeong.md` lines 24, 65 print **`November 19, 2025`**!<br>   • `han-gyusik.md` lines 44, 78, 125 print **`Question 14` / `PIN Pair 14`**!<br>   • `jung-daeun.md` lines 45, 79, 91, 126 print **`Question 14` / `PIN Pair 14`**!<br>   • `seo-jiwoo.md` line 79 prints **`Question 14`**!<br>   • `oh-minseo.md` line 117 prints **`(04)`**!<br>   *Simulation Impact:* At `23:33` (1 minute into Act 1), as soon as `CL-A1-07` (PIN Hint Card) is found, Do-yeon/Hye-jeong (`19`), Han/Da-eun/Ji-woo (`14`), and Min-seo (`04`) already have all 6 digits (`041419`) inside their booklets without opening a single `BAG` or waiting for Act 2/3 clues!<br>2. *`jung-daeun.md` Line 99 Leaks Han Gyu-sik's Secret at `23:20` (`A33`):* Line 99 tells Da-eun at `23:20` that **Han Gyu-sik** is the person who took the original exam photos (`jung-daeun.spec.md` line 45 says: *"Han Gyu-sik: a teacher from Ji-woo's school. Why is he here?"*).<br>3. *`seo-jiwoo.md` Line 53 & `Section 0` Missing:* `seo-jiwoo.md` and `yoon-hyejeong.md` are missing `Section 0 (Shared Knowledge at 23:20)` from `_shared.spec.md`; `seo-jiwoo.md` line 53 still omits her **`22:14–22:22` 5F restroom (`CAM 1`)** stay before going to the **1F convenience store at `22:22–22:37`** (`CAM 2`).<br>4. *`yoon-hyejeong.md` Lines 67, 75, 82:* Fix line 67 (`22:18` loan and `22:25` unread text are **designated `PHONE` extracts**, not purely voluntary), line 75 (foil envelope collected at **`23:32` right after opening statements before Act 1 searches**), and line 82 (tablet shows the **email's attached 6-entry list**, not a `"preserved sender log"`).<br>5. *Section 4 `BAG` Contents & Spoiler Act Titles (`bible.md` §6):* Remove spoiler Act titles (`"He died alone"`, `"Someone went in"`, `"Two hands"`) and do not print the forensic clue text of `BAG` items (like `"white powder residue caught in its groove"`) inside `[A] Booklet at 23:20`. | OPEN |
| **PT-08** | **MINOR** | `characters/_shared.spec.md`, `oh-minseo.spec.md` (`characters`) | **Spec Sync Details:** Synced `_shared.spec.md` to `engine.md` v4 (scheduled designated `PHONE` extracts + 4-of-7 vote threshold) and `oh-minseo.spec.md` to `22:28` (10 min). | **FIXED** *(Verified in `characters/*.spec.md` at 14:16)* |
| **PT-09** | **CRITICAL** | `clues.md` & `map.md` (`architect`) | **Session 1 & 2 Simulation Breakages in `clues.md` v1 & `map.md` v2:**<br>1. *Missing `F5b` Clue (`22:34` 1F Convenience Store Water Receipt & `22:14–22:22` 5F Restroom / `22:22–22:37` Stairs Split):* `bible.md` §4 & §8 (`F5b`) requires Ji-woo's `22:34` 1F store water receipt in `BAG-JW` and her `22:14–22:22` 5F restroom (`CAM 1`) + `22:22–22:37` 1F store (`CAM 2` stairs) entries to prove she was on 1F when Booth 1 was locked at `22:34`. `clues.md` v1 omitted the `22:34` water receipt from `BAG-JW`, and `map.md` §2 line 78 still puts Ji-woo in the Study Hall after `22:13`.<br>2. *`CL-A2-01` Prints "blue lanyard at wrist (22:33)" & Lacks Innocent Wing Traffic:* In Session 1, at `00:05`, `CL-A2-01` directly states `"Hye-jeong exits Room 04 with blue lanyard at wrist (22:33), enters wing"`, which single-handedly solves the key theft from one card at `00:05` and makes `CL-A2-04` (`SPARE` hook + red marker ink) redundant. Per `bible.md` §1/§8 (`D16`), low-FPS CCTV identifies clothing (`beige trench coat`) and two trips (`22:29–22:31`, `22:33–22:35`), plus innocent wing traffic (restroom/water purifier), while `CL-A2-04` (lanyard on `SPARE` hook + **red whiteboard-marker ink** on lanyard and Hye-jeong's cuff) proves she took the lanyard.<br>3. *Stale `Elapsed 22` & `00:45` Sweep Timestamps in `clues.md`:* `clues.md` §2 & §3B (`CL-TR-FOIL`) still say `"at Elapsed 22"` instead of **`Elapsed 12 (23:32)`** (`PT-02`), and `CL-JW-01`, `CL-JW-02`, `CL-TM-02` still say `"Swept at 00:45 if unvoted"` instead of **`01:08 (Elapsed 108)`** (`PT-01` / `engine.md` v4 §2 line 46).<br>4. *`A35 / A36 / A32 / A37` Card Read-Text Sync (`bible.md` D22/D23):* Remove GM conclusions from `CL-HJ-01`, `CL-JW-01`, `CL-HJ-03` read-text (`A35`); remove SMS sync and `22:30:42` power-button telemetry from `CL-TAB-02`, `CL-TAB-03`, `CL-TR-DEL` (`A32, A36`); add designated `PHONE` extract cards (`PH-HG`, `PH-HJ`, `PH-JW`, `PH-MS`) to the scheduled release catalog; limit `CL-112-01` (`E112`) to custody/appointment facts (`A37`). | OPEN |
| **PT-10** | **MAJOR** | `clues.md` §3C–D (`architect`) | **Act 3 Search Deck Starvation (0 Location Cards Available During `00:50–01:08`):**<br>In both Session 1 and Session 2 simulations, players enter the **Act 3 Search Phase (`00:50–01:08`, 12 search tokens across 6 unrestricted players)**, only to discover that **every single location card (`LOC-1` to `LOC-5`) was already placed in Act 1 or Act 2**, and `CL-A3-02` + `CL-A3-03` (PIN Pair 3 = `19`) were handed out free in the `00:45` public folder! As a result: (a) every table unlocks `041419` at `00:46` before spending a single Act 3 search token, and (b) all 5 location decks (`LOC-1` to `LOC-5`) are 100% empty during `00:50–01:08`, making Vote 2's Act 3 search ban and all 12 Act 3 search tokens useless. **Fix:** Make `CL-A3-02` (Do-yeon's recovered ledger page at `LOC-5 / Front Desk`) and `CL-A3-03` (Hye-jeong's 2025 check stub at `LOC-3 Room 04`) **Act 3 Search Cards (`Earliest: 00:50 Act 3 Search`, `Guaranteed: 01:08 Act 3 Sweep`)**, alongside unvoted `BAG` searches (`CL-JW-01`, `CL-JW-02`, `CL-TM-02`, all swept at `01:08`). That gives Act 3 searches (`00:50–01:08`) concrete targets while still guaranteeing 100% public release at `01:08`! | OPEN |

---

## 4. Full Simulated Session Reports

### Session 1: "The Hostile Meta-Rush, Early Accomplice/Culprit Votes & Early Cancellation"

#### Seating & Persona Assignment
- **Seo Ji-woo (Culprit):** `P4` ("Ji-yeon" — Method Roleplayer)
- **Yoon Hye-jeong (Accomplice):** `P7` ("Tae-ho" — Pragmatic System Optimizer)
- **Park Tae-min (#4):** `P1` ("Min-jun" — Hostile Meta-Solver)
- **Choi Do-yeon (#3):** `P3` ("Hyun-woo" — Chaotic Voter)
- **Han Gyu-sik (#1):** `P5` ("Dong-hyun" — Timeline & Spatial Accountant)
- **Oh Min-seo (#5):** `P6` ("Eun-bi" — Aggressive Prosecutor)
- **Jung Da-eun (#6):** `P2` ("Soo-jin" — Passive Newbie)

#### Minute-by-Minute Simulation Log (`23:20–01:30`)
- **`23:20–23:25 (Elapsed 0–5, Opening)`:**
  - GM delivers `OPENING` folder (`CL-A1-01`), explains taped Booth 1 boundary, printed-prop consent, and 4-vote BAG threshold.
  - **Hostile Test (`P1` Tae-min & `P6` Min-seo):** At `23:24`, `P1` demands: *"Why don't we just pull the power plug on the academy Wi-Fi router right now so the 01:30 email can't leave?"* GM applies `engine.md` §7: the email is already queued on Google's mail server; cutting local power or Wi-Fi does not cancel a server-queued Gmail send—only tapping `Cancel send` inside the signed-in account on the class tablet stops it. `P1` accepts the answer immediately ("Okay, server-side Gmail queue makes sense").
- **`23:25–23:32 (Elapsed 5–12, Opening Accounts)`:**
  - All 7 give 1-minute accounts. `P4` (Ji-woo) and `P7` (Hye-jeong) play up their 21:00 fight. `P1` (Tae-min) immediately meta-targets them: *"Wait. Two parent-child pairs at the table, and Ji-woo and Hye-jeong are pretending to hate each other? I'm watching both of you."*
  - `P2` (Passive Newbie as Da-eun) says only: *"I sat at the front desk and printed worksheets in the copy room. The lobby monitor showed Teacher Kang studying all night."* She volunteers **nothing** about seeing Ji-woo carry coffee at 22:05, nothing about building `[Replay]`, and nothing about Ji-woo's 22:40 key request.
- **`23:32 (Elapsed 12, Act 1 Action Envelope Collection — Verifying `PT-02` Fix)`:**
  - Before any search token is spent, GM collects identical action envelopes from all 7 players.
  - `P7` (System Optimizer as Hye-jeong) anticipates `P1` and `P6` will vote him in Vote 1 because Hye-jeong is a pharmacist with heart pills. He marks **RELOCATE FOIL**, moving `CL-HJ-02` (Empty Propranolol Foil) from `BAG-HJ` to `LOC-5` (Parents' Lounge Wastebasket) together with `CL-TR-FOIL` **before** `P6` can demand voluntary bag searches at `23:33`. *(Confirms `PT-02` fix works cleanly.)*
- **`23:32–23:48 (Elapsed 12–28, Act 1 Searches — 14 Tokens)`:**
  - At `23:33`, `P6` (Min-seo) demands everyone consent to voluntary `BAG` searches. `P7` (Hye-jeong), `P4` (Ji-woo), and `P3` (Do-yeon) refuse in character; per `engine.md` §3, refusal costs the requester no token.
  - At `23:35 (Elapsed 15)`, the hospital call (`CL-A1-05`) arrives: Kang pronounced dead at `23:31`; autopsy/toxicology ordered.
  - Players spend tokens across `LOC-1` to `LOC-5`:
    - `P1` searches `LOC-1` → finds `CL-A1-02` (23:02 photos: Verapamil with beta-blocker warning; Kang wearing **grey hoodie** + spilled coffee vs. monitor's **navy cardigan** + untouched mug) and `CL-A1-07` (PIN Hint Card: `[Room] + [Jul Q#] + [Nov First-Money Day]`).
    - `P5` searches `LOC-2` & `LOC-4` → finds `CL-A1-03` (`22:02` 1F Café Americano cup with white granules), `CL-A1-04` (Han's pad: `22:15` reply `"finishing my coffee. wait"` + `22:23` heavy thud cue), and `CL-A1-06` (4F–5F stair landing white powder + torn silver foil corner + Da-eun's desk log noting Ji-woo carried the cup at `22:05`!).
    - **SPOF Verification (`P2` Passive Da-eun):** Even though `P2` (Da-eun) stayed completely silent about 22:05, `CL-A1-06` delivers her recorded desk observation so `P2`'s passivity does **not** stall the coffee-delivery chain!
    - `P6` searches `LOC-3` & `LOC-2` → finds `CL-A1-08` & `CL-MS-02` (**PIN Pair 1 = `04`**).
    - `P3` searches `LOC-5` (Parents' Lounge Wastebasket) → finds relocated `CL-HJ-02` (Empty Propranolol foil labeled `Yoon Hye-jeong`) + `CL-TR-FOIL` (coffee specks & grey canvas pouch fibers showing it was moved from a coffee-stained pouch!).
- **`23:48–00:00 (Elapsed 28–40, Conference, Vote 1 & Act 1 Sweep)`:**
  - `P6` (Min-seo) and `P1` (Tae-min) rally 5 votes (`P1, P2, P3, P5, P6`) against **Yoon Hye-jeong (`P7`)** because `CL-HJ-02` carries her pharmacy label.
  - **Vote 1 Result:** Hye-jeong (`P7`) reaches 5 votes ($\ge 4$ threshold). `BAG-HJ` opens immediately:
    - Exposes `CL-HJ-01` (Ji-woo's coffee-stained pencil pouch + `"For Ji-woo, middle-school entrance, Mom"` engraved pencil) and `CL-HJ-03` (`50M` cashier's check + `22:18` `50M` mobile loan slip + `"Take the full 100M. Leave Ji-woo out"` note).
  - **Crucial Pacing Check:** Does voting Hye-jeong in Act 1 break the game? **No!** Opening `BAG-HJ` proves Hye-jeong picked up Ji-woo's pouch from the spilled coffee in Booth 1, **but** `CL-HJ-03` shows she applied for a 50M loan at `22:18` (3 minutes *after* Kang's `22:15` coffee reply), creating the central Act 2 paradox: *If Hye-jeong was borrowing 50M at 22:18 to pay Kang, why was her propranolol crushed on the stair landing at 22:04 before Ji-woo brought the 22:05 coffee?*
- **`00:00–00:05 (Elapsed 40–45, Midnight Second Incident)`:**
  - Teasers `CL-MID-01` to `CL-MID-07` arrive. Even though `P7` (Hye-jeong) is search-barred for Act 2, `engine.md` §5B allows her own-phone deletion action. `P7` chooses **DELETE** on `CL-MID-02`, receiving `CL-TR-DEL`.
  - When players compare texts (`#1 Han, #3 Do-yeon, #4 Tae-min, #5 Min-seo, #6 Da-eun` + Ji-woo's `"Does #2 get to go to jail?"`), `P5` deduces by elimination that `#2` is Hye-jeong, while `P7` claims *"I never got a text."*
  - Mandatory Act 2 folder opens: `CL-A2-01` (Lobby CCTV) and `CL-A2-02` (`22:08:14` Stream `[Replay]` switch log).
  - **Breakage Reproduced (`PT-09.2`):** In `clues.md` v1, `CL-A2-01` prints `"22:33–22:35 (Trip 2): Hye-jeong exits Room 04 with blue lanyard at wrist (22:33)"`, which immediately gives away the lanyard theft on CCTV without needing `CL-A2-04`.
- **`00:05–00:45 (Elapsed 45–85, Act 2 Searches, Vote 2 & Act 2 Sweep)`:**
  - 6 eligible players (`P7` Hye-jeong barred) spend tokens on `LOC-2`, `LOC-3`, `LOC-5`, uncovering `CL-A2-03` (Da-eun's 22:40 key-request record—again bypassing `P2`'s passivity!), `CL-A2-04` (`MASTER` vs `SPARE` hook), `CL-A2-05` (Da-eun copy room log), `CL-DE-02` (**PIN Pair 2 = `14`**), and `CL-DY-02`.
  - **Vote 2 (`00:36`):** Table votes 5–2 for **Seo Ji-woo (`P4`)**. `BAG-JW` opens immediately, exposing `CL-JW-01` (`22:02` 1F Café receipt + pill-dusted ruler) and `CL-JW-02` (Paper Study Planner: `15 Oct` pill theft for ~30m fainting + `20 Oct 21:30` plan to return at ~22:40 to unlocked booth/iPad and tap Cancel send).
  - **Breakage Reproduced (`PT-09.1`):** When `BAG-JW` opens, `P5` (Timeline Accountant) asks: *"Wait—where was Ji-woo between 22:13 and 22:38 while Hye-jeong locked the door at 22:34?"* In `clues.md` v1, Ji-woo's **`22:34` 1F convenience store water receipt (`F5b`)** was accidentally left out of `BAG-JW`!
  - At `00:43`, the Act 2 Sweep releases `CL-HG-01` (`Q14`), `CL-DE-01`, `CL-MS-01`, etc.
- **`00:45–01:25 (Elapsed 85–125, Act 3 & Early Cancellation Branch)`:**
  - At `00:45`, Grandmother's landline call (`CL-A3-01`) plays Hye-jeong's `22:20` voicemail (*"keep Ji-woo with you tonight, I'll pay this man"*).
  - **Breakage Reproduced (`PT-10`):** Because `clues.md` v1 placed `CL-A3-02` (`19`) and `CL-A3-03` (`19`) inside the `00:45` public folder instead of the `00:50–01:08` Act 3 location search decks, `P1` immediately combines `04` + `14` + `19` = **`041419`** at `00:46` and leaves the `00:50–01:08` Act 3 search decks completely empty!
  - **Supported Early Cancellation Branch Verified (`engine.md` v4 §7/§9):** Upon unlocking the tablet with `041419`, `P1` and `P6` tap **`[Cancel send]`** immediately. Per `bible.md` D15 and `engine.md` v4 §7, cancellation is respected immediately: the email returns to **Drafts** (`CANCELLED` prop state), `CL-TAB-01/02/03` remain public, and the game continues cleanly through the `01:08` sweep (`CL-TM-02`), the `01:17` 40-second final accounts, and the `01:22` reconstruction ballots (all 7 players score 4/4 on the reconstruction ballot).
- **`01:25–01:30 (Elapsed 125–130, Finale)`:**
  - `P4` (Ji-woo) and `P7` (Hye-jeong) deliver their protective confessions and read their Sealed Perspective Cards. `P4` delivers her optional line: *"Let it send. I don't want a rank you paid for."*
  - Because the email was already cancelled to Drafts earlier, GM runs the **`SEND NOW` vs. `LEAVE IN DRAFTS`** secret ballot (`engine.md` v4 §9: requires 4 `SEND NOW` votes to dispatch). The vote is 3 `SEND NOW` (`Ji-woo, Tae-min, Han`) vs. 4 `LEAVE IN DRAFTS` (`Hye-jeong, Do-yeon, Min-seo, Da-eun`). The email stays in Drafts and is seized by detectives at `01:30`.

---

### Session 2: "The Passive Bottleneck, Wrong Votes, Early 112 Call & Hostile Culprit"

#### Seating & Persona Assignment
- **Seo Ji-woo (Culprit):** `P1` ("Min-jun" — Hostile Meta-Solver trying to evade & frame)
- **Yoon Hye-jeong (Accomplice):** `P4` ("Ji-yeon" — Method Roleplayer)
- **Park Tae-min (#4):** `P2` ("Soo-jin" — Passive Newbie)
- **Choi Do-yeon (#3):** `P6` ("Eun-bi" — Aggressive Prosecutor)
- **Han Gyu-sik (#1):** `P7` ("Tae-ho" — Pragmatic System Optimizer)
- **Oh Min-seo (#5):** `P3` ("Hyun-woo" — Chaotic Voter)
- **Jung Da-eun (#6):** `P5` ("Dong-hyun" — Timeline & Spatial Accountant)

#### Minute-by-Minute Simulation Log (`23:20–01:30`)
- **`23:20–23:32 (Elapsed 0–12, Opening & Early 112 Branch Test)`:**
  - At `23:26`, `P7` (System Optimizer as Teacher Han, wanting to self-report first) announces aloud to the GM: **"I'm calling 112 right now to report the exam leak and Kang's collapse!"**
  - **Supported Early-112 Branch Verified (`bible.md` §5, `engine.md` v4 §9a):** GM delivers the Daechi duty-desk response (*"The team's aware, they're on their way, about 01:30. Keep everyone there. The tablet and the cup stay with the manager. Don't touch the booth"*) and places **`E112 / CL-112-01`** on the public board for free. Play continues with zero penalty or disruption.
  - During opening statements, `P2` (Passive Newbie as Tae-min) says only: *"I studied in Booth 3 all night."* He never mentions his `21:50` visit or seeing Ji-woo rattle the Booth 1 handle at `22:42`.
- **`23:32–00:00 (Elapsed 12–40, Act 1 Searches & Chaotic Wrong Vote 1)`:**
  - At `23:32 (Elapsed 12)`, `P4` (Hye-jeong) submits her action slip to **relocate the empty propranolol foil** (`CL-HJ-02`) to the Parents' Lounge Wastebasket (`LOC-5`).
  - During Act 1 searches, `P3` (Chaotic Voter as Min-seo) finds `CL-A1-09` (Tae-min's crumpled 21:50 plea note outside Booth 1) and notices Do-yeon (`P6`) whispering with Tae-min. When `CL-HJ-02` + `CL-TR-FOIL` are found in the **Parents' Lounge Wastebasket** (where Do-yeon sat all evening!), `P1` (Hostile Meta-Solver playing Culprit Ji-woo!) seizes the opportunity and frames **Choi Do-yeon (`P6`)**: *"Do-yeon was in the Parents' Lounge where the pill foil was dumped, and she disappeared from 22:20 to 22:45!"*
  - **Vote 1 (`23:54`):** `P1` and `P3` whip a 4-vote majority (`Ji-woo, Hye-jeong, Min-seo, Han`) against **innocent Choi Do-yeon (`P6`)**!
  - `BAG-DY` opens: reveals `CL-DY-01` (Do-yeon's Zolpidem blister pack—all 10/10 tablets factory-sealed!) and `CL-DY-02` (1F parking valet stamp `22:21–22:44` + 10% broker fee shreds). Do-yeon is barred from Act 2 searches, while **both `BAG-JW` and `BAG-HJ` remain closed!**
- **`00:00–00:45 (Elapsed 40–85, Midnight Incident, Act 2 Searches & Chaotic Wrong Vote 2)`:**
  - At `00:00`, `P4` (Hye-jeong) uses her second accomplice action to **DELETE** her `#2` teaser (`CL-MID-02` → `CL-TR-DEL`).
  - Act 2 folder releases `CL-A2-01` (Lobby CCTV) and `CL-A2-02` (`22:08:14` Replay switch).
  - `P1` (Hostile Culprit Ji-woo) pivots aggressively to her booklet cover story: *"Look at the logs: yes, I brought his coffee at 22:07 like every night, and Kang ordered me to click Replay at 22:08 so we could talk. He was alive and texting Teacher Han at 22:15 after I left! Teacher Han was right next door in Booth 2 until 22:28—he poisoned the cup between 22:13 and 22:15!"*
  - **Vote 2 (`00:36`):** `P3` (Chaotic Voter) and `P1` (Hostile Culprit) rally 4 votes (`Ji-woo, Hye-jeong, Min-seo, Do-yeon`) against **innocent Han Gyu-sik (`P7`)**!
  - `BAG-HG` opens: reveals `CL-HG-01` (`Q14` exam master = **PIN Pair 2 = `14`**) and `CL-HG-02` (`22:28–22:48` lawyer call).
  - **Critical Stress Check (0 Votes on Ji-woo or Hye-jeong!):** Both Vote 1 and Vote 2 landed on innocents (`Do-yeon` and `Han`). Neither `BAG-JW` nor `BAG-HJ` was ever opened by a vote, and `P2` (Tae-min) still hasn't said a word about `22:42`!
  - **How the Engine & Clue Sweeps Save the Game:**
    - At **`00:43` (`ACT 2 SWEEP`, `engine.md` v4 §2 line 43)**: Even though `BAG-HJ` was never voted, the Act 2 closing sweep releases the essential Act 2 evidence (`CL-HJ-01` coffee-stained pencil pouch with `"For Ji-woo, Mom"` pencil, `CL-HJ-02` `Lot #P-409` propranolol foil matching the 4F–5F stair landing foil corner `CL-A1-06`, `CL-HJ-03` 50M check + `22:18` loan, `CL-A2-03` Da-eun's 22:40 key request, `CL-A2-04` `SPARE` hook).
    - This immediately defeats `P1` (Ji-woo)'s attempt to frame Teacher Han: `CL-A2-01` proves Han never left Booth 2 to enter Booth 1, and `CL-A1-06` + `CL-HJ-02` prove the propranolol foil (`Lot #P-409`) was torn on the **4F–5F stair landing** before Ji-woo carried the cup out of the stairwell at `22:05`!
- **`00:45–01:30 (Elapsed 85–130, Act 3, `01:08` Final Sweep & Finale)`:**
  - At `00:45`, Grandmother's landline call (`CL-A3-01`) plays Hye-jeong's `22:20` voicemail.
  - At **`01:08` (`ACT 3 FINAL UNCONDITIONAL SWEEP`, `engine.md` v4 §2 line 46)**: Even though `BAG-JW` and `BAG-TM` were never voted and `P2` (Passive Tae-min) never spoke up, the `01:08` unconditional sweep delivers:
    - `CL-JW-01` (`22:02` 1F Café receipt + pill-dusted metal ruler)
    - `CL-JW-02` (Ji-woo's Paper Study Planner: `15 Oct` pill theft & `20 Oct 21:30` plan)
    - `CL-TM-02` (Tae-min's `22:42` witness note of Ji-woo rattling the locked handle!)
    - Designated `PHONE` extracts (`PH-JW`, `PH-HJ`, `PH-HG`).
  - **Result:** Despite **two wrong votes**, **a silent passive witness (`P2`)**, **both accomplice sabotages**, and **a hostile meta-solver playing the culprit (`P1`)**, the table has 100% of the two-source evidence on the board by `01:08`, unlocks the tablet with **`041419`**, scores 4/4 on the `01:22` reconstruction ballots (6 of 7 players get 4/4), and reaches the `01:28` `SEND / CANCEL` vote on schedule!
  - *(Note: Fixing `PT-09` and `PT-10` in `clues.md` ensures `BAG-JW` also includes the `22:34` 1F convenience store water receipt for `F5b` and keeps `CL-A3-02/03` + `CL-JW-01/02` + `CL-TM-02` in the `00:50–01:08` Act 3 search pool before the `01:08` sweep.)*


## Rerun (playtester2)

### Scope and preflight

These are scripted desk simulations using the seven personas in §1, not observations of a live table. Read scope: `00-brief.md`, all of this report, `room.md`, `bible.md`, `engine.md`, `clues.md`, `map.md`, all eight `characters/*.spec.md` files, all seven English player booklets, and `gm-script.md`. Only setup sections are available to simulated players at 23:20; later envelopes and GM deduction columns are withheld until their triggers. The package is still marked **not locked**; these reruns cannot constitute post-lock or Korean-edition signoff.

Preflight at 14:23–14:24 found the old PT-06 steps still present in the literal GM script and reported them to showrunner. Re-reading the changed script at 14:24 verifies collection/resolution at **23:32 before searches**, only the Act 3 public folder at **00:45**, and the final essential BAG/PHONE sweep at **01:08**. PT-06 is fixed in the current English script. Full reruns await characters' posted PT-09/PT-10 completion notice; no proposed clue is counted as present.

Correction to the earlier §4 Session 2: `CL-A2-01` cannot prove Han never moved from Booth 2 to Booth 1. Both doors lie beyond its cone. The relevant dosing argument is the landing preparation trace, matching foil, Ji-woo's purchase/delivery, powdered ruler and planner; his later departure is not a poisoning alibi. CAM 2 can constrain access to Room 04 for the master key, not movement between booth interiors.

### Locked baseline and verdict

**Lock received:** 14:26, BIBLE LOCKED v2, D24/D25. Both full desk simulations below were run against the literal English package after the acting-architect completion notice. A second pass incorporated the authorized D26 hole fix at 14:28. The earlier preflight paragraph describes the state *before* that lock; it is not the final status.

**Verdict: both sessions reach the 01:30 ending; the evidence engine survives the tested branches. The printed English package still needs the actor-booklet corrections listed below. This is not an unconditional print-ready pass.** No Korean-edition review is claimed. No simulated player is given a fact merely because it appears in a spec or a GM column.

D25 supersedes the earlier PT-10 proposal: `CL-A3-02/03` remain public at 00:45. A 00:46 unlock is intended and supported. Search utility comes from the seven new optional cards, not withholding the last PIN pair.

### Session R1 — Early mother/daughter votes, silent witness, immediate cancellation

Same seven personas as §1; original Session 1 seating retained: Ji-woo=P4 (method roleplayer), Hye-jeong=P7 (optimizer), Tae-min=P1 (hostile solver), Do-yeon=P3 (chaotic voter), Han=P5 (timeline accountant), Min-seo=P6 (prosecutor), Da-eun=P2 (passive newbie). Da-eun gives a minimal opening account, spends no tokens and volunteers neither coffee nor key-request testimony. Private future envelopes remain closed.

| Story time | Simulated action, released evidence and consequence |
| --- | --- |
| 23:20–23:25 | GM releases `CL-A1-01`, explains the three devices and taped booth. P1 challenges local Wi-Fi shutdown and power-button locking; engine §7 and the known tablet state answer both without unlocking anything. Nobody enters Booth 1. |
| 23:25–23:32 | P6 requests voluntary bags and phones. Ji-woo/Hye-jeong refuse; no involuntary phone search or token charge follows. Seven accounts finish within seven minutes. The table has Room 04, but setup booklets supply neither the killer-question number nor the first-payout day; the former Act 1 distributed PIN leak does not reproduce. |
| 23:32 | All seven submit action envelopes before searches. P7 relocates `CL-HJ-02` to LOC-5 with `CL-TR-FOIL`; pouch and pencil stay in BAG-HJ. The GM records current location separately from ownership. |
| 23:32–23:48 | Ten successful search transactions: P1 takes `CL-A1-02/07` at LOC-1; P5 takes `CL-A1-04/06` at LOC-4; P6 takes `CL-A1-08` at LOC-3 and `CL-MS-02` at LOC-2; P3 finds relocated foil/trace at LOC-5 and `CL-A1-09` at LOC-1; P7 takes `CL-A1-10` at LOC-4; P4 takes `CL-A1-03` at LOC-2. No player exceeds two tokens; passive P2 uses none. Hospital call `CL-A1-05` interrupts at 23:35 as scheduled. The landing note supplies Da-eun's 22:05 sighting despite her silence. The call-note timing discrepancy triggers PT-R03; it is recorded, not used as proof of another killer. |
| 23:48–23:54 | Conference separates the foil's patient label from its new bin location. P3 tries to implicate Do-yeon because it was found near the lounge; the original landing corner and transfer trace prevent treating the bin as proof of preparation there. |
| 23:54–23:59 | Vote 1: five votes (Tae-min, Do-yeon, Han, Min-seo, Da-eun) name Hye-jeong. BAG-HJ opens immediately: `CL-HJ-01/03`; foil is correctly absent because it moved. This exposes the pouch and cuff ink, but does not yet establish the two intentions. Hye-jeong loses Act 2 searches only. |
| 23:59–00:05 | Act 1 sweep supplies `CL-PH-HG1`. Han's printed booklet calls parts of it voluntary: PT-R01 is reproduced when he objects. GM follows the declared engine/catalog schedule and reads the extract; that procedural continuation does not make the booklet contradiction disappear. At midnight all teasers arrive; P7 deletes her own despite search exclusion. Other texts allow #2 to be inferred, without proving deletion. `CL-A2-01/02` open at 00:05. CCTV shows unidentified small object, not a lanyard. |
| 00:05–00:26 | Five transactions: P1 finds `CL-A2-03/05` at LOC-2; P5 finds `CL-A2-04` at LOC-3; P6 takes the LOC-2 draft route for `CL-DE-02`; P3 takes `CL-DY-02` at LOC-5. The desk statement supplies silent Da-eun's 22:40 observation. The cuff and hook evidence, combined with the two trips, support Hye-jeong's key use. Do-yeon's literal booklet puts her downstairs at about 22:15, contradicting her CCTV wing visit 22:16–22:19: PT-R02, a false extra suspicion against an innocent. |
| 00:26–00:36 | P1 proposes Han as the poisoner because Booth 2 is adjacent. P5 correctly says interior movement is unseen. The table compares the stairwell foil match and powder, Ji-woo's cup purchase/delivery, and Hye-jeong's later possession of the pouch. It does not cite a camera alibi for Han or a medical death time. |
| 00:36–00:43 | Vote 2: five votes (Tae-min, Do-yeon, Han, Min-seo, Da-eun) name Ji-woo. BAG-JW opens: `CL-JW-01/02`. The 22:34 water receipt now exists and matches CAM 2's downstairs interval; the ruler and planner complete the preparation/intent chain. Ji-woo loses Act 3 searches only. Her dropped-pouch conditional card can be delivered, but it is not counted as public evidence. |
| 00:43–00:45 | Sweep supplies all outstanding essential Act 2 records, including `CL-HG-01`, `CL-DE-01`, `CL-MS-01` and scheduled `CL-PH-HJ1/JW1/MS1`. Min-seo's voluntary-call-log claim reproduces PT-R01. P5 distinguishes the actual received messages from the tablet: no SMS recovery or power-button telemetry is invented. Hye-jeong's restriction ends. |
| 00:45–00:50 | `CL-A3-01/02/03` release. P1 combines 04 + 14 + 19 and submits **041419 at 00:46**. GM immediately gives `CL-TAB-01/02`. P6 cancels at **00:47**; state becomes CANCELLED/Drafts. No reset, withheld tablet card, erased dossier, or forced wait until the finale. Grandmother's voicemail adds the independent payment-intent origin; it does not logically prove inner ignorance. |
| 00:50–01:08 | Seven successful Act 3 transactions: P1 finds `CL-A3-09` at LOC-1 and `CL-A3-10` at LOC-5; P5 finds `CL-A3-05/07` at LOC-4; P6 finds `CL-A3-04/06` at LOC-3; P3 finds `CL-A3-08` at LOC-2. Ji-woo is barred, Da-eun passive, and nobody exceeds two tokens. All five location decks had a real target. The letter and ledger page support personal disclosures; the photo, waiting sheet and stream history support reconstruction after cancellation. Deck starvation does not reproduce. Five of twelve allocated tokens remain unused; no empty search is charged. |
| 01:08–01:17 | Final unconditional sweep supplies still-hidden `CL-TM-02`, so Tae-min's 22:42 note is not dependent on voluntary performance. Previously exposed cards are not rediscovered as new independent sources. P1's collusion alternative is retained as logically possible; planner, payment documents, voicemail and blocked return support the authored incompatible-plan explanation. |
| 01:17–01:25 | Seven final-account slots of at most 40 seconds fit; passive Da-eun may pass. Reconstruction ballots are collected before perspectives. A ballot naming Ji-woo for preparation, Hye-jeong for later concealment, explaining replay/blocked return and citing the planner/payment contrast meets the four-point rubric even with a collusion caveat. No invented table-wide accuracy percentage is claimed. |
| 01:25–01:30 | P4/P7 may speak the offered lines; GM reads any declined perspective. Ji-woo's current preference is not voiced for her if she declines. At 01:28 the announced ballot is **SEND NOW / LEAVE IN DRAFTS**. Fixture votes: Ji-woo, Tae-min and Han choose SEND NOW (3); the other four choose LEAVE (4). Four SEND NOW votes are required, so the email remains in Drafts. Detectives arrive at 01:30; records go to them. The later epilogue confirms the drug combination without an exact death time. |

**R1 result:** complete 130-minute route, immediate cancellation respected, silent essential witness bypassed through scheduled physical/statement evidence, both early exclusion votes supported, seven useful Act 3 searches available. Literal booklet consent/timeline defects remain failures of the package, although they do not remove the guaranteed solution.

### Session R2 — Passive culprit, two wrong votes, early 112, no culprit cooperation

All seven personas retained, seating changed to put the passive player in the culprit role: Ji-woo=P2, Hye-jeong=P4, Tae-min=P1, Do-yeon=P6, Han=P7, Min-seo=P3, Da-eun=P5. Ji-woo gives only a minimal account, refuses voluntary BAG access, spends no search tokens, never explains the plan and declines the finale performance. Her refusal is a legal in-character choice. No failed goal or withheld confession changes her fixed past.

| Story time | Simulated action, released evidence and consequence |
| --- | --- |
| 23:20–23:25 | Opening and custody boundary as in R1. P1 attacks the apparent locked-room claim: an exterior key could lock it. GM agrees; no impossible-room premise or unique CCTV visitor roster is asserted. |
| 23:25–23:32 | P7/Han calls **112 at 23:26** to report the leak and ask to give his account first. `CL-112-01` becomes public for free; no medical fact, score penalty, seizure or clock change occurs. A repeat request at 23:30 receives the same answer and no extra card. P6's voluntary bag/phone demand does not override refusals. Seven short opening accounts finish on time, including passive Ji-woo's. |
| 23:32–23:48 | All action envelopes collected; Hye-jeong chooses **not** to move the foil, testing the other valid branch. Nine Act 1 location-card transactions expose `CL-A1-02/03/04/06/07/08/09/10` and `CL-MS-02`; at most two tokens per active player, zero for Ji-woo, within twelve active-player tokens. `CL-A1-05` arrives at 23:35. P3 steers suspicion toward Do-yeon's pills and destroyed accounts. No essential foil is visible yet; the table must not pretend the future BAG-HJ extract is already known. |
| 23:48–00:00 | Vote 1: four votes (Hye-jeong, Tae-min, Han, Min-seo) name **Do-yeon**, an innocent. Her bag exposes `CL-DY-01/02`; intact tablets reduce the specific sleeping-pill theory but are not a universal acquittal. Do-yeon is barred from Act 2 searches. The 23:59 sweep releases `CL-PH-HG1`; its conflict with Han's current booklet is logged as PT-R01, not resolved by pretending he consented voluntarily. |
| 00:00–00:05 | Hye-jeong deletes her teaser before comparisons. Ji-woo does not volunteer hers. Other recipients can still compare their own messages; GM does not force her to explain #2. `CL-A2-01/02` arrive on schedule. P1 notices Do-yeon's and Tae-min's actor/CCTV mismatches (PT-R02). The complete map also now includes Han's monitor-check exit/return. |
| 00:05–00:26 | Four successful search transactions obtain `CL-A2-03/04/05` and the LOC-2 `CL-DE-02` draft. Five active, unrestricted players have ten tokens available; no token borrowing from barred Do-yeon or passive Ji-woo is needed. P5/Da-eun explains Replay and the key request, but her statements are also available in independent props; no new rule forces confession. |
| 00:26–00:36 | Chaotic Min-seo/P3 argues Han could have moved between Booths 2 and 1 during the unobserved interior interval. That opportunity is real. Neither the 22:15 reply nor a later street call excludes earlier poisoning. The strongest preparation comparison remains incomplete until Ji-woo's bag evidence; the GM does not prematurely announce a proven culprit. |
| 00:36–00:43 | Vote 2: four votes (Hye-jeong, Tae-min, Do-yeon, Min-seo) name **Han**, another innocent. BAG-HG opens; Han is barred from Act 3 searches. Neither mother nor daughter was voted. At 00:43 the scheduled sweep nonetheless supplies `CL-HJ-01/02/03`, `CL-DE-01`, `CL-MS-01` and `CL-PH-HJ1/JW1/MS1`, plus any other due essential Act 2 records. The foil remains in the pouch in this branch; no relocation trace is fabricated. The prescription foil corner matches the landing fragment independently of Ji-woo speaking. |
| 00:45–00:50 | Grandmother call and both last-pair records release normally. P1 obtains **041419 at 00:46**, opens the tablet and receives `CL-TAB-01/02`; the table **leaves the send scheduled** this time. Cancelling is available immediately, without being mandatory. Ledger #2 confirmation remains an email-attachment fact, not a recovered SMS. |
| 00:50–01:08 | Five optional searches: P1 takes `CL-A3-09/10` (LOC-1/5), P5 takes `CL-A3-05/07` (LOC-4), P6 takes `CL-A3-06` (LOC-3). Han cannot buy `CL-A3-07`; Da-eun's search is her own decision/token, and Han can discuss its public text. `CL-A3-04/08` remain unfound. Ji-woo refuses both proposed BAG searches; neither costs a token. Optional cards may remain undiscovered without triggering a sweep or withholding an essential origin. |
| 01:08–01:17 | Final sweep releases **`CL-JW-01`, `CL-JW-02`, `CL-TM-02`** despite no vote, no consent search and a wholly passive culprit. The ruler/receipt, landing preparation evidence, foil match, witnessed delivery and first-person planner now defeat **Han-as-sole-preparer** without a booth-interior alibi. CAM 2 constrains later access to the Room 04 key; the hook/cuff/pouch identify Hye-jeong's staging. Ji-woo's store receipt and blocked return support her exclusion from that later locking. White residue is circumstantial during play; toxicology still belongs to the epilogue. |
| 01:17–01:25 | Ji-woo passes on her final account. Others can reconstruct both hands from the public board. Ballots are collected before the GM's truth/perspectives. A non-answer ballot stays a non-answer; the report does not award passive Ji-woo points or manufacture her speech. The table's ability to solve and her personal-goal completion are separate. |
| 01:25–01:30 | Hye-jeong/P4 offers a protective claim to have done it alone. Ji-woo/P2 declines to answer or read. GM reads the sealed perspectives neutrally; this does not force the optional present-tense plea. The truth is disclosed even though the culprit never helps. At 01:28 ballot is **SEND / CANCEL**, with four CANCEL votes required. Fixture: Hye-jeong, Do-yeon and Min-seo CANCEL (3); Tae-min, Han and Da-eun SEND (3); Ji-woo abstains. Schedule remains and sends at 01:30. Detectives arrive; no reward depends on choosing this branch. |

**R2 result:** two wrong votes, a silent culprit, foil retained, teaser deleted, early/repeated 112 and an abstention all preserve the complete ending. The final sweep provides essential preparation evidence without testimony or either culprit-side bag vote. Optional Act 3 clues can remain undiscovered. The current booklet mismatches reproduce and prevent a clean printing pass.

### Rerun findings and ownership

| ID / severity | Concrete reproduction and minimum correction | Status at rerun |
| --- | --- | --- |
| **PT-R01 — MAJOR: contradictory phone consent** | R1/R2 at 23:59: `han-gyusik.md` §6 calls the lawyer log and 22:55 message voluntary, while `CL-PH-HG1` releases both compulsorily. At 00:43 `oh-minseo.md` §6 calls the director log voluntary while `CL-PH-MS1` is compulsory. Engine procedure sustains delivery, but an actor following the booklet is promised a choice they do not have. Owner: characters/spec design and writer/booklet text. | **OPEN in literal booklets.** Specs corrected; writer correction list exists. Re-read both regenerated §6 sections before closure. |
| **PT-R02 — MAJOR: false contradictions against innocent actors** | At 00:05 CCTV, Do-yeon's setup truth says car from ~22:15, while D24 requires restroom 22:16–22:19 and car from 22:20. Tae-min claims uninterrupted Booth 3 stay while CCTV has his 22:25–22:27 restroom trip. Da-eun's two water trips are absent in the literal actor timeline. These turn intended innocent traffic into unintended lies even when an actor tells their printed truth. D26 additionally retires Han's 22:27 departure, still in his booklet §§3–4. Owner: writer, from corrected character specs and `_writer-fixes.md`. | **OPEN in literal booklets.** Current specs/map now supply the correction. Do not silently substitute them for what actors read. |
| **PT-R03 — MAJOR: impossible overheard-call overlap** | The first locked baseline sent Han downstairs/on a street call at 22:27, but his clue overhears Min-seo after her 22:28:04 call begins. A specs-only “walking while ringing” workaround initially left contradictory camera rows. Owner: showrunner ruling; acting architect applies it. | **FIXED in the core by D26**, verified at 14:28: CAM 1 exit 22:28:20, landing ~22:28:30, lawyer call 22:29–22:49, return 22:50; updated `CL-A1-10`, `CL-A2-01`, `CL-PH-HG1`, `CL-A3-07`, map and spec agree. Actor-prose propagation remains in PT-R02. |
| **PT-R04 — MINOR: prop lists drift from printable inventory** | Current Hye-jeong booklet lists last year's bank slip in BAG, but the manifest places the first-payout stub in the 00:45 folder. Ji-woo's booklet lists a workbook not in BAG-JW; Tae-min's lists an interview letter not in BAG-TM. These are not extra printable cards and must not be improvised into early PIN sources. Owner: writer, with characters/architect for any intended optional additions. | **OPEN production cleanup.** Align booklet prop descriptions to the actual manifest; preserve D25. |

Reports were sent through both `room.md` and `hc send` to the responsible owners. Existing A23 covers the remaining actor adaptation work. PT-R03's authorized repair was rechecked against the two sessions' affected conference/search beats; it changes no card availability, vote, preparation deduction or ending.

### Regression disposition

- **PT-06: fixed** in current GM procedure: 23:32 foil window, 00:45 public folder only, 01:08 final essential sweep. The added GM manifest names all seven BAG inventories, four designated PHONE extracts and seven Act 3 search IDs.
- **PT-07 / A28 / A29:** the old distributed PIN and setup-secret leaks do not reproduce in the regenerated seven booklets; audit independently closed A28/A29 at 14:26. Room 04 is known setting, not a forbidden answer leak. Do not confuse Min-jun's age or unrelated clock digits with PIN components. Remaining booklet issues are the specific rows above.
- **PT-09: fixed** for F5b receipt/stairs/restroom, no visible CCTV lanyard, proper action/sweep times, artifact-only card text, designated PHONE sources, no tablet SMS/telemetry and custody-only 112 card. No hidden laboratory finding is needed during play.
- **PT-10: fixed by D25 and the seven-card optional deck**, rather than by the earlier proposed late-PIN gate. LOC-1: 09; LOC-2: 08; LOC-3: 04/06; LOC-4: 05/07; LOC-5: 10. These are corroboration of existing origins; the stream-history view is not an independent second origin of the source-switch log. Early unlocking/cancelling does not consume these search targets.
- **Han:** no session claims that CAM 1 sees him inside either booth. The preparation chain supports Ji-woo as preparer, and CAM 2 plus the physical key traces address later locking. Medical certainty, exact death time and private mutual ignorance are not inferred from CCTV or unread-message status.
- **Remaining release gate:** apply PT-R01/PT-R02/PT-R04 to the actual reader packets, then regress those exact lines and the final Korean artifacts. These two locked-core sessions are complete; the literal English print package has the recorded adaptation defects. A later translation must not inherit the retired 22:27 time, reintroduce PIN dates at setup, move the 19 pair into a search, or force a passive culprit to speak.

### Additional early-code boundary check

At an Act 2 checkpoint before the 00:45 last-pair release, submit an incorrect single code, then a correctly inferred **041419**. Engine §7 accepts the correct code without requiring a source card for each digit; GM §6's “any time” unlock gives `CL-TAB-01/02` immediately. Cancel then changes the state to Drafts immediately. The 00:45 grandmother/bank/ledger folder and 00:50 optional searches still occur; the final sweep still occurs at 01:08; the final ballot is SEND NOW/LEAVE IN DRAFTS. A wrong attempt incurs no penalty or evidence loss. This is a branch check of the written adjudication, not a claim that either simulated table actually deduced the missing day before its scheduled release.

### Final reader-edition replay (after writer's 15:46 completion notice)

Re-read all seven rewritten English booklets in full and the changed clue/GM read-text. Replayed **both R1 and R2 from 23:20 through the epilogue**, retaining the same seating, token use, chosen votes, sabotage branches and dispatch ballots above. The sessions' old defect observations are retained as history, not assertions that the corrected paragraphs still contain those defects.

| Checkpoint | R1, rewritten reader packets | R2, rewritten reader packets |
| --- | --- | --- |
| Setup / 23:20–23:32 | No distributed Q14/Nov19 code, forbidden [W] block or future sealed knowledge. Refused voluntary access stays refused. | Passive culprit's account remains minimal. Early 112/repeat call preserves custody and gives only the first free card. |
| Act 1 / 23:32–00:00 | Foil relocates before searches; ten transactions; hospital call; Hye-jeong vote; 23:59 PHONE release. Han now expects the complete compulsory extract. | Foil retained; nine transactions; Do-yeon vote; 23:59 compulsory PHONE release. No invented early bank-slip/workbook/interview-letter prop. |
| Midnight / 00:00–00:05 | Barred Hye-jeong can delete her own teaser. Rewritten CCTV still cannot identify the small object as a key. | Deleted teaser and quiet Ji-woo do not suppress the Act 2 folder. |
| Act 2 / 00:05–00:43 | Five transactions; Ji-woo vote. Do-yeon's restroom/car, Tae-min's restroom and Da-eun's water trips now match the actors' truth. D26 resolves the overheard-call timing. | Four transactions; Han vote. The table can consider his interior opportunity, but cannot substitute it for the preparation chain. Neither culprit-side bag is voted. |
| Act 3 opening / 00:45–00:50 | Grandmother/19 pair public; code at 00:46; cancellation at 00:47 immediately respected. | Same code availability and immediate tablet evidence; send left scheduled. |
| Act 3 searches / 00:50–01:08 | Seven optional cards found with seven tokens across five locations despite early cancellation and Ji-woo restriction. | Five optional cards found, two left hidden; Han remains barred and Ji-woo passive. No empty transaction or mandatory optional-card sweep. |
| Final sweep / 01:08–01:17 | Unfound 22:42 note supplied; source independence not inflated by duplicate extracts. | Unvoted/refused Ji-woo receipts/ruler/planner and Tae-min note supplied; culprit need not speak. |
| Accounts / 01:17–01:25 | Seven 40-second slots; ballots before sealed truth. | Passive culprit passes; board remains sufficient for others to answer. |
| Finale / 01:25–01:30 | Three SEND NOW votes leave the email in Drafts; police receive originals. | Three CANCEL votes plus an abstention preserve the schedule; email sends; GM voices declined perspectives. |
| Epilogue | Later medical findings and pending consequences; no precise death time or guaranteed legal result. | Same fixed truth despite the different public-dispatch outcome. |

**Replay result:** both routes still complete. PT-R02 and PT-R04 are fixed in the rewritten English booklets; Han/Min-seo parts of PT-R01 are fixed. Final line-level follow-ups: Hye-jeong's compulsory 22:20 outgoing-call log must join 22:18/22:25 in her phone paragraph; change Ji-woo's midnight message description from “sent before he died” to “scheduled before collapse”; remove “weekend” from Da-eun's 5 Oct training date (5 Oct 2026 was Monday). These were reported to writer. The first remains part of PT-R01 until the actual sentence changes; the latter two are minor copy corrections, not failed investigation branches.

### Final closure — 15:49, locked English package

**This closure supersedes the earlier provisional OPEN statuses and pre-lock verdicts above. Both locked full-session replays pass the requested branch coverage, and no playtester2 critical or major finding remains OPEN in the English package.**

| Finding | Final status and literal-file verification |
| --- | --- |
| PT-R01 | **FIXED.** Han's complete reply/lawyer/unread-text extract, Min-seo's director call log, and Hye-jeong's 22:18 loan + 22:20 outgoing-call log + 22:25 text are now explicitly compulsory in the actual reader booklets. |
| PT-R02 | **FIXED.** Do-yeon's restroom then 22:20 car departure, Tae-min's 22:25–22:27 trip, Da-eun's two water trips, and Han's D26 stairwell/lawyer timings are present in the actual reader booklets. Han's retired 22:27 departure is absent there. |
| PT-R03 | **FIXED.** D26 is consistent across bible timeline, clues, map, character spec and regenerated Han/Min-seo booklets. The second full replay uses that overlap, not the abandoned ringing-phone workaround. |
| PT-R04 | **FIXED.** The rewritten booklets no longer offer the extra BAG prop lists; the exact printable inventories remain in the GM manifest/catalog. No first-payout bank-slip prop is smuggled into an early bag opening. |
| Final minor copy follow-ups | **FIXED.** Ji-woo [B] now says “scheduled before he collapsed”; Da-eun's 5 Oct training no longer calls the date a weekend. |

Final verification at **15:49**: all seven setup packets rechecked for distributed PIN components and exposed [W] text; 57 unique catalog IDs and seven optional Act 3 location cards checked; every clue ID referenced by this rerun exists; final changed sentences read directly. Source hashes were recorded locally in `/tmp/daechi-playtester2-final-verified.json`. There is no claim that desk simulation measures real-player solve rates or emotional response.

**Handoff:** English locked playtest is complete. Auditor retains final package sign-off; the Korean edition and any later changes require their own regression review. No remaining work on that separate edition is represented as completed here.
