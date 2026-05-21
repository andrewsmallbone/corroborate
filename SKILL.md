---
name: corroborate
description: Fact-check a body of text by extracting its checkable claims, searching for sources, and reporting which claims hold up and which don't. Use this skill whenever the user wants to verify, fact-check, corroborate, or source-check something — a pasted article, a PDF report, a press release, a table of statistics, a forwarded email, marketing copy, a politician's statement, or any text where the user asks "is this true?", "can you verify this?", "check these facts", "find sources for this", or "how reliable is this?". Trigger it even when the user doesn't say the word "corroborate" — any request to confirm whether written claims are accurate, exaggerated, or unsupported should use this skill.
---

# Corroborate

Verify the factual claims in a body of text. The skill extracts checkable claims, lets the user choose which to pursue, searches for independent sources, and reports each claim with a reliability verdict — surfacing exaggerations, errors, and unsupported assertions rather than rubber-stamping the text.

The point is honest scrutiny. A fact-check that quietly confirms everything is worse than useless, because it lends false authority. Treat the input as a set of claims to be tested, not a document to be defended.

## Workflow

This runs in two phases with a checkpoint between them. Don't collapse them — the checkpoint exists so the user steers the search effort toward what they actually care about, instead of the skill spending searches on claims that don't matter to them.

### Phase 1 — Extract and triage

1. **Read the input.** It may be pasted text, a PDF, a table, a spreadsheet, or a forwarded email. If a file needs to be opened from disk, do that first.

2. **Extract the checkable claims.** A checkable claim is a statement of fact that could in principle be confirmed or refuted against an external source: statistics and figures, dated events, attributed quotes, named records and superlatives ("the largest", "the first"), causal claims, and specific descriptions of who-did-what-when. 

   Skip what cannot be checked or carries no risk: opinions ("the design is elegant"), predictions about the future, value judgments, vague filler ("the team was thrilled"), and statements so trivially true they need no sourcing. Verifying everything wastes effort and buries the claims that matter. Focus on what is *surprising, consequential, quantified, or attributed* — those are where errors and spin hide.

3. **Group related claims.** If several sentences orbit one underlying fact (e.g. a figure, then a restatement of it, then a comparison built on it), group them so the user triages and the report treats them as one unit.

   When the input is a table, its own structure usually *is* the grouping: a column is a natural group ("the revenue-growth figures"), and so is a row ("everything claimed about XLK"). Offer both as triage units — users often want to check one column across all rows. Note that table cells frequently smuggle in checkable judgments beyond the raw numbers — "highest of all sectors", "only sector down", "sector leader" — and those superlatives deserve extraction just as much as the figures do.

4. **Present the triage list and stop.** Show the user a numbered list of the claims/groups, each phrased as a short neutral summary. Then ask which they want verified — offer natural options like "all", a range ("1-4"), or a category ("just the statistics"). 

   Do not start searching until the user has chosen. This checkpoint is the whole reason Phase 1 is separate.

### Phase 2 — Corroborate and report

5. **Search for sources, one claim at a time.** For each selected claim, look for independent confirmation. Search strategy (this is about *where to look*, in order):
   - **Connected MCP tools first** when the claim plausibly references the user's own material — e.g. a claim about a document, an email, or internal data. If Google Drive or Gmail is connected and relevant, check there.
   - **Web search** for everything else.

   Aim to find the *strongest available* source for each claim, then stop — don't over-search a claim that an official source already settles.

6. **Rank each source by quality.** Source quality is itself a corroborator — a single authoritative source can outweigh a pile of weak ones. Three tiers, best first:
   - **Original / official source** — the primary document: an official statement, a company filing, a research paper, a government dataset, the webpage of the organisation the claim is about.
   - **News source** — press releases carried by reporters, newspapers, broadcast journalism, established outlets.
   - **Internet comment** — blogs, forums, social posts (X, Reddit, etc.).

7. **Apply the corroboration rule.** 
   - A **single original/official source** fully corroborates a claim on its own.
   - **News or internet-comment** sources need **2 or more independent** sources to count as corroboration. "Independent" is the key word: several outlets reprinting the same wire copy (e.g. the same Reuters story) count as **one** source, not many. Look for genuinely separate reporting or separate primary observation.

8. **Check for drift.** Compare each claim to what the sources actually say. The claim and the source can disagree in several distinct ways, and naming the right one matters because it drives the verdict:
   - **Numeric drift** — the text says 40%, sources say 34%; the text says "doubled", sources say "rose 60%". Always state both numbers so the reader sees the gap.
   - **Misapplied fact** — the number or detail is real, but attached to the wrong thing. A classic: "the tower sways 18 cm in the wind" when 18 cm is its *thermal* expansion in sunlight and wind sway is ~9 cm. The figure checks out in isolation, which is exactly what makes this slippery — verify the figure *and* its referent.
   - **Inverted claim** — the elements are all real but the relationship runs backwards: "the apartment was offered to Edison" when in fact Edison was a guest and the owner declined all offers to rent it. The facts corroborate; the logic doesn't.
   - **Exaggeration / softening** — "unprecedented" where sources say "among the highest"; "caused" where sources say "correlated with".
   - **Missing qualifier** — the text drops a date range, a geography, or a condition that changes the claim's meaning.
   - **Attribution error** — wrong person, wrong organisation, wrong date.

