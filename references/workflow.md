# Workflow and portability

## Stage protocol

1. **Analyze** the supplied article. Separate observed facts, candidate mechanisms, story-specific devices, and surface boundaries. Do not call one sample a universal style law.
2. **Configure** a StoryBible. Ask only for missing decisions that affect premise, character motivation, causality, ending, length, or drama format.
3. **Remix or write**. First freeze a title candidate and an opening blueprint. Preserve the selected mechanics and high-similarity rhythm while changing semantic events, character logic, setting, and outcome. Include a `变化说明`.
4. **Review**. Run automatic consistency and format checks, then state human-review questions.
5. **Script**. Produce the literary and AI production views from the same approved story version.
6. **Review again**. Check episode hooks, time budgets, continuity, dialogue speakability, visualizability, and cliffhangers.

An artifact can be passed in the prompt, pasted as Markdown/JSON, or read from a user-selected current workspace file. The skill must also work with no saved artifacts by asking for the missing input.

## Portability rules

- Use relative references only.
- Do not read or write fixed machine paths.
- Do not assume a specific shell, package manager, runtime, model provider, or MCP server.
- Do not require network access. GitHub material is research context, not a runtime dependency.
- If files are requested, write only to a path the user explicitly gives or the current workspace; never create hidden global state.
- Never save secrets, user credentials, or full copyrighted source articles into generated skill resources.

## GitHub benchmark snapshot

These sources were checked on 2026-08-28. They are learning references, not runtime dependencies. External material has `timeliness: strong`; recheck current versions before reusing claims. A commit/date is a snapshot, not a quality guarantee.

| Source | License / snapshot | What to absorb | Boundary | Timeliness |
| --- | --- | --- | --- | --- |
| [agentskills/agentskills](https://github.com/agentskills/agentskills) | Apache-2.0; HEAD `69ef37e` (2026-08-09) | Minimal `SKILL.md`, progressive disclosure, portable `references/` resources | Format standard does not guarantee host behavior or script isolation | strong |
| [anthropics/skills](https://github.com/anthropics/skills) | Mixed: many skills Apache-2.0; document skills source-available; HEAD `3b3fad9` (2026-08-21) | Self-contained skill organization, templates, examples, and conditional resources | Claude behavior is not a Codex guarantee; inspect each subdirectory's license | strong |
| [openai/plugins](https://github.com/openai/plugins) | Per-plugin metadata; repository license must be checked before reuse; HEAD `6d99ee1` (2026-08-27) | Codex packaging conventions and optional UI metadata | Plugin hooks/MCP/scripts add permissions; this V1 is intentionally a pure skill | strong |
| [STRYXTN/awesome-ai-research-writing](https://github.com/STRYXTN/awesome-ai-research-writing) | No repository license declared in API; pushed 2026-04-13 | Prompt decomposition, role/constraint/output contracts, review-oriented writing workflows | Focuses on academic writing; adapt the decomposition pattern, not its claims or prompts wholesale | strong |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | MIT; HEAD `d5f4b2a` (2026-08-27) | Future reference for durable state, human-in-the-loop, and explicit workflow graphs | Not needed for this stateless V1; adding an Agent later is a separate project | strong |

## Continuation rules

- If the source is missing, stop before `analyze` and request it.
- If the StoryBible lacks a motivation or causal obstacle, ask before drafting rather than filling a major plot hole silently.
- If a draft fails review, return the smallest revision list and re-run only the affected stage.
- Title/opening drafting rule: use the source title's grammatical shape, slot count, and information density, plus the source opening's information order, as the strongest similarity anchors. A minimal source title stays minimal; substitute its variable slots instead of appending an explanation. The default opening should move from concrete contrast or measurement to the immediate request/incident, then a logistical detail, an early rupture foreshadow, and a backward time jump. Change the nouns, facts, people, and event causality. If the user asks for a different title or opening, treat that as an explicit override.
- If a user asks for a full verbatim reproduction or continuation of an unknown source, explain the boundary and offer mechanism extraction plus an original variant.
