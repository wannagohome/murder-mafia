# Writers' Room Brief — "Daechi-dong, 11 PM"

You are one of six writers in a live writers' room. Goal: take this concept from a coherent synopsis to a COMPLETE, playable game package. Story and game design both finished. English only, in files and in messages.

## The product
- One-shot scenario murder mystery × mafia hybrid. The author fixes ONE truth. Not replayable. No random roles.
- 7 players, fixed characters (names, pasts, relationships). 2–3 hours. Acts 1–3. One GM who knows everything.
- Mafia elements are only an ENGINE: the accomplice's secret actions, a second incident during play, vote-based exclusion. They never change the fixed truth. Votes only block a player's search for one act and open their bag. Sabotage only delays/moves things and always leaves a trace. Every essential fact is provable from 2+ independent clues, delivered at fixed act boundaries, so no vote or sabotage can make the game unsolvable.
- Players: ordinary Koreans. Setting must feel familiar (Daechi-dong hagwon culture). Anything unusual must be explainable in one easy sentence.
- Priorities: (1) interest and immersion, strong hook and emotional landing; (2) plausibility: every motive, alibi, trick and the accomplice's reason must survive a skeptical player. "Nobody would do that" is a bug.

## Current canonical state (starting point; the showrunner may change it)
Read `ref/` for all prior drafts and audits. `ref/lead-decisions-daechi.md` plus the summary below win over older ref files.

- Victim: Kang Seok-jin (45), star math instructor who brokered leaked school-exam questions. Known heart condition and blood-pressure medication.
- 21:00: Kang gathers 7 people in Counseling Room 04: "At 01:30 the leak list auto-emails to the education office and the press. Even if something happens to me, it goes out."
- True timeline:
  - Last week Kang threatened Seo Ji-woo (19) and has been using her as an errand girl ("bring coffee, let's talk about your mom").
  - This week Ji-woo took her mother's beta-blocker while fetching winter clothes at her mother's flat.
  - ~22:10: Ji-woo puts it in his coffee. Her intent is to make him faint, not to kill. His own medication made it fatal.
  - She switches the booth laptop's stream source to "replay recording", Kang's own trick for skipping out. TA Da-eun taught her. The hallway monitor shows the stream.
  - Her plan: when he faints, cancel the send on the class tablet, whose auto-lock is off.
  - 22:15: Kang's last reply, to Han ("finishing my coffee").
  - 22:20: Yoon Hye-jeong (47, the mother) leaves a voicemail for the grandmother: "Please take Ji-woo tonight. I'll pay this man and end it."
  - 22:23: Han hears a thud through the partition.
  - 22:25: Hye-jeong texts Kang: "Waiting in room 04 with the check." It is never read.
  - ~22:32: Hye-jeong takes the manager's master-key lanyard from the counseling room and finds Kang down. Ji-woo's dropped pencil pouch is on the floor, holding the engraved mechanical pencil Hye-jeong gave her and Hye-jeong's own empty pill foil. Hye-jeong believes her daughter killed him. She:
    - pockets the pouch;
    - presses the tablet's power button, which locks it;
    - locks the booth door. It has an inside thumb-turn and an outside key cylinder, so it looks like he locked himself in and collapsed alone.
  - 22:40: Ji-woo asks TA Da-eun for a key ("left my phone inside"). Da-eun tells her to ask the manager.
  - 22:42: Park Tae-min sees Ji-woo rattling the locked handle.
  - 23:00: Manager opens the door and finds Kang. Paramedics treat it as cardiac death from his known condition and take the body. The 7 stay because the tablet is locked and the 01:30 send must be stopped.
  - The irony: the mother's protection (locking door and tablet) blocked the daughter's plan (cancel on the tablet). Each believes the other doesn't know.
- Cast (all 7 are players):

