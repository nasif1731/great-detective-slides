# Case LGU-001 Investigation Report: The Vanishing Trophy

## Verdict

**Zara (Event Photographer)** is implicated with **95% confidence** for removing the "Golden Gemini" trophy from Lab 3 on Thursday, 26 November 2026, between **19:42 and 19:58**, using Hamza's temporary volunteer card (**V-07**) and concealing the trophy inside her tripod bag. While her face is obscured on corridor camera C2, four independent records corroborate her guilt and break her alibi: (1) group chat messages on 25 November showing she asked to take the trophy to her home studio for a portfolio shoot and was refused, followed by her 17:44 request to Hamza (`group-chat.txt`, lines 3–6, 9–10); (2) Lab 3 door logs showing `V-07` entered at 19:42 and exited at 19:58 (`lab3-access-log.csv`, rows 4–5), paired with C2 footage of a person with a camera strap entering with a nearly empty tripod bag at 19:41 and leaving at 19:59 with a visibly bulging tripod bag carried with both hands (`cctv-notes.md`, lines 10–11); (3) Zara's own camera EXIF metadata recording three indoor, flash-assisted photos (`IMG_4471.CR3`–`IMG_4479.CR3`) at `19:46`, `19:50`, and `19:56`—strictly inside the `19:42`–`19:58` entry window—contradicting her claim that she was shooting golden hour on the roof from 19:00 to 20:00 (when sunset was at `17:01` and roof camera R1 recorded her leaving at `17:16`) (`zara-photo-metadata.csv`, rows 2–8; `cctv-notes.md`, lines 3, 7–8); and (4) campus gate logs recording Zara exiting at `20:04` with a camera and large tripod bag, followed by home studio photos at `21:08` and `21:18` and her `21:20` message boasting of getting "the portfolio shot of my LIFE" (`gate-log.csv`, row 4; `zara-photo-metadata.csv`, rows 9–10; `group-chat.txt`, line 12). All other persons of interest (**Bilal**, **Hamza**, and **Sana**) are **cleared** of taking the trophy based on gate exit times, card logs, and CCTV observations, though several specific gaps remain to be confirmed before final disciplinary or legal action.

---

## Master Timeline

Every timestamped event across `case-files/` is sorted chronologically below. Objective system/camera/chat logs are tagged **RECORD**; assertions from witness statements are tagged **STATEMENT**.

