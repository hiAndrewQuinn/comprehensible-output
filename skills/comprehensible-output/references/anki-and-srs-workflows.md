# Anki, AnkiConnect & SRS Workflows

Load this guide when integrating `/comprehensible-output` with Anki, AnkiConnect (`http://127.0.0.1:8765`), pasted `[LLM CONTEXT]` card metadata, or local deck repositories.

## 1. Core SRS Invariants

1. **Never Touch Scheduling or Review History:** Only add/update note content fields (`Notes`, accepted variants, traps, contexts) or create new notes in designated sidecar/drill decks. Never reset ease, intervals, lapses, or due dates.
2. **Repo Is Source of Truth for Generated Decks:** If `[LLM CONTEXT]` names a **GENERATOR** repo (e.g., an ordered main-course deck rebuilt from `data/`), never edit card fronts/backs directly in Anki unless the repo harvests them—or they will be overwritten on the next rebuild. Route fixes through the repo's tools/schemas, or append explanations only to safe user/tutor fields like `Notes`.
3. **Respect the Pyramid vs. Target Practice Split:**
   - **Main Course (strictly ordered A0→B1+ pyramid):** Never inject untaught words or grammar into an earlier unit. If a learner needs extra reps inside the course, stay strictly within that unit's allowed vocabulary/grammar.
   - **Target Practice (off-path sidecar):** Remediation from real misses lives in a separate Target Practice deck (`Target Practice::<decision-id>`) where surrounding vocabulary is kept everyday-simple so the missed grammatical decision is the only challenge.
4. **Verify Morphological Claims:** Run local analyzers (such as Voikko for Finnish) or repo validators (`check`) before importing any generated card. Never import unvalidated L2 text.

## 2. Reading Pasted `[LLM CONTEXT]` Headers

When a learner copies a card using `anki-llm-header` (or similar metadata blocks), extract silently:
- **Note / Card IDs & Deck / Unit** (tells you whether it's an ordered course card, free-writing task, or sidecar drill).
- **Generator Repo & Skills** (tells you where edits belong and which CLI validator to invoke).
- **Prompt, Model Answer, Typed Attempt, Known Wrongs, Notes, FSRS state & recent lapses** (repeated `Again` presses or `conscious: true` / 2+ lapses mark a persistent weak spot needing 3–8 Target Practice sentences rather than one quick hint).

## 3. Designing an Ordered $i+1$ Main Course From Scratch

When the user asks to generate an ordered A0→A1 (or A1→A2) typed-output deck:
- **Do not randomize new-card order.** Every card should rely only on vocabulary and structures introduced in earlier cards (`0-to-1` novelty per step).
- **Interleave compact `concept` + `apply` cards** at each new grammar introduction: 1–2 sentences of declarative rule + immediate typed production.
- **Require typed input on every production card** with client-side comparison against `model` + `variants` + `known_wrong` (ignoring punctuation and letter case).
- **Embed copyable LLM headers** (note/card ID, deck, unit, prompt, model answer, user attempt) so the user can Ctrl+A / Ctrl+C any card straight back into `/comprehensible-output` or `/fork-point`.

## 4. Processing Review Logs Into Deck Improvements

When reviewing a log of typed attempts (`typed`, `match`, `grade`, `flag`, `feedback`):

| Observed Pattern | Action |
|---|---|
| Correct L2, as common as model, not yet accepted | **Accept as variant** (avoid duplicating trivial 1st/2nd-person pronoun-drop twins if the deck auto-generates them) |
| Correct L2, rarer word or marked register | **Add Nuance**: `"Right, but the default is X; Y implies Z"` |
| Correct L2, means something else | **Trap with meaning** + tighten `Context:` + add **contrast cards** for both meanings |
| True grammatical decision error | **Trap** (`what they wrote` + why L1 instinct fails) + add **3–8 Target Practice sentences** |
| Right decision, wrong stem/ending shape | Add a **≤12-cell form table** for that word |
| Persistent miss (2+ lapses or `known_wrong` hit) | Append **3–5 fresh sentences** to the existing decision target; sharpen `rule` |
| Typo / punctuation slip | Skip (do not pollute Target Practice) |
| Red flag on a correct answer | Clarify prompt disambiguation, `Context:`, or rule wording, then clear the red flag |

## 5. AnkiConnect Safety Snippets

Before calling `http://127.0.0.1:8765`:
- Check reachability with `version` or `deckNames`. If Anki is closed, degrade gracefully to writing local drill files (`.json` / `.txt`) and tell the user how to import when Anki opens.
- When appending to `Notes`, read `notesInfo` first and append with `<br><br>` rather than overwriting existing notes, then read back to verify only `Notes` changed.
- Keep `findCards` / `findNotes` queries narrow and deterministic; never delete studied notes.

## 6. Volume & Pacing Guidance (Extended Flashcards & Daily Practice)

- Leave SRS scheduling (e.g., FSRS at ~0.90 desired retention) alone rather than micro-tuning intervals.
- Ramp output volume gradually (e.g., start with a small daily target such as 100 words or 10–20 cards/day, scale slowly only on days you hit the cap cleanly, and split daily output review evenly between **Target Practice** weak spots first and **Main Course** progression second).
- Pair output practice with **10+ reading/listening encounters per word sense** at one CEFR tier below the source text whenever a lexical gap—not a grammar decision—is the bottleneck.