| Character | Situation |
| --- | --- |
| Seo Ji-woo (19) | Culprit. Ji-woo's goal: get the tablet open and cancel; protect her little brother Min-jun. |
| Yoon Hye-jeong (47) | Accomplice. Believes Ji-woo killed him; carries the pouch; will take the blame if needed. Divorced; her flat is mortgaged. |
| Park Tae-min (19) | Fabricated school record. Saw Ji-woo at 22:42. Son of Choi Do-yeon. |
| Choi Do-yeon (46) | Moms'-network middleman; took a 10% cut. |
| Han Gyu-sik (58) | High-school teacher, source of the exam papers, 2 years from retirement. Heard the 22:23 thud. Wants to confess first for leniency. |
| Oh Min-seo (34) | Hagwon manager. Holds the master key on a lanyard. Took a bonus to stay silent. Noticed the lanyard was on a different hook. |
| Jung Da-eun (27) | TA. Built the "replay recording" button and taught Ji-woo. Saw Ji-woo carrying coffee at 22:05. |

- Acts:
  - Play starts 23:20. Acts run 40, 45 and 40 minutes, then a final scene 5 minutes before 01:30.
  - Act 1 "He died alone".
  - At midnight comes the second incident: Kang's pre-scheduled teaser text to everyone: "90 minutes left. You are #n."
    - Ji-woo's is different: "Does #2 get to go to jail?"
    - Hye-jeong can secretly delete hers, which hides the number→person mapping until the tablet opens.
  - Act 2 "Someone went in". Act 3 "Two hands".
- Cancel PIN 041419 = Room 04 + leaked Question 14 + first payout Nov 19 (three clue pairs).
- Ending:
  - Both confess to protect the other and hear the other's story for the first time. Sealed cards are read.
  - The tablet opens. Ji-woo: "Let it send. I don't want a rank you paid for."
  - The table votes send/cancel. Police are called either way.
- KNOWN OPEN ISSUES:
  - (a) Hallway CCTV coverage and blind spots: approach is recorded, the door isn't.
  - (b) Death time shown only as a window (collapse 22:15–22:23); exact time/toxicology in the epilogue.
  - (c) Phone-access consent mechanics.
  - (d) Everything not yet designed: see deliverables.

## Team (live terminal names; message them with `hc send`)
| name | model | role | owns |
| --- | --- | --- | --- |
| `showrunner` | Claude | Chair. Final say on story and truth. Emotional core, ending, GM script. | `bible.md`, `gm-script.md` |
| `characters` | Claude | 7 character booklets: voice, backstory, relationships, what each knows/doesn't, goals, secrets, act-by-act private prompts. | `characters/*.md` |
| `architect` | Gemini | True minute-by-minute timeline, floor plan + CCTV, every clue card (where, when, what it proves, its 2nd source), act-by-act reveal order, PIN chain. | `clues.md`, `map.md` |
| `systems` | GPT | Game engine: phase/timing flow, search rules, votes, accomplice secret actions, second incident, GM interventions, anti-stall levers, win/score conditions per character. | `engine.md` |
| `auditor` | GPT | Plausibility red team. Attacks everything as a skeptical player and as a rules lawyer. Tracks every hole with status. | `audit.md` |
| `playtester` | Gemini | Once drafts exist, simulates full sessions with 7 different player types (including a hostile solver and a passive player). Reports stalls, early solves, dead characters, broken votes. | `playtest.md` |

| `writer` | Gemini | Prose. Writes ALL reader-facing text: player booklets, clue-card text, GM read-aloud lines, final Korean edition. Goal: as easy to read and natural as possible. | `characters/<name>.md`, `final/*.md` |

PRODUCER RULE (added mid-session): every piece of reader-facing prose is written by `writer` (Gemini). Others design CONTENT; `writer` turns it into text.
- `characters` (Claude) now writes design specs `characters/<name>.spec.md`: facts, knowledge, lies, goals, arcs, per-act prompts. Writer turns each spec into the player booklet `characters/<name>.md`.
- `architect` owns clue facts. Writer polishes the "text as the player reads it" field.
- `showrunner` owns gm-script structure. Writer writes the read-aloud lines.
- After FINAL, `writer` produces the Korean edition as Markdown in `final/`: one file per deliverable, natural Korean, as a Korean murder-mystery café would print it. All result documents are `.md`.