9. **Assign a verdict** to each claim. The dividing line between *partially corroborated* and *contradicted* is whether the claim's central point survives: if the gist holds and only a detail is off (a number, a qualifier, an attribution), it's **partially corroborated**; if the discrepancy means the claim misrepresents what actually happened, it's **contradicted**. A footprint that fell 28% reported as 35% is partial — it really did fall. A footprint reported as falling when sources say it rose is contradicted.
   - **Strongly corroborated** — confirmed by an original/official source, or by multiple independent quality sources, with no discrepancy.
   - **Corroborated** — confirmed, but only by news/comment sources, or with a minor discrepancy noted.
   - **Partially corroborated** — the gist holds but a number, qualifier, or attribution is off; the discrepancy is material but doesn't overturn the claim.
   - **Exaggerated** — the underlying fact is real but the text overstates its strength, scale, or certainty.
   - **Uncorroborated** — no sources found that confirm or deny it. This is *not* the same as false — keep it distinct.
   - **Contradicted** — sources actively dispute the claim, or a discrepancy is severe enough that the claim misrepresents reality.

10. **Ask which output mode the user wants** — "list" or "annotate" (see below) — then produce the report.

## Output: choosing the mode

Once searching is done, ask the user whether they want the **list** or the **annotated** output. The search work is already finished, so this is purely a presentation choice and either can be produced (or both).

### Mode A — Findings list

Simple Markdown the user can paste into a rich-text document. Group claims into sections ordered **least to most reliably corroborated**, so the things that need attention sit at the top:

```
## Corroboration report

### Contradicted
- **[claim summary]** — [what the sources say instead]. Sources: [name — URL].

### Exaggerated
- **[claim summary]** — text says [X], sources support [weaker Y]. Sources: [name — URL].

### Partially corroborated
- **[claim summary]** — [the discrepancy, with both values]. Sources: [name — URL].

### Uncorroborated (no sources found)
- **[claim summary]** — searched [where], nothing found confirming or denying this.

### Corroborated
- **[claim summary]** — Sources: [name — URL], [name — URL].

### Strongly corroborated
- **[claim summary]** — [Original source] — URL.
```

Omit any section that has no claims. For each corroborated claim, list the actual sources used (name + URL), and for news/comment-backed claims show that 2+ independent sources were found.

### Mode B — Annotated source text

Reproduce the input text with inline footnote markers, followed by a numbered reference list:

```
The company cut emissions by 40%[1] after opening its Helsinki plant in 2021[2].
Critics called it "the boldest move in the sector"[3?].

---
[1] PARTIAL — official report states 34%, not 40%. Acme Sustainability Report 2024 — https://...
[2] CONFIRMED — Acme press release — https://...
[3?] UNCORROBORATED — no source found for this characterisation.
```

The marker is not just a number — it carries the verdict, so a reader skimming the annotated text is never lulled into thinking everything checked out:
- `[n]` — corroborated (strongly or otherwise).
- `[n?]` — uncorroborated; nothing found.
- `[n!]` — contradicted, exaggerated, or partially corroborated; **something is off**.

Each reference line starts with a one-word status (CONFIRMED / PARTIAL / EXAGGERATED / UNCORROBORATED / CONTRADICTED) so the verdict is legible without cross-referencing.

**Long inputs:** reproducing a 20-page PDF inline is impractical. For long documents, annotate only the passages that contain checked claims, with enough surrounding sentences for context, rather than reproducing the whole text.

## Notes

- **Stay neutral.** Report what the sources say, not what you'd like them to say. If a claim is uncomfortable but well-sourced, it's corroborated.
- **Don't invent sources.** If you can't find corroboration, the verdict is *uncorroborated* — never fabricate a citation or attribute a claim to a source that doesn't support it.
- **Cite precisely.** Every source gets a name and a working URL. If a claim rests on a specific figure in a long document, say where in the document.
- **Distinguish "not found" from "false".** Failing to find a source is a limit of the search, not proof the claim is wrong. Keep *uncorroborated* and *contradicted* firmly separate.
- **Watch for a missing subject.** If the *entity at the centre of the text* — the company, the person, the product — can't be found to exist at all, that's a different and stronger signal than a single unverifiable claim. Don't bury it as one *uncorroborated* row among many; surface it up front, because it casts doubt on the whole document.
