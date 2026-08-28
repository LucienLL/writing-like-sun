# Quality rubric

Automatic checks are a first pass. Scores are signals for revision, not proof of artistic quality, originality, or legal clearance.

## Blockers

Fail the artifact when any of these is true:

- a major character acts against their stated goal without a shown change;
- the timeline or cause-and-effect chain contradicts itself;
- the ending depends on an unintroduced fact or tool;
- a short-drama episode has no hook, conflict, progression, or cliffhanger;
- dialogue/action cannot plausibly fit the declared time budget;
- the output is only a name swap or preserves the source's unique semantic event chain;
- a real person is presented with invented sensitive facts;
- a remix requested under the default fidelity setting omits a title or opening that follows the analyzed title grammar and opening information order;
- required Markdown or JSON fields are missing.

## Scored dimensions

Score each dimension from 0 to 5 and cite evidence.

| Dimension | What a 5 means |
| --- | --- |
| Structural fidelity | The selected hook, escalation, reveal, callback, and ending mechanics are recognizable without copying the source's events |
| Character coherence | Goals, dependencies, contradictions, and decisions drive the plot consistently |
| Causal clarity | Each major turn has a visible cause, consequence, and cost |
| Rhythm and voice | Sentence cadence, paragraph pacing, narrative distance, and dialogue restraint match the requested remix level |
| Title and opening fidelity | The title preserves the source's grammatical slots, information density, and conflict-bearing grammar, while the opening preserves its hook-to-retrospective information order and replaces semantic facts |
| Remix transformation | Characters, setting, event logic, motifs, and outcome create a materially new semantic story |
| Humor /整活 effect | The chosen absurdity, contrast, deadpan delivery, and escalation land without explanatory overkill |
| Article usability | Length, viewpoint, callbacks, and ending meet the requested publishing form |
| Drama producibility | Scenes, dialogue, visuals, audio, continuity, and timing can be handed to an AI production workflow |

## Decision thresholds

- Any blocker: `reject_until_fixed`.
- No blocker and average below 3.5: `revise`.
- Average 3.5–4.2: `human_review`.
- Average above 4.2 with no blocker: `ready_for_human_approval`.

## Review report shape

```json
{
  "schema": "writing-like-sun/QualityReport@1",
  "status": "human_review",
  "blockers": [],
  "scores": {},
  "warnings": [],
  "revision_actions": [],
  "human_questions": []
}
```
