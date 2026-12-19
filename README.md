# Kings Agents

**Eight chess pieces, one conversation.** King asks you what should happen, checks the project for answers, then waits for you to approve the plan. The other seven pieces handle the work you agreed on.

[Claude Code](#claude-code) · [Codex](#codex) · [Other assistants](#other-assistants) · [Example interview](#example-interview) · [Roles](#roles)

## Example interview

> **You** — Build a locked door for my co-op game. Opening it costs one key.
>
> **King** — Should one key open the door for everyone? I recommend yes so teammates can follow each other.
>
> **You** — Yes, until the round ends.
>
> **King** — What if two players use a key at the same time? I’d charge only the first player whose request succeeds.
>
> **You** — Agreed.
>
> **King** — One key opens the door for the whole team until the next round. We’ll check zero keys, simultaneous attempts, and the round reset. Should I send that to the team?

After you confirm, the writer defines the expected behavior. The programmer and builder connect the inventory and the door. The tester checks that two players can walk through and only one key was spent. If a check fails, King sends the evidence back for a fix and retest.

## Install

[Download the ZIP](https://github.com/KoSmoXD/kings-agents/archive/refs/heads/main.zip) and extract it, or clone the repository.

```sh
git clone https://github.com/KoSmoXD/kings-agents.git
```

Choose one setup below. Paths starting with a dot are relative to the project you want to work on. Copy the listed files into that project, keeping any unrelated profiles you already have. Open a new session there.

### Claude Code

| Copy from this repository | Destination in your project |
| --- | --- |
| [claude/agents/](claude/agents/) — all eight Markdown files | `.claude/agents/` |
| [claude/skills/kings-agents/](claude/skills/kings-agents/) — the whole folder | `.claude/skills/kings-agents/` |

```text
/kings-agents Build a co-op door that costs one key to open.
```

For personal use across projects, use `~/.claude/agents/` and `~/.claude/skills/kings-agents/`. See Anthropic’s [subagent guide](https://code.claude.com/docs/en/sub-agents) and [skill guide](https://code.claude.com/docs/en/skills).

### Codex

| Copy from this repository | Destination in your project |
| --- | --- |
| [agents/](agents/) — all eight TOML files | `.codex/agents/` |
| [skills/kings-agents/](skills/kings-agents/) — the whole folder | `.agents/skills/kings-agents/` |

```text
$kings-agents Build a co-op door that costs one key to open.
```

For personal use across projects, use `~/.codex/agents/` and `~/.agents/skills/kings-agents/`. See OpenAI’s [subagent guide](https://developers.openai.com/codex/subagents/) and [skill guide](https://developers.openai.com/codex/skills/).

### Other assistants

Attach [KINGS.md](KINGS.md) or paste its contents into a chat, then describe your task. It includes the interview and all eight roles. If the assistant cannot delegate, it can work through the roles in sequence within one conversation. File access, image creation, and running tests depend on the tools available in that session.

## Roles

| Piece | Responsibility | Example output |
| --- | --- | --- |
| ♔ King | Leads the interview and coordinates handoffs | A brief you approve before work begins |
| ♕ Queen | Programs and fixes behavior | A single key deduction for simultaneous requests |
| ♗ Kingside Bishop | Writes behavior and acceptance examples | What happens if a player has no key |
| ♗ Queenside Bishop | Designs visuals and assets | Distinct locked and unlocked appearances |
| ♖ Kingside Rook | Reviews safeguards and failure cases | A check for repeated charges |
| ♖ Queenside Rook | Builds scenes and connects objects | A hinged door with a clear passage |
| ♘ Knight | Runs tests and verifies repairs | Steps, expected results, actual results and evidence |
| ♙ Pawn | Edits names, dialogue and labels | “Use 1 key” on the interaction prompt |

King stays in the main conversation. You can request all seven specialists or name just the ones you need. The team can work in smaller groups when the host limits parallel agents.

## Try a smaller task

- **Review only** — “Use Kingside Rook and Knight to review the save system. Report risks and test results. Leave the files unchanged.”
- **Design** — “Have both bishops plan the first five minutes of my game. Show me the tutorial beats and visual cues.”
- **Fix a bug** — “Queen and Knight, reproduce the cart total changing twice when I click once, fix it, and rerun the test.”
- **Edit wording** — “Pawn, shorten the checkout labels. Keep product names and prices exactly as written.”

## Check your setup

1. Invoke the skill with “Plan a shared inventory. Ask me before assigning work.”
2. King should ask about an unresolved choice, such as who can withdraw items. If your request already settles everything, expect a brief for confirmation.
3. Confirm the brief and ask King to identify which roles ran, what changed, and which tests actually ran. A role performed in the same conversation should be labeled as such.

If the command is missing, check that the skill folder contains `SKILL.md` directly. If the skill loads but specialists are missing, check the agent directory and file extension for your host. If you only want to explore an idea, tell King to stop after the interview.

## Credits

King’s interview adapts [Matt Pocock’s grill-me workflow](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me). Pawn includes basic editing guidance and can also use [Anti Cringe](https://github.com/KoSmoXD/anti-cringe). Both roles work without installing those separate skills.
