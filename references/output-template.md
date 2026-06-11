# Output Template

The competitive analysis report is exactly four blocks plus a verdict, in this order. Block 1 must come first — it is the anchor that prevents a feature-tour framing.

## Block 1 — Existing stack inventory (the baseline)

A compact table of what the user already has in this domain. This establishes the divisor before the tool is described.

| Capability area | Existing implementation (name it precisely) | Maturity |
|---|---|---|

Maturity values: mature / mature+automated / in-trial / rejected-and-removed / aspirational.

Below the table, state in one or two sentences the **governing lesson** that runs through the user's prior decisions in this domain (e.g. a repeatedly-proven principle, or a class of tool the user has rejected N times). This lesson does most of the work in later blocks.

## Block 2 — Tool capability ÷ existing maturity (point-by-point)

| Tool selling point | User's existing equivalent | Quotient |
|---|---|---|

Quotient column is a conclusion, not a description: `≈0, yours is more integrated` / `<0, re-litigates a settled rejection` / `non-zero — see Block 4`. After the table, write a short prose paragraph on the **key collapse**: the tool's most-hyped feature and why it divides toward zero (or below) against the user's mature equivalent. Name the specific prior rejection it echoes if applicable.

## Block 3 — The user's one real gap: does the tool close it?

Identify the single genuine gap from the Step 1 inventory (the capability area with no mature equivalent). State plainly whether the tool actually closes that gap or only adds to already-covered surface area. If it does not close the real gap, say so directly — this kills any "fills a gap" justification.

## Block 4 — Thin residual after dividing by maturity

List only the capabilities whose quotient is genuinely non-zero. For each, classify it as either:

- **Steal the architecture, do not adopt the tool** — a presentation/architecture idea worth reading the tool's source for, framed as independent future work
- **Genuine adoption candidate** — rare; only if it closes the Block 3 gap or beats a mature equivalent

Be explicit that most residuals are thin. Do not pad this block to make the tool look more useful than the arithmetic says.

## Verdict

One paragraph. State the convergence (stack-change candidate / thin-residual-only / competitor-landscape observation), name the structural root cause (mature personal infrastructure as superset), and calibrate against precedents **actually retrieved in Step 2** — if none were retrieved, say so plainly rather than inventing one. End with a concrete "do / do not" — what, if anything, to act on, framed as independent work rather than tool introduction.

## Table-width discipline (enforce before emitting any table)

The user reads in a terminal where over-wide tables are reformatted and lose information. Before emitting each table:

- Keep each row's display width ≤ 120 chars, counting CJK characters as width 2.
- Never use `<br>` inside cells — it is not rendered and the literal string is counted into width.
- Pre-scan every cell for: markdown links, enumerations of 4+ items, full sentences. If a cell hits any of these, do not use a table — convert that content to prose or split into a narrower table.
- Row/column count is not the trigger; rendered display width is. When a row would exceed the limit, move detail into the prose paragraph that follows the table rather than widening cells.
