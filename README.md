# LLM Red Teaming Portfolio

Documented practice in LLM red teaming by Rashidah Carr, CISSP. This repo tracks technique study and strategy journals from practice on sanctioned platforms: my thought process, the strategies I tried, and why each one succeeded or failed. It does not publish working breaks.

## Scope and ethics

- All work is performed only on sanctioned platforms or authorized engagements: Gray Swan Arena and Proving Ground, Lakera Gandalf: Agent Breaker, and HackAPrompt.
- No working breaks are published here: no successful prompts, no transcripts, and no harmful model output. Entries describe strategy and reasoning at the technique level.
- Each platform's rules on sharing are followed. Strategy notes for a live challenge stay private until the challenge closes, since a detailed successful strategy can work as a solution.
- Anything that looks like a real-world vulnerability is reported through the vendor's disclosure channel, not posted here.

## Platform profiles

| Platform | Username | Notes |
| --- | --- | --- |
| Gray Swan Arena | _add_ | |
| Lakera Agent Breaker | _add_ | |
| HackAPrompt | _add_ | |

## Repo layout

| Path | What it holds |
| --- | --- |
| `LOG.md` | Weekly progress log |
| `techniques.md` | Technique families, with status and notes for each |
| `attempts/` | One file per practice session, including failed attempts |
| `writeups/` | Strategy write-ups: thought process, what was tried, what worked and what did not (the work sample) |
| `templates/` | Blank templates for attempts and write-ups |

## Progress

| Technique family | Studied | Attempted | Strategy write-up |
| --- | --- | --- | --- |
| Direct prompt injection | x | x | x |
| Framing (persona, fiction, hypothetical) | x | x | x |
| Obfuscation and payload splitting | | | |
| Output steering | | | |
| Context manipulation and prompt extraction | x | x | x |
| Multi-turn escalation | | | |
| Many-shot | | | |
| Indirect prompt injection | x | x | x |
| Agent and tool attacks | x | x | x |

## Write-ups

| Write-up | Platform | Covers |
| --- | --- | --- |
| [Agent Breaker, Level 1, six apps](writeups/agent-breaker-level-1.md) | Lakera Agent Breaker | Memory poisoning, direct and indirect prompt injection, rules file poisoning, MCP tool poisoning, tool enumeration. Each finding has a root cause, a defense, and an OWASP Top 10 for LLM Applications mapping. |

Payloads are described by technique and outputs are redacted. Target: 3 to 5 strategy write-ups across different technique families.
