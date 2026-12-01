# comprehensible-output

Pushed second-language (L2) output practice grounded in Merrill Swain's **Comprehensible Output Hypothesis**, strict **$i+1$ production ladders**, **4-way answer diagnosis**, and **surgical fork-point repair**.

> Companion to [`fork-point`](https://github.com/hiAndrewQuinn/fork-point): `/fork-point` is the surgical single-sentence debugger when you paste an error; `/comprehensible-output` runs the full pushed-output loop, tracks decisions, distinguishes nuances and meaning collisions, and exports Target Practice drills.

## Install

```bash
npx skills add hiAndrewQuinn/comprehensible-output
```

Or install globally across supported coding agents (Claude Code, Codex, Cursor, Antigravity, Gemini CLI, etc.):

```bash
npx skills add hiAndrewQuinn/comprehensible-output -g
```

*(Or from a local clone while this repository is private: `npx skills add ~/Code/comprehensible-output -g`.)*

## How `/comprehensible-output` Works

1. **Strict $i+1$ Production Ladders:** Each prompt adds at most **one** new element on top of forms you already produced cleanly, with predictive L1 disambiguation and optional `Context:`.
2. **4-Way Verdict Classification:** Every attempt is routed to its exact diagnostic bucket:
   - **Right & Default (`✅`)**: Natural L2 (generous toward valid unlisted equivalents).
   - **Right, Marked / Rarer (`✅` + Nuance)**: Accepted, with a 1-line note showing the everyday default and what the rarer choice implies.
   - **Valid L2, Different Meaning (`⚠️`)**: Explains what your sentence actually says and queues a **contrast pair** in distinct contexts.
   - **Broken Prefix (`❌`)**: Separates typos (ignored), form slips (≤12-cell **form table**), and true decision errors (**Fork-Point Rewind** + **Target Practice**).
3. **Surgical Fork-Point Rewind:** Evaluates left-to-right, stops at the first broken boundary (`✅ ... ❌ ...`), masks downstream cascade noise with `...`, explains the L1-vs-L2 clash in 1–2 sentences, and asks you to retype the full sentence from scratch.
4. **Target Practice & Anki Integration:** On request (or at wrap-up), groups true misses by underlying decision into **3–8 fresh $i+1$ sentences**, known-wrong traps, contrast pairs, and form tables—compatible with AnkiConnect, `[LLM CONTEXT]` card headers, and ordered course pyramids. See [references/anki-and-srs-workflows.md](skills/comprehensible-output/references/anki-and-srs-workflows.md) and [references/drill-schemas.md](skills/comprehensible-output/references/drill-schemas.md).

## Example: $i+1$ Ladder + Fork-Point Rewind

- **Tutor:** `"You are not a cat." (you: sg.)`
- **Learner:** `Sinä et kissa.`
- **Tutor:**
  - `Sinä` ✅ `et` ✅ `kissa` ❌
  - **Fork point:** Finnish negation (`et`) is a verb that still requires the connegative main verb **`ole`** (*olla*).
  - **Rebuild:** `Sinä et ole...` — type the full sentence!
- **Learner:** `Sinä et ole kissa.` → `✅` Next: `"I am not a cat."`

## Example: Valid L2, Different Meaning → Contrast Pair

- **Context:** Eleven at night at home; you glance at the clock.
- **Intended (EN):** `"It is already late."`
- **Learner:** `On jo myöhässä.`
- **Tutor:**
  - `On` ✅ `jo` ✅ `myöhässä` ⚠️
  - **Valid Finnish, different meaning:** `On jo myöhässä` means *"Someone/something is already running late"* (behind schedule). For late at night, use **`myöhä`**.
  - **Rebuild:** `On jo...` — type the full sentence!
  - *(Queues a contrast pair: `On jo myöhä` [11 PM at home] vs. `Bussi on myöhässä` [at the bus stop, 10 min overdue].)*

<details>
<summary><strong>Why it works (SLA & psycholinguistic grounding)</strong></summary>

Every constraint in [`SKILL.md`](skills/comprehensible-output/SKILL.md) maps to a specific finding in Second Language Acquisition and incremental processing (expanded in [references/sla-grounding.md](skills/comprehensible-output/references/sla-grounding.md)):

| Skill Mechanism | SLA / Psycholinguistic Principle | What It Prevents |
| :--- | :--- | :--- |
| **One new element per step ($i+1$)** | **Output Hypothesis** (Swain) & **Repetition Threshold** (Nation) | Cognitive overload from multiple simultaneous unknowns |
| **4-way verdict split + `Context:`** | **Functional SLA** (Bardovi-Harlig; Klein & Perdue) | Collapsing rarer nuances, valid-but-shifted meanings, and typos |
| **Stop at first `❌` + mask `...`** | **Noticing Hypothesis** (Schmidt) & **Focused WCF** (Ellis; Sweller) | Working-memory overload from downstream agreement cascades |
| **Retype full sentence + Target Practice** | **Skill Acquisition Theory / ACT-R** (DeKeyser; Anderson) | Mid-string patching and under-practiced weak decisions |

</details>

## License

MIT — see [LICENSE](LICENSE).
