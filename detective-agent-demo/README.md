# Build "The Great Detective" agent in Antigravity

A live-demo script for the Antigravity Agent Buildathon. In about 15 minutes you
turn a plain Antigravity agent into a detective that reads a case file, finds the
contradictions, names the culprit with evidence, and builds an interactive
evidence board.

No API keys and no coding are needed. Everything is done with prompts, one rule
and one workflow.

```
detective-agent-demo/
├── README.md                  <- this script
├── solution-speaker-only.md   <- the answer; keep it out of the workspace
└── workspace/                 <- OPEN THIS FOLDER in Antigravity
    └── case-files/
        ├── 00-case-brief.md
        ├── statements/        (5 witness statements)
        └── evidence/          (door log, card registry, gate log, CCTV notes, group chat, photo metadata)
```

> Menu names below follow the Antigravity tutorials this talk is based on. The
> interface changes between versions, so if a menu is not where this says, use
> the fallback prompt given in that step.

---

## Before you go live (5 minutes)

1. Open Antigravity and sign in with your Google account.
2. Open the folder `detective-agent-demo/workspace` and click **Yes, I trust the authors**.
3. Pick your model and check its quota in Settings. If a model runs out mid-demo, switch to another one.
4. Set the conversation to **Planning** mode.
5. In Settings, set the review policy so the agent **asks for review** (not "always proceed"). The audience should see you approve the plan.
6. Keep `solution-speaker-only.md` open in a separate window that you are not sharing.
7. Do one dry run if you have time, then delete `case-report.md` and the `evidence-board/` folder so the live run starts clean.

---

## Step 0 · Show the crime scene (1 min)

Open `case-files/00-case-brief.md` and read the summary aloud. Click through one
statement and one evidence file so people see it is plain text and CSV.

**Say:** "Nothing here is special. It is a folder of files. The agent is about to
read all of it faster than any of us."

---

## Step 1 · Give the agent a detective's discipline: a Rule (2 min)

Open the three-dots menu, then **Customizations**, then **Rules**, and add a new
**workspace** rule called `detective-discipline`. Paste this:

```text
You are The Great Detective, an investigator working the case in case-files/.

- Read every file in case-files/ before you form a view.
- Every claim you make must cite its source as (file name, row or line).
- Separate RECORDS (logs, registries, camera notes) from STATEMENTS (what people say). Records outrank statements.
- Actively look for contradictions between statements and records, and list each one.
- Never name a culprit without at least two independent pieces of evidence.
- Give every suspect a status: cleared, unresolved or implicated, with a confidence percentage.
- Always end with a section called "What I still do not know".
- Do not invent evidence. If a fact is missing, say it is missing.
- Use only case-files/ as evidence. If you add general knowledge, label it as general knowledge.
```

**Fallback prompt** if you cannot find the menu:

```text
Create a workspace rule named detective-discipline with exactly the following content, and confirm where you saved it: <paste the rule>
```

**Say:** "A rule is always on. Every answer from now on has to cite its evidence."

---

## Step 2 · Save the investigation as a Workflow (2 min)

In **Customizations**, then **Workflows**, create a workflow called `crack-case`.
Paste this:

```text
Investigate the case in case-files/ using these steps.

1. Read case-files/00-case-brief.md, then every file in statements/ and evidence/.
2. Build one timeline of every timestamped event, sorted by time, each with its source.
3. For each person, list what they claim. Check every claim against the records and mark it confirmed, contradicted or unverifiable.
4. Work out the window in which the trophy could have left Lab 3, and who could have been there.
5. Assess each suspect on opportunity, means, motive and contradictions.
6. Write case-report.md with: a one-paragraph verdict, the timeline table, a contradictions table, a suspect-by-suspect assessment with confidence, "What I still do not know", and next steps to confirm the verdict.
7. Stop and show me the report. Do not build anything else yet.
```

**Fallback prompt:**

```text
Create a workspace workflow named crack-case that I can run with /crack-case, with exactly this content: <paste the workflow>
```

**Say:** "A workflow is a saved procedure. I trigger it with a slash, and anyone
on my team gets the same investigation every time."

---

## Step 3 · Run the investigation in Planning mode (4 min)

