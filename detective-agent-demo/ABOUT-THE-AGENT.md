# The Great Detective: what you are building, in simple words

## What the agent is

The Great Detective is an AI investigator that lives inside Antigravity.

You give it a folder of case files: witness statements, a door log, a gate log,
camera notes, a group chat and photo details. It reads everything, compares what
people **said** with what the records **show**, finds the lies, and tells you who
did it and how sure it is.

Then it builds a clickable evidence board, like the pin-board with red string
you see in detective films, and tests that board in a browser by itself.

You do not write any code. You build it with three things:

| Part | What it is | In plain words |
|---|---|---|
| A **rule** | Standing instructions the agent always follows | "Never accuse anyone without proof. Always show where each fact came from." |
| A **workflow** | A saved procedure you start by typing `/crack-case` | The step-by-step method a detective follows, saved so it runs the same way every time |
| A **case** | A folder of files | The mystery to solve |

## The case it solves

**Case LGU-001: The Vanishing Trophy.**

The "Golden Gemini" trophy was locked in Lab 3 on Thursday evening. On Friday
morning it was gone. Nothing was broken. Four people had a reason or a way to
take it:

- **Bilal**, who leads the team that came second, and joked about "liberating" the trophy
- **Sana**, the lab assistant, whose card opened the lab that night
- **Hamza**, a volunteer, whose card also opened the lab that night
- **Zara**, the event photographer, who wanted the trophy for a photoshoot

One of them is not telling the truth. The answer is not written in any single
file. It only appears when you put several files side by side, which is exactly
the kind of work an agent is good at.

## What the agent does, step by step

1. **Reads** every statement and every piece of evidence.
2. **Builds a timeline** of the whole evening, minute by minute.
3. **Checks every claim** against the records and marks it confirmed, contradicted or impossible to check.
4. **Names the culprit**, with the evidence, a confidence score, and a list of what it still does not know.
5. **Builds the evidence board** as a web page: timeline, suspect cards, red strings and a "Reveal the culprit" button.
6. **Tests the board** in a real browser and hands back a recording as proof.

## Why the audience will find it intriguing

- **They play along.** Before the agent starts, the audience votes for a suspect in the chat. Everyone now wants to know if they were right.
- **The obvious suspect is wrong.** The person with the loudest motive is a red herring, so the reveal is a real surprise.
- **It is set on their own campus.** Lab 3, card swipes, a group chat, a Demo Day trophy. It feels like something that could happen to them.
- **They watch the agent think.** The plan, the timeline and the contradictions appear on screen. It is not a magic answer; they can follow the reasoning.
- **It ends with something they can click.** The evidence board and the "Reveal the culprit" button give the demo a proper finale.
- **It admits what it does not know.** The agent lists the gaps in its own case, which is more convincing than false certainty.
- **No coding needed.** Anyone in the audience, from any semester, can build the same thing with their own credits straight after.

## Why it fits the theme

The invitation asks: *"What if you could build an AI agent that thinks,
investigates, connects clues, and cracks the case?"* This agent does those four
things, in that order.

| The theme says | What the agent does |
|---|---|
| **Thinks** | Writes a plan in Planning mode before it touches anything |
| **Investigates** | Reads every file in the case folder |
| **Connects clues** | Cross-checks statements against logs and finds the contradictions |
| **Cracks the case** | Names the culprit with evidence and a confidence score |

It also matches the board's three words, **Investigate, Build, Solve**: the agent
investigates the files, builds the evidence board, and solves the case.

## Why it is a good way to teach Antigravity

Every feature from the talk shows up in the demo, in a natural order:

| What you taught on the slides | Where it appears in the demo |
|---|---|
| Open a folder first | The case-files workspace |
| Rules | The detective's discipline |
| Workflows and slash commands | `/crack-case` |
| Planning mode | The agent plans the investigation before running it |
| Reviewing and commenting on the plan | You add one comment before approving |
| Artifacts | The task list, the plan and the walkthrough |
| Staying in one conversation | The board is built in the same chat as the investigation |
| The browser agent | It tests the evidence board and records it |
| Iterating | If the first verdict is weak, you ask it to re-check |

## The one-line pitch

"We give an AI a folder of clues and a detective's discipline, and it tells us
who took the trophy, shows its proof, and builds the evidence board to present
it."

## What the audience should take away

A detective agent is not a special product. It is an ordinary agent plus three
habits: **plan first, cite your evidence, and say what you do not know.** The
same recipe works for a bug in an app, a claim to fact-check, or a spreadsheet
with numbers that do not add up.

---

The answer to the case is in `solution-speaker-only.md`. The step-by-step build
is in `README.md`.
