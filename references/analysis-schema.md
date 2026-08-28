# StyleAnalysis schema

Use this artifact to separate what is observed in one sample from what is inferred and reusable. A single sample creates hypotheses, not a universal author-style law.

## Required sections

### 1. Source metadata

- `title`: source title if supplied.
- `language`: normally `zh-CN`.
- `length`: paragraph and approximate character counts when available.
- `source_provenance`: `user_asserted_owner_or_authorized` unless the user states otherwise.
- `rights_note`: non-blocking reminder that upload does not prove public adaptation rights.

### 2. Observed facts

Record only evidence visible in the source:

- narrative viewpoint and tense;
- title grammar: who/what is named, relationship marker, slot count, information density, request or contradiction, and whether the title promises a confession, transaction, disappearance, or other event;
- opening sequence: the first concrete image or measurement, immediate request/incident, operational detail, rupture foreshadow, and retrospective pivot;
- opening hook and closing move;
- timeline and turning points;
- scene density and dialogue ratio;
- recurring objects, quantities, locations, or phrases;
- paragraph and sentence rhythm;
- explicit content and platform-sensitive elements.

Each non-trivial observation should have an `evidence_span` short enough to avoid reproducing the source.

### 3. Candidate mechanisms

For each candidate rule, provide:

```json
{
  "id": "mechanism-01",
  "name": "量化反差承载情绪",
  "claim": "把抽象情绪转译为可计算的物件、账单或流程",
  "evidence": ["p03", "p27"],
  "confidence": "high",
  "transfer": "use_as_mechanism",
  "test": "在新人物和新事件中仍能产生情绪反差"
}
```

`confidence` is `high`, `medium`, or `low`. `transfer` is one of `use_as_mechanism`, `test_before_reuse`, or `do_not_transfer`.

### 4. Surface boundary

List features that may be preserved only as abstract behavior: sentence cadence, reveal timing, repetition pattern, or dialogue restraint. Mark proper nouns, factual claims, long verbatim passages, unique event combinations, and identifiable real-person details as non-transferable by default.

### 5. Style specification

End with a compact spec:

- `voice`: distance, warmth, irony, certainty;
- `syntax`: short/long sentence tendency, dialogue punctuation, paragraph density;
- `structure`: hook, escalation, refusal/turn, return, aftermath;
- `title_policy`: title grammar, slot count, information density, relationship marker, conflict-bearing noun/verb, and what must change in a new story;
- `opening_policy`: ordered opening beats, paragraph cadence, allowed degree of sentence-pattern similarity, and facts that must be replaced;
- `emotion_engine`: what objects, procedures, or actions carry emotion;
- `motif_policy`: how motifs enter, recur, and pay off;
- `humor_policy`: deadpan, absurdity, contrast, escalation, or other devices;
- `avoid`: clichés, unsupported explanations, accidental imitation, and unresolved causal gaps.

## JSON envelope

```json
{
  "schema": "writing-like-sun/StyleAnalysis@1",
  "source": {},
  "observed_facts": [],
  "candidate_mechanisms": [],
  "surface_boundary": {},
  "style_spec": {},
  "title_opening_spec": {
    "title_policy": {},
    "opening_policy": {}
  },
  "open_questions": []
}
```
