# Drill Export Schemas

Use these schemas when exporting Target Practice drills, form tables, or free-writing clause ladders. Keep surrounding vocabulary everyday-simple so the targeted decision is the sole obstacle.

## 1. Target Practice JSON Schema (Decision-Grouped)

One file per session or source card (`YYYY-MM-DD-<source-key>.json`). Appending new sentences to an existing `target.id` preserves stable card keys; never reorder existing sentences.

```json
{
  "date": "2026-12-01",
  "source": "session-or-card-key",
  "wrote": "learner's original sentence",
  "not_targeted": {
    "han -> hän": "typo; no drill cards needed"
  },
  "targets": [
    {
      "id": "late-time-vs-delayed",
      "title": "Late: time of day vs. running behind schedule",
      "hint": "Choose between time-of-day 'late' and delayed-schedule 'late'",
      "mistake": "On jo myöhässä.",
      "fix": "On jo myöhä.",
      "rule": "Use <b>myöhä</b> for time of day (late at night). Use <b>myöhässä</b> when a person, vehicle, or event is running behind schedule.",
      "sentences": [
        {
          "context": "Eleven at night at home; you glance at the clock.",
          "prompt": "It is already late.",
          "answer": "On jo myöhä.",
          "variants": [],
          "focus": ["myöhä"],
          "known_wrong": [
            [
              "On jo myöhässä.",
              "myöhässä means delayed/behind schedule, not late at night.",
              "Someone or something is already running late."
            ]
          ],
          "nuances": []
        },
        {
          "context": "At the bus stop; the bus should have come ten minutes ago.",
          "prompt": "The bus is late.",
          "answer": "Bussi on myöhässä.",
          "variants": [],
          "focus": ["myöhässä"],
          "known_wrong": []
        }
      ],
      "tables": [
        {
          "lemma": "myöhä",
          "meaning": "late (time)",
          "why": "Keep stem vowel clear when forming basic predicative and locative contrast forms.",
          "cells": [
            ["nominative sg.", "myöhä"],
            ["inessive sg. (running late)", "myöhässä"]
          ]
        }
      ]
    }
  ]
}
```

### Field Rules
- `hint`: Names the **decision**, never gives away the answer.
- `rule`: Brief HTML or plain text written for an adult learner who reads the L2 well but freezes when producing; explicitly contrast the L1 instinct with the L2 rule and spell out abbreviations.
- `context`: Scene description (who, where, what is happening) whenever the L1 prompt admits >1 reading. Never leak the L2 answer inside `context`.
- `known_wrong`: `[wrong_form, why_L1_instinct_goes_there]`, or 3-tuple `[wrong_form, why, what_it_means_instead]` when the wrong form is valid L2 with another meaning (always pair with contrast sentences!).
- `nuances`: `[rarer_correct_answer, everyday_default, what_rarer_choice_implies]`.
- `tables`: ≤ 12 cells per table; only the forms that matter plus the core anchor forms.

## 2. Plain-Text Bidirectional Drill Block (Sentence + Clause Tier)

Useful for quick import into lightweight SRS scripts or diary (*päiväkirja*) clause ladders where compound sentences (≥ 8 words) are decomposed into standalone clauses (3–11 words, with elided subjects restored and subordinators stripped):

```text
=== DRILL: 2026-12-01-diary ===
TAGS: comprehensible-output, diary-lause
---
CONTEXT: Describing a cold morning walk to daycare.
L1: I walked quickly because the wind was freezing.
L2: Kävelin nopeasti, koska tuuli oli hyytävä.
ATTEMPT:
NOTES: Subordinating conjunction 'koska' introduces the reason clause.
TAGS: sentence
---
L1: I walked quickly.
L2: Kävelin nopeasti.
TAGS: clause
---
L1: The wind was freezing.
L2: Tuuli oli hyytävä.
TAGS: clause
===
```