In the chat, make sure **Planning** is selected, then type:

```text
/crack-case
```

1. The agent produces an **implementation plan**. Open it and read it aloud for 30 seconds.
2. Add one inline comment on the plan, to show how review works:

   ```text
   Also check whether each alibi is physically possible at the stated time.
   ```

3. Submit the comment, then approve the plan.
4. While it works, point at the **task list** ticking off.
5. When it stops, open `case-report.md`. Read out the verdict, two contradictions and the "What I still do not know" section.

Ask the audience how many of them voted for the right suspect on the slide.

**Say:** "Notice it did not just accuse someone. It cited the file and row for
every step, and it told us what it could not prove."

If its verdict differs from `solution-speaker-only.md`, do not hide it. Ask it:

```text
Which records support your verdict, and which contradict it? Re-check the door log against the photo metadata and the roof camera.
```

That is the "iterate, do not expect one shot" lesson, live.

---

## Step 4 · Build the evidence board (4 min)

Stay in the same conversation, so the agent keeps its context. Send:

```text
Now build an interactive evidence board for this case as a single file: evidence-board/index.html. Use plain HTML, CSS and JavaScript only, with no build step and no external libraries.

Design: a dark detective pin-board. Paper cards pinned to it, joined by red string.

It must have:
1. A horizontal timeline of Thursday evening with every event from case-report.md. Clicking an event shows its source file.
2. One card per suspect with their claim and status (cleared, unresolved or implicated). Clicking a card highlights the timeline events and the red strings connected to that suspect.
3. A "Contradictions" panel listing each statement next to the record that breaks it.
4. A "Reveal the culprit" button. The verdict stays hidden until it is clicked, then shows the name, the confidence and the three strongest pieces of evidence.

Take all content from case-report.md. Do not add facts that are not in the case files.
```

Review the plan, approve it, and let it build.

**Say:** "Same loop again: describe, plan, review, execute. This time the output
is an app."

---

## Step 5 · Let the browser agent verify it (2 min)

```text
Open evidence-board/index.html in the browser and test it. Click every suspect card, click three timeline events, then click "Reveal the culprit". Confirm each interaction works, fix anything that does not, and give me a walkthrough with screenshots.
```

Open the **walkthrough** artifact and play the recording. Then open the board
yourself and click **Reveal the culprit** for the audience.

**Say:** "I did not test this. The agent did, in a real browser, and gave me the
recording as proof."

---

## If you have time: bonus moves

- **Interview the agent first.** Before Step 4, send `/grill-me` followed by the evidence-board prompt, and answer its questions. It shows how to avoid a wrong first build.
- **Run two agents.** In the Agent Manager, start a second conversation with this prompt while the board is building:

  ```text
  Using case-report.md, write interrogation-plan.md: five questions for each suspect that would confirm or break the current verdict, and what each possible answer would mean.
  ```

- **Point at a file.** Type `@` and pick `evidence/zara-photo-metadata.csv`, then ask: "Explain what these rows prove, in two sentences."
- **Make it reusable.** Ask the agent to package the rule and workflow as a skill with a README, so any new `case-files/` folder can be investigated the same way.

---

## If something goes wrong

| Problem | What to do |
|---|---|
| "Capacity exhausted" or a quota message | Switch to another model in the model picker and resend. |
| The agent does nothing | Check a folder is open. Without a workspace it has nowhere to work. |
| A menu is not where this script says | Use the fallback prompt in that step and let the agent create the rule or workflow. |
| The agent names the wrong person | Use the re-check prompt in Step 3. Treat it as a lesson in iterating. |
| The board looks broken | Ask the browser agent to test and fix it (Step 5), or show `case-report.md` only. |
| Everything fails | Walk through the case files by hand and read the verdict from `solution-speaker-only.md`. |

---

## Hand-off to the audience

Tell participants to build their own detective with the same three parts:

1. **A rule** that sets the discipline (cite evidence, do not guess, admit unknowns).
2. **A workflow** that saves the procedure behind a slash command.
3. **A case**: any folder of files to investigate. A buggy app, a set of articles to fact-check, or a spreadsheet with odd rows.
