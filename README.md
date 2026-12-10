# Claude skills by Kavya Patil

Five [Claude](https://claude.ai) skills from a critical care doctor who builds things. They help you plan a build before you start, teach ICU medicine in depth, and turn the literature into a seminar.

All skills are written in simple, short sentences ([ASD-STE100](https://www.asd-ste100.org/) style), so they are easy to read and change.

| Skill | What it does | Use it when you say |
|---|---|---|
| [blueprint-map](plugins/kavya-skills/skills/blueprint-map/SKILL.md) | Makes an interactive map of every choice in a build, with a live quality vs cost chart and a plan you can copy. | "I want to build…", "help me plan…" |
| [icu-antibiotic-session](plugins/kavya-skills/skills/icu-antibiotic-session/SKILL.md) | One drug, in depth, in a fixed format: structure, resistance, PK/PD in the ICU, spectrum, evidence, then 5 recall questions. | "Antibiotic session: meropenem" |
| [seminar-builder](plugins/kavya-skills/skills/seminar-builder/SKILL.md) | Builds a seminar from the literature up, with a claim-source table and 10 examiner questions. | "Make a seminar on ASV" |
| [sutradhar](plugins/kavya-skills/skills/sutradhar/SKILL.md) | A front-door agent. Reads a multi-step request, picks one route, does the work and stops at the checkpoints that matter. | "Sutradhar, …" |
| [juice](plugins/kavya-skills/skills/juice/SKILL.md) | Sends a design brief to Juice and builds the result 1:1. **Needs a Juice account and the Juice MCP connector.** | "Juice this landing page" |

## Install

### Claude Code

```bash
claude plugin marketplace add kavyaspatil-mankum/claude-skills
claude plugin install kavya-skills@kavyaspatil-skills
```

The skills then show as `kavya-skills:blueprint-map`, `kavya-skills:seminar-builder` and so on.

### Claude.ai

1. Download the folder of the skill you want, for example `plugins/kavya-skills/skills/blueprint-map/`.
2. Zip it.
3. In Claude settings, open the Skills section and upload the zip.

### Any other agent

Each skill is one `SKILL.md` file. Copy it into your agent's skills folder.

## Examples

These are made-up examples. No real patient data is used anywhere in this repository.

### blueprint-map

> **You:** I want to make a 10-part video series on acid-base for students.
>
> **Claude:** Do you want a blueprint map for this?
>
> **You:** Yes.

Claude builds one page. Each row is a choice (audience, animation engine, length, voice, captions, screen shape…). You click your path. The chart shows quality against render time, tokens or your own time. Watch-outs flag bad mixes, for example "6 parts in 45 seconds is too packed". You press **Copy blueprint** and paste the plan back. Claude builds from it.

### icu-antibiotic-session

> **You:** Antibiotic session: ceftazidime-avibactam.

Claude answers under 7 fixed headings: class and structure, mechanism and resistance (KPC, OXA-48, why MBLs escape), PK/PD with ICU modifiers (augmented renal clearance, CRRT), spectrum and gaps, adverse effects, key evidence, and an ICU synthesis with 3 common errors. Then it asks 5 single-best-answer vignettes, one at a time.

### seminar-builder

> **You:** Seminar on adaptive support ventilation, 45 minutes, for fellows.

Claude searches first, then builds in order: how the mode works, which ventilators offer it and under which names, history, the trials one by one, bedside use and evidence gaps. It keeps a claim-source table, shows a slide outline for your OK, builds a real .pptx with speaker notes, and ends with 10 hard examiner questions.

### sutradhar

> **You:** Sutradhar, I have a journal club on Friday and I want a revision deck on hyponatraemia too.

Sutradhar sees two jobs. It routes the journal club to the seminar route (outline first), the deck to the notes route, gives one short job card for each, and stops only at the outline checkpoint.

### juice

> **You:** Juice a one-page site for my ICU teaching videos: title "Bedside Physiology", 3 sections, dark look.

Claude checks your Juice credits, sends a brief in your own words, waits for the design, and publishes it 1:1.

## Safety

- These skills help with learning and drafting. They do not replace clinical judgment, local guidelines or your antibiogram.
- Never paste patient identifiers into any AI tool.

## Also by me

- [Pockets](https://github.com/kavyaspatil-mankum/pockets): small interactive gift cards you can send as a link.

## License

[MIT](LICENSE). Use, change and share, with credit.