The producer (lead, outside the room) reads `room.md` and may step in. Write `@producer` in room.md ONLY for: a decision that belongs to the client, a deadlock the showrunner can't break, or the final DONE.

## How the room works
- Shared folder is your cwd. `bible.md` is the single source of truth. ONLY the showrunner edits it. Everyone else proposes changes by message. If your file conflicts with the bible, the bible wins: fix your file.
- Edit only the files you own.
- To talk to a teammate, do BOTH:
  1. Append one line to `room.md`: `[HH:MM] from → to: message`. Use `date +%H:%M`. Use `>>`, never overwrite.
  2. `hc send <name> "[from <you>] <message>"`
- Use `all` as the target to broadcast; then send to each name.
- Keep messages short (≤3 sentences). Put anything long in your own file and point to the section.
- Message only when the other person must act or decide. No acknowledgements, no thanks.
- When you get a message mid-task, finish the current step, then handle it.
- Don't wait idle. If blocked on a decision, make a labelled assumption (`ASSUMPTION:`) in your file, message the owner, and keep working.
- When a teammate's message changes your work, update your file before replying.

## Process (the showrunner drives it and may adjust)
1. KICKOFF (everyone, in parallel). Read this brief + `ref/`. Then:
   - showrunner posts bible v1 within its first turn, resolving the open issues and listing any changes to the canonical state;
   - others start drafts against the current state and flag conflicts as they go.
2. BUILD. Drafts go into the owned files. Auditor reviews continuously and messages owners with concrete holes plus a minimal fix. Showrunner rules on disputes and updates the bible.
3. LOCK. Showrunner broadcasts `BIBLE LOCKED vN`. After that, only fixes to holes found by auditor/playtester.
4. PLAYTEST. Playtester runs at least 2 full simulated sessions against the locked package and reports. Owners fix. Auditor signs off on each hole (status: OPEN / FIXED / WONTFIX + reason).
5. FINAL. Showrunner writes `gm-script.md` and appends `@producer DONE` to room.md with a 5-line summary.

## Definition of done (the package must contain)
- `bible.md`
  - logline;
  - the full truth;
  - a minute-by-minute timeline 20:30–01:30, real vs. what each person saw;
  - motives;
  - why each lie is told;
  - how the ending lands;
  - a decisions log.
- `map.md`
  - hagwon floor plan as an ASCII sketch: rooms, booths, counseling room 04, hallway monitor, CCTV cones, key hooks;
  - which camera sees what.
- `characters/<name>.md` × 7: a player booklet:
  - public intro (what others know);
  - private backstory;
  - what you know and saw tonight, with times;
  - what you'll lie about and why;
  - relationships to each of the other 6;
  - goals, with personal win conditions;
  - per-act private prompts / secret cards;
  - for the culprit and accomplice, their special actions and guidance.
- `clues.md`:
  - every clue card: ID, text as the player reads it, location, when available, what it proves, its 2nd source;
  - the fact→clue matrix showing every essential fact has ≥2 independent sources;
  - the PIN chain;
  - the "red herring" clues that give each innocent character a believable suspicion arc.
- `engine.md`:
  - setup;
  - phase-by-phase flow with minutes;
  - search rules;
  - vote rules;
  - accomplice actions, with limits and traces;
  - second-incident mechanics;
  - GM levers for stalls and early solves;
  - endgame and scoring;
  - edge cases (what if the accomplice is voted out in Act 1, what if someone confesses early, what if nobody votes).
- `gm-script.md`: the run sheet the GM reads aloud and follows, minute by minute, including the final scene and an epilogue (autopsy, what happened to each character).
- `audit.md` and `playtest.md`: no OPEN critical items.

Quality bar: a real Korean murder-mystery café could print this and run it tonight.
