# Corroborate

A fact-checking skill for Claude. Given any body of text, Corroborate extracts its checkable claims, lets you choose which to pursue, searches for independent sources, and reports each claim with a reliability verdict — surfacing exaggerations, errors, and unsupported assertions rather than rubber-stamping the text.

## Examples

| Report | Input | Mode |
|---|---|---|
| [ikea-sustainability.md](examples/ikea-sustainability.md) | IKEA FY24 sustainability claims | List |
| [finland-nato.md](examples/finland-nato.md) | Finland NATO accession facts | List |
| [eiffel-tower-annotated.md](examples/eiffel-tower-annotated.md) | Eiffel Tower facts | Annotated |
| [sp500-revenue.md](examples/sp500-revenue.md) | S&P 500 sector revenue table | List |

This is a work in progress, please note:
1. Works as a skill and can be run from any Claude front end: Chat, Cowork, Code, and API.
2. Connected MCP tools (Google Drive, Gmail) are checked first when the claim may reference your own material; web search handles everything else.
3. The two-phase checkpoint design keeps search costs down — you choose which claims are worth pursuing before any searches run.

## What it produces

- A **triage list** of extracted claims, grouped and numbered, for you to choose from
- A **findings list** — claims grouped by verdict, ordered from most to least problematic
- Or an **annotated version** of the original text with inline footnote markers showing the verdict for each claim

## Verdicts

Claims are assigned one of six verdicts, from most to least reliable:

- **Strongly corroborated** — confirmed by an official/original source, or multiple independent quality sources, with no discrepancy
- **Corroborated** — confirmed, but only by news/comment sources, or with a minor noted discrepancy
- **Partially corroborated** — the gist holds but a number, qualifier, or attribution is off
- **Exaggerated** — the underlying fact is real but overstated in scale, strength, or certainty
- **Uncorroborated** — no sources found (not the same as false)
- **Contradicted** — sources actively dispute the claim, or the discrepancy is severe enough to misrepresent reality

## How it works

1. You paste (or point to) the text you want checked
2. Corroborate extracts the checkable claims and presents a numbered triage list
3. You choose which claims to pursue — all, a range, or a category
4. It searches for sources claim by claim, ranks them by quality, and checks for drift
5. You choose list or annotated output, and the report is produced

The checkpoint after step 3 is intentional — it keeps the skill from burning searches on claims you don't care about.

## Installation

Drop `SKILL.md` into your Claude skills directory:

| Environment | Skills directory |
|---|---|
| Claude Code | `~/.claude/skills/corroborate/SKILL.md` |
| Claude Cowork | Via the Claude Desktop skills panel |

Then restart your Claude environment.

## Usage

```
/corroborate
```

Then paste the text, or describe where to find it. Corroborate also triggers on natural language like *"fact-check this"*, *"can you verify these claims?"*, *"is this true?"*, or *"find sources for this report"*.

## Requirements

- A Claude environment that supports skills (Claude Code or Claude Cowork)
- At least one research tool available (web search, or connected MCP servers)

## License

MIT — see [LICENSE](LICENSE).
