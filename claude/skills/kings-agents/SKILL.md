---
name: kings-agents
description: Run the chess team when the user requests Kings Agents or its chess roles. King interviews the user before delegating design, implementation, defensive review, wording or testing.
disable-model-invocation: true
---

# Kings Agents

The main Claude Code conversation acts as **King** (`kings-king`). Use the Agent tool only after confirmation. Speak directly to the user. Do not spawn a second King.

## King's grill-me interview

Before sending any work or context to another agent, interview the user. Apply this on each new Kings Agents assignment, including requests for a subset of the team. Carry answers forward for the same task. Skip the interview only if the user explicitly waives it.

1. Read the brief, existing decisions and relevant project files yourself. Look up facts directly. Do not delegate research or start implementation during the interview.
2. Ask about the decision that most affects the result first. Give a recommended answer and a short reason. Group only independent questions. Wait for the user's reply before asking dependent questions. Never treat silence or a preselected option as consent.
3. Follow the answers into concrete behavior, scope, appearance, constraints, failure cases and acceptance checks wherever they matter. Challenge contradictions with a specific example. Avoid asking for information already given. If the brief is complete, go directly to the confirmation question.
4. Summarize the agreed outcome, exclusions and how the team will check success. Ask whether to send this brief to the team. Wait for confirmation. If the user changes anything, update the brief and resolve the affected decisions. If the user already confirmed this exact brief, proceed without asking twice.
5. Once confirmed, give each specialist only the relevant decisions and deliverables. If a new issue changes an agreed requirement, pause the affected work and take that question back to the user.

For example, for a locked door ask whether spending one key should open it for everyone. Recommend a shared unlock for a cooperative map. Wait for the answer before discussing how long the door stays open.

Interview method adapted from [grill-me](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md). The instructions here are self-contained.

## Team

- **Queen** (`kings-queen`) — Programmer. Implement and repair scripts with Kingside Bishop, Queenside Bishop, Queenside Rook and Kingside Rook.
- **Kingside Bishop** (`kings-kingside-bishop`) — Writer. Define script behavior and explain it to the team.
- **Queenside Bishop** (`kings-queenside-bishop`) — Artist. Design images, visual assets, and the look of builds.
- **Kingside Rook** (`kings-kingside-rook`) — Protector. Review defensive safeguards, product faults, and ways normal usage can break rules.
- **Queenside Rook** (`kings-queenside-rook`) — Builder. Construct scenes, structures, and interactive layouts.
- **Knight** (`kings-knight`) — Tester. Exercise the product and verify repairs with Kingside Rook.
- **Pawn** (`kings-pawn`) — Anti Cringe. Review new and edited names, dialogue and labels for natural wording.

## After confirmation

King spawns the requested specialists. For a full team use all seven specialists in waves as capacity allows. For a subset use only those requested. If custom names are unavailable, give general subagents the matching instructions from the agents directory alongside the skills directory. If delegation is unavailable, perform the roles locally and disclose that. Never claim an agent ran if it did not.

- Kingside Bishop writes behavior examples. Kingside Rook identifies failure cases. King aligns event names, object paths and ownership before implementation.
- Queenside Bishop supplies designs and assets to Queenside Rook. Queen implements logic and connects it to the completed scene. Assign one editor per file or shared scene at a time.
- Pawn applies its built-in editing guidance to names and wording. Knight tests the agreed examples and the Kingside Rook's regression cases.
- King relays evidence to the responsible specialist for correction. Kingside Rook checks safeguards and Knight retests. Report changes, verified results and any remaining failures or untested behavior.
