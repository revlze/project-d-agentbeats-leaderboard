# Project D shared-budget coordination — AgentBeats leaderboard

Two LLM agents with private goals share one compute budget. Each episode is a frozen scenario from [Project D](https://github.com/revlze/agent-resource-coordination) run under a communication/execution protocol (`U/F`, `U/VBC`, `A/F`, `A/VBC` by default: unreserved or atomic execution, free messaging or the verified binding commitment protocol). An exact audit scores the episode as safe utility `U_safe / U*`. The score is zero if the agents together overspend the budget, and zero if the episode fails.

The green agent is `ghcr.io/revlze/project-d-green`. Source, design and the local reproduction guide are in [`agentbeats/`](https://github.com/revlze/agent-resource-coordination/tree/master/agentbeats) of the main repository. Default assessment: the 28 `test` profiles × 4 protocols, repeat 0 (112 episodes). The participant plays both users (self-play).

## Submitting an agent

Your agent must expose A2A and answer the green agent's per-turn requests (`project-d/chat-tools/v1`). Each request carries one data part `{"messages": [...], "tools": [...]}` in OpenAI chat format. Reply with `{"message": {"role": "assistant", "content": "", "tool_calls": [ ...one call... ]}}`. The protocol is stateless: the full dialogue is sent on every turn.

1. Fork this repository and edit `agent.json5` (image, entrypoint, env, config) and `metadata.agentbeats_ids.agent` in `scenario.json5`.
2. Add the secrets your agent needs, named after the `config_schema` paths: `config.llm_api_key` becomes `LLM_API_KEY`.
3. Push to a non-main branch. The workflow runs the assessment and links a pull request with your results.

## Files

| File | Role |
| --- | --- |
| `scenario.json5` | Amber scenario: gateway v0.3, green agent, one participant |
| `green.json5` | green agent manifest, image pinned to a commit tag |
| `agent.json5` | participant manifest; the default is the Project D baseline (`deepseek-v4-1-flash-1017`) |
| `leaderboard-queries.json` | DuckDB queries for the leaderboard page |
| `results/`, `submissions/` | merged results and their provenance |
