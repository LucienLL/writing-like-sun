# DramaScript schema

The `script` mode must return two views of the same story: a literary screenplay for human editing and an AI production sheet for generation and assembly.

## Preset

```json
{
  "name": "vertical-default",
  "episode_duration_seconds": {"min": 60, "max": 90},
  "episode_count": {"min": 12, "max": 24}
}
```

Accept a user preset and record it in the output. Never silently change episode count or duration.

## Episode contract

Every episode contains:

- `hook`: an immediate question, shock, contradiction, or promise;
- `conflict`: the active opposing wants;
- `progression`: an irreversible action or information change;
- `cliffhanger`: an unanswered question or choice that earns the next episode;
- `time_budget`: estimated seconds for dialogue and action.

## Literary screenplay

For each scene include `episode`, `scene_id`, `location`, `time`, `characters`, `action`, `dialogue`, and `transition`. Keep camera language light enough for human revision.

## AI production sheet

For each shot or shot group include:

- `shot_id` and `duration_seconds`;
- `framing_and_camera`;
- `visual_prompt` with character continuity details;
- `action_and_expression`;
- `dialogue_or_voiceover`;
- `sound_effects_and_music`;
- `continuity_notes`;
- `negative_prompt_or_avoidance` when useful.

## JSON envelope

```json
{
  "schema": "writing-like-sun/DramaScript@1",
  "preset": {},
  "source_story_version": "",
  "literary_screenplay": {"episodes": []},
  "ai_production_sheet": {"episodes": []},
  "timing_check": {"status": "pass", "issues": []},
  "continuity_check": {"status": "pass", "issues": []}
}
```