| Date | Time | Type | Event & Details | Source Citation |
|---|---|---|---|---|
| 2026-11-25 | 14:12 | RECORD | Zara posts in Demo Day Crew chat that organisers refused her request to take the Golden Gemini trophy to her home studio for a product shoot. | `evidence/group-chat.txt`, line 3 |
| 2026-11-25 | 14:13 | RECORD | Zara writes: "Such a waste. That thing would make my whole portfolio." | `evidence/group-chat.txt`, line 4 |
| 2026-11-25 | 14:20 | RECORD | Hamza suggests shooting the trophy in the lab. | `evidence/group-chat.txt`, line 5 |
| 2026-11-25 | 14:21 | RECORD | Zara replies: "The lab lighting is terrible." | `evidence/group-chat.txt`, line 6 |
| 2026-11-26 | 16:02 | RECORD | Card `A-01` (Mr. Tariq) unlocks Lab 3. | `evidence/lab3-access-log.csv`, row 2 |
| 2026-11-26 | 16:35 | RECORD | Camera R1 captures a person with a camera and tripod bag going onto the CS block roof. | `evidence/cctv-notes.md`, line 7 |
| 2026-11-26 | 16:38 | RECORD | Zara's photo `IMG_4440.CR3` captured (ISO 100, f/8, no flash, GPS: CS block roof). | `evidence/zara-photo-metadata.csv`, row 2 |
| 2026-11-26 | 16:52 | RECORD | Zara's photo `IMG_4455.CR3` captured (ISO 100, f/8, no flash, GPS: CS block roof). | `evidence/zara-photo-metadata.csv`, row 3 |
| 2026-11-26 | 17:00 | STATEMENT | Zara claims she did not go into Lab 3 at any point after 17:00 (5 pm). | `statements/zara.md`, line 6 |
| 2026-11-26 | 17:01 | RECORD | Sunset in Lahore on Thursday 26 November 2026. | `evidence/cctv-notes.md`, line 3 |
| 2026-11-26 | 17:03 | RECORD | Zara's photo `IMG_4469.CR3` captured (ISO 200, f/5.6, no flash, GPS: CS block roof). | `evidence/zara-photo-metadata.csv`, row 4 |
| 2026-11-26 | 17:05 | RECORD | Bilal writes in group chat: "We deserved that trophy more than Team Nova. Someone should liberate it lol" | `evidence/group-chat.txt`, line 7 |
| 2026-11-26 | 17:06 | RECORD | Sana replies in group chat: "Bilal, go home." | `evidence/group-chat.txt`, line 8 |
| 2026-11-26 | 17:14 | RECORD | Zara's photo `IMG_4470.CR3` captured (ISO 400, f/4, no flash, GPS: CS block roof). | `evidence/zara-photo-metadata.csv`, row 5 |
| 2026-11-26 | 17:16 | RECORD | Camera R1 captures the same person with camera and tripod bag leaving the roof; roof door is not opened again that night. | `evidence/cctv-notes.md`, line 8 |
| 2026-11-26 | 17:29 | STATEMENT | Mr. Tariq states he photographed the display shelf for the inventory sheet and the trophy was present. | `statements/mr-tariq.md`, line 4 |
| 2026-11-26 | 17:31 | RECORD | Card `A-01` (Mr. Tariq) locks Lab 3. (Confirmed by Mr. Tariq's statement.) | `evidence/lab3-access-log.csv`, row 3; `statements/mr-tariq.md`, line 5 |
| 2026-11-26 | 17:32 | RECORD | Camera C2 captures Mr. Tariq leaving Lab 3 and checking the handle. | `evidence/cctv-notes.md`, line 9 |
| 2026-11-26 | 17:44 | RECORD | Zara messages Hamza in group chat: "Hamza are you still on campus? Need a small favour." | `evidence/group-chat.txt`, line 9 |
| 2026-11-26 | 17:45 | RECORD | Hamza replies in group chat: "At the reception desk, come by." | `evidence/group-chat.txt`, line 10 |
| 2026-11-26 | ~17:45 | STATEMENT | Hamza states Zara asked to borrow his card (`V-07`) to fetch her tripod from Lab 3 and he gave it to her. | `statements/hamza.md`, line 5 |
| 2026-11-26 | ~18:00 | STATEMENT | Hamza states he left campus around 6 pm and went straight home without returning. | `statements/hamza.md`, line 4 |
| 2026-11-26 | 18:02 | RECORD | Gate log records Hamza exiting campus (`OUT`) with a backpack. | `evidence/gate-log.csv`, row 2 |
| 2026-11-26 | 18:10 | RECORD | Gate log records Bilal exiting campus (`OUT`) with no bag. (Matches Bilal's ~6:10 pm departure claim.) | `evidence/gate-log.csv`, row 3; `statements/bilal.md`, line 5 |
| 2026-11-26 | ~19:00–20:00 | STATEMENT | Zara claims she went to the CS block roof after the ceremony and shot golden hour from ~7 pm to 8 pm. | `statements/zara.md`, line 5 |
| 2026-11-26 | 19:30–20:15 | STATEMENT | Bilal claims he was on a video call with his supervisor, Dr. Ayesha, from home. | `statements/bilal.md`, line 6 |
| 2026-11-26 | 19:35 | RECORD | Bilal messages group chat: "On a call with Dr. Ayesha till 8ish, do not ping me." | `evidence/group-chat.txt`, line 11 |
| 2026-11-26 | 19:41 | RECORD | Camera C2 captures a person in a hooded jacket (face not visible) walking to Lab 3 with a camera strap around neck and a flat, nearly empty tripod bag on shoulder. | `evidence/cctv-notes.md`, line 10 |
| 2026-11-26 | 19:42 | RECORD | Card `V-07` (issued to Hamza) logs `ENTRY` at Lab 3. | `evidence/lab3-access-log.csv`, row 4 |
| 2026-11-26 | 19:46 | RECORD | Zara's photo `IMG_4471.CR3` captured (ISO 3200, f/1.8, flash yes, no GPS / indoors). | `evidence/zara-photo-metadata.csv`, row 6 |
| 2026-11-26 | 19:50 | RECORD | Zara's photo `IMG_4474.CR3` captured (ISO 3200, f/1.8, flash yes, no GPS / indoors). | `evidence/zara-photo-metadata.csv`, row 7 |
| 2026-11-26 | 19:56 | RECORD | Zara's photo `IMG_4479.CR3` captured (ISO 3200, f/1.8, flash yes, no GPS / indoors). | `evidence/zara-photo-metadata.csv`, row 8 |
| 2026-11-26 | 19:58 | RECORD | Card `V-07` logs `EXIT` from Lab 3. | `evidence/lab3-access-log.csv`, row 5 |
| 2026-11-26 | 19:59 | RECORD | Camera C2 captures the same hooded person leaving Lab 3; the tripod bag is now visibly bulging and carried with both hands. | `evidence/cctv-notes.md`, line 11 |
| 2026-11-26 | >20:00 | STATEMENT | Zara claims she left campus "a little after 8 pm" and went home. | `statements/zara.md`, line 7 |
| 2026-11-26 | 20:04 | RECORD | Gate log records Zara exiting campus (`OUT`) with a camera and a large tripod bag. | `evidence/gate-log.csv`, row 4 |
| 2026-11-26 | ~21:00 | STATEMENT | Sana states she was working in the library until about 9 pm. | `statements/sana.md`, line 4 |
| 2026-11-26 | 21:08 | RECORD | Zara's photo `IMG_4480.CR3` captured (ISO 100, f/11, flash yes, GPS: Johar Town / home). | `evidence/zara-photo-metadata.csv`, row 9 |
| 2026-11-26 | 21:14 | RECORD | Camera C2 captures a woman with a small handbag walking to the Lab 3 door. | `evidence/cctv-notes.md`, line 12 |
| 2026-11-26 | 21:15 | RECORD | Card `S-02` (Sana) logs `ENTRY` at Lab 3. (Matches Sana's ~9:15 pm statement; she reports seeing the shelf already empty.) | `evidence/lab3-access-log.csv`, row 6; `statements/sana.md`, lines 5–6 |
| 2026-11-26 | 21:17 | RECORD | Card `S-02` logs `EXIT` from Lab 3; Camera C2 captures the same woman leaving holding a charger cable and nothing else. | `evidence/lab3-access-log.csv`, row 7; `evidence/cctv-notes.md`, line 13 |
| 2026-11-26 | 21:18 | RECORD | Zara's photo `IMG_4492.CR3` captured (ISO 100, f/11, flash yes, GPS: Johar Town / home). | `evidence/zara-photo-metadata.csv`, row 10 |
| 2026-11-26 | 21:20 | RECORD | Zara messages group chat: "Just got the portfolio shot of my LIFE. Will explain tomorrow." | `evidence/group-chat.txt`, line 12 |
| 2026-11-26 | 21:25 | RECORD | Gate log records Sana exiting campus (`OUT`) with a small handbag. | `evidence/gate-log.csv`, row 5 |
| 2026-11-27 | 08:05 | RECORD | Gate log records Zara entering campus (`IN`) with a camera bag only. | `evidence/gate-log.csv`, row 6 |
| 2026-11-27 | ~08:20 | STATEMENT | Mr. Tariq states the receptionist showed him volunteer card `V-07` from the lost-and-found box before he went upstairs. *(Conflicts slightly with his `08:31` gate arrival.)* | `statements/mr-tariq.md`, line 7 |
| 2026-11-27 | 08:31 | RECORD | Gate log records Mr. Tariq entering campus (`IN`) with nothing carried. | `evidence/gate-log.csv`, row 7 |
| 2026-11-27 | 08:44 | RECORD | Card `A-01` (Mr. Tariq) unlocks Lab 3; Mr. Tariq reports the display shelf is empty. | `evidence/lab3-access-log.csv`, row 8; `statements/mr-tariq.md`, line 6 |
| 2026-11-27 | 08:45 | RECORD | Case LGU-001 formally reported by Mr. Tariq. | `00-case-brief.md`, lines 3–5 |
| 2026-11-27 | 08:50 | RECORD | Mr. Tariq messages group chat: "Has anyone moved the trophy from Lab 3? Please reply urgently." | `evidence/group-chat.txt`, line 13 |
| 2026-11-27 | 09:10 | RECORD | Statement taken from Mr. Tariq. | `statements/mr-tariq.md`, line 2 |
| 2026-11-27 | 09:25 | RECORD | Statement taken from Sana. | `statements/sana.md`, line 2 |
| 2026-11-27 | 09:40 | RECORD | Statement taken from Hamza. | `statements/hamza.md`, line 2 |
| 2026-11-27 | 09:55 | RECORD | Statement taken from Bilal. | `statements/bilal.md`, line 2 |
| 2026-11-27 | 10:00 | RECORD | Scheduled handover time for the Golden Gemini trophy to Team Nova. | `00-case-brief.md`, lines 9–10 |
| 2026-11-27 | 10:05 | RECORD | Statement taken from Zara. | `statements/zara.md`, line 2 |

---

## Claims Audit & Contradictions

### Per-Person Claim Audit

1. **Zara** (`statements/zara.md`):
   - "Hamza offered me his card but I did not need it and I never took it. My tripod was with me all day." (`zara.md`, line 4) — **Contradicted**: Zara messaged Hamza at `17:44` asking for a favour and he told her to come to reception at `17:45` (`group-chat.txt`, lines 9–10); Hamza states she borrowed `V-07` specifically claiming she left her tripod in Lab 3 (`hamza.md`, line 5); `V-07` opened Lab 3 at `19:42` while Zara was on campus (`lab3-access-log.csv`, row 4) and Hamza had already exited at `18:02` (`gate-log.csv`, row 2).
   - "After the ceremony I went up to the roof of the CS block. I was shooting golden hour from about 7 pm until 8 pm." (`zara.md`, line 5) — **Contradicted**: Sunset was `17:01` (`cctv-notes.md`, line 3); R1 shows her entering the roof at `16:35`, leaving at `17:16`, and the roof door never opening again (`cctv-notes.md`, lines 7–8); her roof photos are timestamped `16:38`–`17:14`, whereas `19:46`–`19:56` photos were shot indoors (`zara-photo-metadata.csv`, rows 2–8).
   - "I did not go into Lab 3 at any point after 5 pm." (`zara.md`, line 6) — **Contradicted**: `V-07` entered Lab 3 at `19:42` and exited at `19:58` (`lab3-access-log.csv`, rows 4–5); C2 shows a hooded person with a camera strap and tripod bag entering at `19:41` and leaving with a bulging tripod bag at `19:59` (`cctv-notes.md`, lines 10–11); Zara's own camera recorded 3 indoor photos at `19:46`, `19:50`, and `19:56` (`zara-photo-metadata.csv`, rows 6–8); Zara exited the campus gate 5 minutes later at `20:04` (`gate-log.csv`, row 4).
   - "I left campus a little after 8 pm and went home." (`zara.md`, line 7) — **Confirmed**: Exited campus gate at `20:04` (`gate-log.csv`, row 4) and took photos at Johar Town (home) at `21:08` and `21:18` (`zara-photo-metadata.csv`, rows 9–10).
   - "I think the trophy is beautiful, but I have nothing to do with it going missing." (`zara.md`, line 8) — **Contradicted**: Circumstantially and physically contradicted by the `19:41`–`19:59` C2 empty-to-bulging tripod bag sequence, `V-07` entry, `20:04` gate exit with a large tripod bag, `25/11` motive messages, and `21:20` portfolio shot boast.

2. **Bilal** (`statements/bilal.md`):
   - "Yes, I was annoyed that we came second. The message I sent in the group chat was a joke." (`bilal.md`, line 4) — **Unverifiable** (state of mind / intent cannot be verified from logs, though no physical record links him to Lab 3 after closing).
   - "I left campus at about 6:10 pm on Thursday." (`bilal.md`, line 5) — **Confirmed**: Gate log shows `Bilal, OUT, no bag` at `18:10` (`gate-log.csv`, row 3).
   - "From 7:30 pm to about 8:15 pm I was on a video call with my project supervisor, Dr. Ayesha, from home. She can confirm it." (`bilal.md`, line 6) — **Unverifiable** (corroborated at `19:35` by his own chat message in `group-chat.txt`, line 11, and physically plausible after an `18:10` exit, but no Dr. Ayesha statement or call log is in `evidence/`).
   - "I do not have a card for Lab 3 and I have never had one." (`bilal.md`, line 7) — **Confirmed**: `card-registry.csv` lists no card for Bilal (rows 2–5) and `00-case-brief.md` records `Card: none` (line 18).

3. **Hamza** (`statements/hamza.md`):
   - "I left campus at about 6 pm on Thursday and went straight home. I did not come back." (`hamza.md`, line 4) — **Confirmed** for campus departure (`gate-log.csv`, row 2: `18:02, Hamza, OUT, backpack`) and no re-entry appears in `gate-log.csv` or `lab3-access-log.csv` (going straight home is **unverifiable** off-campus).
   - "At about 5:45 pm Zara told me she had left her tripod in Lab 3 and asked to borrow my card to fetch it. I gave it to her. She said she would return it on Friday morning." (`hamza.md`, line 5) — **Confirmed in part / Unverifiable in part**: `group-chat.txt` lines 9–10 confirm Zara asked Hamza for a favour at `17:44` and he told her to come to reception at `17:45`; `V-07` was later used at `19:42`–`19:58` after Hamza left at `18:02`. The exact verbal excuse and physical handoff were not witnessed on a record.
   - "I have not seen the card since." (`hamza.md`, line 6) — **Unverifiable**, though consistent with `V-07` turning up in the lost-and-found box by Friday morning (`mr-tariq.md`, line 7).
   - "I had no reason to take the trophy. I was not on any team." (`hamza.md`, line 7) — **Confirmed** as to role (`card-registry.csv`, row 4: Event volunteer; `00-case-brief.md`, line 20).

4. **Sana** (`statements/sana.md`):
   - "I was working in the library until about 9 pm on Thursday." (`sana.md`, line 4) — **Unverifiable** (no library logs or library CCTV are included in `evidence/`).
   - "At about 9:15 pm I used my card (S-02) to go into Lab 3 and collect my laptop charger from the front desk. I was inside for two minutes at most." (`sana.md`, line 5) — **Confirmed**: `lab3-access-log.csv` rows 6–7 record `S-02` `ENTRY` at `21:15` and `EXIT` at `21:17`; `cctv-notes.md` lines 12–13 record a woman with a small handbag entering at `21:14` and leaving at `21:17` holding only a charger cable.
   - "I noticed the display shelf was empty. I assumed the organisers had moved the trophy somewhere safe for the night, so I did not report it." (`sana.md`, line 6) — **Consistent / Unverifiable** (the trophy had already been removed at `19:42`–`19:58`, making an empty shelf at `21:15` accurate; her mental assumption is unverifiable).
   - "I left campus straight afterwards." (`sana.md`, line 7) — **Confirmed**: `gate-log.csv` row 5 records `Sana, OUT, small handbag` at `21:25` (8 minutes after exiting Lab 3).

5. **Mr. Tariq** (`statements/mr-tariq.md`):
   - "I photographed the display shelf for the inventory sheet at 17:29 on Thursday. The trophy was there." (`mr-tariq.md`, line 4) — **Unverifiable** (the inventory photograph is not in `evidence/`).
   - "I locked Lab 3 with my card (A-01) at 17:31 and went home." (`mr-tariq.md`, line 5) — **Confirmed** for locking Lab 3 (`lab3-access-log.csv`, row 3: `17:31, A-01, LOCK`; `cctv-notes.md`, line 9: `17:32` leaving Lab 3 and checking handle); his campus gate exit is not recorded in `gate-log.csv`.
   - "On Friday I unlocked the lab at 08:44. The shelf was empty." (`mr-tariq.md`, line 6) — **Confirmed** for unlock (`lab3-access-log.csv`, row 8: `08:44, A-01, UNLOCK`).
   - "At about 08:20 on Friday, before I went upstairs, the receptionist showed me a volunteer card that someone had dropped in the lost-and-found box overnight. It was card V-07." (`mr-tariq.md`, line 7) — **Contradicted on time / Unverifiable on discovery**: `gate-log.csv` row 7 logs Mr. Tariq entering campus (`IN`) at `08:31`, meaning he could not have been at reception at `08:20` unless his time estimate ("about 08:20") was ~15 minutes off or the gate/statement clock differed.
   - "Only cards in the registry can open Lab 3 after hours." (`mr-tariq.md`, line 8) — **Confirmed**: `card-registry.csv` rows 2–5 (`valid_after_hours` = `yes` only for `A-01`, `S-02`, `V-07`) and undamaged lock (`00-case-brief.md`, line 13).

### Contradictions Table

| Person | Statement Claim & Citation | Contradicting Record(s) & Citation | Significance |
|---|---|---|---|
| Zara | "Hamza offered me his card but I did not need it and I never took it. My tripod was with me all day." (`statements/zara.md`, line 4) | Zara asks Hamza for a favour at `17:44`; Hamza says "At the reception desk, come by" at `17:45` (`evidence/group-chat.txt`, lines 9–10). Card `V-07` opens Lab 3 at `19:42` (`evidence/lab3-access-log.csv`, row 4) after Hamza exited campus at `18:02` (`evidence/gate-log.csv`, row 2). | Establishes deceptive concealment of card acquisition and use of `V-07`. |
| Zara | "After the ceremony I went up to the roof of the CS block. I was shooting golden hour from about 7 pm until 8 pm." (`statements/zara.md`, line 5) | Sunset in Lahore was `17:01` (`evidence/cctv-notes.md`, line 3). Camera R1 shows the photographer entered the roof at `16:35`, exited at `17:16`, and the roof door never opened again (`evidence/cctv-notes.md`, lines 7–8). Photos `IMG_4440`–`IMG_4470` are roof shots at `16:38`–`17:14`; `19:46`–`19:56` photos have `no GPS (indoors)` (`evidence/zara-photo-metadata.csv`, rows 2–8). | Completely fabricates a roof alibi during the exact `19:41`–`19:59` crime window. |
| Zara | "I did not go into Lab 3 at any point after 5 pm." (`statements/zara.md`, line 6) | `V-07` enters Lab 3 at `19:42` and exits at `19:58` (`evidence/lab3-access-log.csv`, rows 4–5). Camera C2 sees a hooded person with camera strap and flat tripod bag enter at `19:41` and exit at `19:59` with a visibly bulging tripod bag (`evidence/cctv-notes.md`, lines 10–11). Zara's camera takes 3 indoor flash photos at `19:46`, `19:50`, `19:56` (`evidence/zara-photo-metadata.csv`, rows 6–8), and Zara exits the gate at `20:04` with a large tripod bag (`evidence/gate-log.csv`, row 4). | Directly places Zara inside Lab 3 with the bulging tripod bag at the exact time of removal. |
| Zara | "I have nothing to do with it going missing." (`statements/zara.md`, line 8) | Combination of `25/11` motive chat (`evidence/group-chat.txt`, lines 3–6), `19:41`–`19:59` Lab 3 entry/bulging bag (`evidence/cctv-notes.md`, lines 10–11; `evidence/lab3-access-log.csv`, rows 4–5), `20:04` gate exit (`evidence/gate-log.csv`, row 4), home studio EXIF (`evidence/zara-photo-metadata.csv`, rows 9–10), and `21:20` boast (`evidence/group-chat.txt`, line 12). | Breaks general denial of involvement. |
| Mr. Tariq | "At about 08:20 on Friday, before I went upstairs, the receptionist showed me a volunteer card..." (`statements/mr-tariq.md`, line 7) | Gate log records Mr. Tariq arriving at campus (`IN`) at `08:31` (`evidence/gate-log.csv`, row 7). | Likely an approximate-time misstatement (`~08:20` vs `~08:35` before unlocking at `08:44`); does not affect the Thursday night theft window. |

---

## Lab 3 Removal Window & Physical Presence Analysis

1. **Baseline Bounds (`17:29` Thursday – `08:44` Friday)**:
   - Mr. Tariq states the trophy was on the display shelf at `17:29` (`statements/mr-tariq.md`, line 4), and locked Lab 3 with `A-01` at `17:31`, verified by C2 at `17:32` (`evidence/lab3-access-log.csv`, row 3; `evidence/cctv-notes.md`, line 9).
   - At `08:44` on Friday, `A-01` unlocked Lab 3 and the shelf was empty (`evidence/lab3-access-log.csv`, row 8; `statements/mr-tariq.md`, line 6).
2. **Upper Bound Narrowed to `21:15` Thursday**:
   - Sana entered Lab 3 with `S-02` at `21:15`–`21:17` (`evidence/lab3-access-log.csv`, rows 6–7) and reported the shelf was already empty (`statements/sana.md`, line 6). Camera C2 corroborates that she exited at `21:17` carrying only a small handbag and a charger cable (`evidence/cctv-notes.md`, lines 12–13), and exited campus at `21:25` (`evidence/gate-log.csv`, row 5).
3. **Exact Removal Window (`19:42`–`19:58` Thursday)**:
   - Between `17:31` (lock) and `21:15` (`S-02`), there was **only one** access event in Lab 3 (`evidence/lab3-access-log.csv`, rows 4–5): card `V-07` entered at **`19:42`** and exited at **`19:58`**. Because the door and lock were undamaged (`00-case-brief.md`, line 13) and only registry cards open Lab 3 after hours (`evidence/card-registry.csv`), the trophy could only have left Lab 3 during **`19:42`–`19:58`** (or, hypothetically, via an unlogged door bypass/staff master key before `21:15`, for which there is zero evidence—while C2 explicitly captures a visibly bulging tripod bag leaving at `19:59`).
4. **Who Could Have Been There (Alibi Physical Feasibility)**:
   - **Zara**: Physically **possible and confirmed by records**. Left roof at `17:16`, met Hamza at reception ~`17:45`, remained on campus past `19:42`–`19:58`, took 3 indoor photos (`19:46`, `19:50`, `19:56`), exited gate at `20:04` (5 minutes after C2 `19:59`), and reached Johar Town home by `21:08` (64 minutes travel). Her claimed `19:00`–`20:00` golden hour roof shoot is **physically impossible** given sunset at `17:01` and R1 showing the roof door stayed shut after `17:16`.
   - **Bilal**: **Not on campus** after `18:10` (`gate-log.csv`, row 3, no bag); no re-entry logged; no Lab 3 card; `19:35` message places him on a video call from home (physically possible 80 minutes after an `18:10` departure).
   - **Hamza**: **Not on campus** after `18:02` (`gate-log.csv`, row 2); no re-entry logged; handed `V-07` at reception ~`17:45`.
   - **Sana**: On campus in the library until ~`21:00`, then entered Lab 3 for 2 minutes at `21:15`–`21:17`—**after** the trophy was removed at `19:42`–`19:58`—and carried nothing large enough to hide a trophy on C2 or at the `21:25` gate exit.

---

## Suspect-by-Suspect Assessment

| Suspect | Status | Confidence | Chance to Steal | Summary Assessment |
|---|---|---|---|---|
| **Zara** (Event Photographer) | **Implicated** | **95%** | **95%** | Strongest motive, exclusive card-and-gear match inside `19:42`–`19:58`, and three major lies contradicted by logs, CCTV, and her own EXIF metadata. |
| **Hamza** (Event Volunteer) | **Cleared** *(of theft)* | **95%** | **3%** | Card `V-07` was issued to him, but gate logs confirm he left campus at `18:02` after Zara asked him for a favour at `17:44`–`17:45`. No motive or return to campus. |
| **Bilal** (Team Orbit Lead) | **Cleared** | **95%** | **1%** | Expressed annoyance at coming second (`17:05`), but had no card, exited campus at `18:10` with no bag, and never re-entered. |
| **Sana** (Student Lab Assistant) | **Cleared** | **98%** | **1%** | Entered Lab 3 at `21:15`–`21:17` with `S-02`, but C2 and gate logs confirm she left empty-handed except for a small handbag and charger cable after the `19:42`–`19:58` theft. |

### 1. Zara (Event Photographer) — **Implicated (95% confidence)**
- **Opportunity**: Remained on campus until `20:04` (`gate-log.csv`, row 4). Her camera took indoor flash photos (`IMG_4471.CR3`–`IMG_4479.CR3`) at `19:46`, `19:50`, and `19:56` (`zara-photo-metadata.csv`, rows 6–8), inside the exact `19:42`–`19:58` Lab 3 entry window.
- **Means**: Acquired Hamza's after-hours card `V-07` around `17:45` (`group-chat.txt`, lines 9–10; `hamza.md`, line 5; `card-registry.csv`, row 4), and carried a large tripod bag capable of concealing the trophy (`cctv-notes.md`, lines 10–11; `gate-log.csv`, row 4). Returned to campus at `08:05` Friday (`gate-log.csv`, row 6), prior to `V-07` being found in the lost-and-found box.
- **Motive**: Explicitly asked organisers on 25 November to take the Golden Gemini trophy to her home studio for a portfolio product shoot, complained that lab lighting was terrible, and wrote "That thing would make my whole portfolio" (`group-chat.txt`, lines 3–6). At `21:20` on 26 November—immediately after `21:08` and `21:18` home studio shots (`ISO 100`, `f/11`, `flash: yes`)—she posted: "Just got the portfolio shot of my LIFE. Will explain tomorrow" (`zara-photo-metadata.csv`, rows 9–10; `group-chat.txt`, line 12).
- **Contradictions**: Three direct contradictions with records (denying taking `V-07`, claiming a `19:00`–`20:00` golden hour roof shoot after `17:01` sunset and `17:16` R1 exit, and denying entering Lab 3 after `17:00`).

### 2. Hamza (Event Volunteer) — **Cleared (95% confidence)**
- **Opportunity**: Left campus at `18:02` (`gate-log.csv`, row 2) with no recorded return. Absent during the `19:42`–`19:58` window.
- **Means**: Issued card `V-07` (`card-registry.csv`, row 4), which opened Lab 3 at `19:42`, but records align with his claim that Zara sought him at reception at `17:44`–`17:45` (`group-chat.txt`, lines 9–10) before his `18:02` exit.
- **Motive**: None identified; temporary volunteer not competing on any team (`00-case-brief.md`, line 20; `hamza.md`, line 7).
- **Contradictions**: None against objective records.

### 3. Bilal (Team Orbit Lead) — **Cleared (95% confidence)**
- **Opportunity**: Left campus at `18:10` with no bag (`gate-log.csv`, row 3) and no recorded re-entry.
- **Means**: Held no Lab 3 access card (`00-case-brief.md`, line 18; `card-registry.csv`).
- **Motive**: Annoyed at placing second and joked at `17:05` that "Someone should liberate it lol" (`group-chat.txt`, line 7; `bilal.md`, line 4).
- **Contradictions**: None against objective records (his `19:30`–`20:15` call with Dr. Ayesha remains unverified externally).

### 4. Sana (Student Lab Assistant) — **Cleared (98% confidence)**
- **Opportunity**: Entered Lab 3 at `21:15`–`21:17`, ~77 minutes after the `19:42`–`19:58` `V-07` visit.
- **Means**: Held card `S-02` (`card-registry.csv`, row 3), but carried only a small handbag (`cctv-notes.md`, line 12; `gate-log.csv`, row 5) and C2 confirms she left holding only a charger cable and nothing else (`cctv-notes.md`, line 13).
- **Motive**: None identified.
- **Contradictions**: None.

*(Note on Mr. Tariq: Lab attendant with `A-01`; locked Lab 3 at `17:31`–`17:32`, unlocked at `08:44`, and reported the theft at `08:45`. No motive or Lab 3 re-entry; cleared as reporting witness, with only a minor ~11-minute discrepancy between his `~08:20` estimate for viewing `V-07` at reception and his `08:31` gate arrival.)*

---

## What I Still Do Not Know

1. **Visual identification on C2**: The hooded person on Camera C2 at `19:41` and `19:59` had their face obscured (`cctv-notes.md`, line 10).
2. **Contents of Zara's actual RAW image files**: We have EXIF metadata (`zara-photo-metadata.csv`), not the image pixels of `IMG_4471.CR3`–`IMG_4479.CR3` (Lab 3 indoors?) or `IMG_4480.CR3`–`IMG_4492.CR3` (do they depict the Golden Gemini trophy in Johar Town?).
3. **Reception CCTV and lost-and-found chain of custody**: There is no camera record confirming Hamza handing `V-07` to Zara at `17:45`, nor showing who dropped `V-07` into the lost-and-found box overnight/morning (`mr-tariq.md`, line 7)—including whether Zara dropped it after arriving at `08:05` (`gate-log.csv`, row 6).
4. **Current location and intent regarding the trophy**: Whether the trophy is currently at Zara's home studio in Johar Town and whether she intended to return it Friday morning ("Will explain tomorrow", `group-chat.txt`, line 12) or keep it.
5. **External alibi verification**: Dr. Ayesha has not been contacted to verify Bilal's `19:30`–`20:15` video call (`bilal.md`, line 6), and no library logs confirm Sana's location before `21:14` (`sana.md`, line 4).
6. **Missing supporting records**: Mr. Tariq's `17:29` inventory photo (`mr-tariq.md`, line 4), Mr. Tariq's Thursday evening gate `OUT` entry (`gate-log.csv` has no `OUT` row for him), and the receptionist's own statement regarding `V-07` (`mr-tariq.md`, line 7 vs. `08:31` gate arrival) are absent from `case-files/`.

---

## Next Steps to Confirm the Verdict

1. **Inspect Zara's camera card / photos (`IMG_4471.CR3`–`IMG_4492.CR3`)** with consent or disciplinary authority to confirm whether the `19:46`–`19:56` photos show Lab 3 and the `21:08`–`21:18` photos show the Golden Gemini trophy in her Johar Town studio.
2. **Recover the trophy from Zara / her Johar Town studio** and confront her with the `19:42`–`19:58` `V-07` log, `17:01` sunset/R1 roof log, and `19:46`–`19:56` EXIF timestamps.
3. **Interview the reception desk staff and check reception/lobby CCTV** for Thursday `17:45` (to confirm the `V-07` handoff) and Thursday night–Friday `08:31` (to verify who dropped `V-07` in the lost-and-found box and clarify Mr. Tariq's `08:20` vs `08:31` arrival timing).
4. **Contact Dr. Ayesha** to confirm Bilal's `19:30`–`20:15` video call, and pull **Mr. Tariq's `17:29` inventory photo** plus **Thursday gate-out logs** for completeness.
