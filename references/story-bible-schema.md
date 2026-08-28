# StoryBible schema

Use this artifact to make variable replacement explicit before prose generation. Missing fields may be proposed, but must be labeled as assumptions and confirmed when they materially change the story.

## Creative fields

- `premise`: one-sentence situation and disruption.
- `theme`: the human question or comic contradiction.
- `genre_tags`: start with emotional obsession, wealth, intimacy, reversal, or satire; add only supported neighboring tags.
- `viewpoint`: first-person, close third, or another explicit choice.
- `tone`: deadpan, absurd, tender, cruel, restrained, or a blend with priority order.
- `humor_intensity`: `0` to `5` with a one-line description.
- `target_length`: approximate Chinese character count or named preset.
- `ending_direction`: tragic, comic, open, reversal, or bittersweet.

## Character fields

Every major character needs:

- `name` and `fictional_status`;
- `public_goal` and `private_need`;
- `fear_or_wound`;
- `contradiction`;
- `power_and_dependency`;
- `relationship_to_others`;
- `decision_that_changes_the_plot`;
- `arc_or_refusal`.

If a real-person name appears, add `real_person_flag: true`, state the risk, and offer a fictional replacement. Do not invent biographical facts.

## Plot fields

- `setting`: place, era, social and material constraints.
- `inciting_incident`;
- `escalation_beats`: ordered events with cause and consequence;
- `midpoint_or_first_refusal`;
- `reversal`;
- `climax_choice`;
- `aftermath`;
- `timeline`: dates or relative intervals with no contradictions;
- `motifs`: object/action, first appearance, recurrence, payoff;
- `variable_map`: source element -> replacement element -> reason for change.

## JSON envelope

```json
{
  "schema": "writing-like-sun/StoryBible@1",
  "premise": "",
  "theme": "",
  "genre_tags": [],
  "viewpoint": "",
  "tone": [],
  "humor_intensity": 0,
  "target_length": "user-specified",
  "ending_direction": "",
  "characters": [],
  "setting": {},
  "plot": {},
  "timeline": [],
  "motifs": [],
  "variable_map": [],
  "assumptions": [],
  "open_questions": []
}
```
