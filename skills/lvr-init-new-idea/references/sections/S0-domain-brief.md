# Domain Brief and Section scans — research guide

Work guide for principle 14 ("Research what the user doesn't know"). The English text is the source; research runs on English sources plus the primary local sources of the user's market, and findings are stored in English (conventions §4). The cite syntax, freshness limits, and research-log events are in conventions §10; follow them exactly.

Two jobs live here:

1. **The Domain Brief** — built once, right after S1 closes and before S2 opens. By then S1 has confirmed the product type, the users, the problem and the success picture, so the research aims at what is really being built. S0 does no domain research.
2. **The per-Section scan** — before the first batch of every Section S1–S8.

Both write to `PROJECT_DIR/.lvr/docs/research/domain-brief.md`. The file on disk is the memory (principle 13): append each research step before the next one starts.

## 1. The Domain Brief

Input: the S0 record (idea summary, User Language, confirmed market) and the S1 record (confirmed product type, target users, problem, success picture and the confirmed summary). Goal: 5–8 well-sourced items a person in the user's position usually does not know, and would regret not knowing. Fewer items with strong sources beat many items that need citation repair. Each item targets a Section from S2 to S8.

### Research steps (one per heading; T3: one step per turn)

Log each step with `LVR research log --context --in -` (`scope: "brief"`, `section: "S1"`, `findings`: the U-ids it added), then append its rows.

1. **Rules and regulations** — laws, licences, and permits for this kind of product in the market; the regulator for this domain (central bank, financial authority, health, education, transport, food…); data-protection law; consumer rules (refunds, receipts, cancellation, age limits); tax on what the product sells. Search the regulator's own site first (`primary`). Every regulation row carries `amend-check` with the day you searched for newer amendments.
2. **Cost traps** — the kinds of fees people discover late for this product in the market: payment-gateway fees, taxes, admin and provisioning fees, penalties, renewals, store fees, usage-based API charges, insurance. Name the fee and why it surprises people; never write a price figure. Budget and stack are still unknown here, and prices expire after 30 days, so S2 and S5 read the actual prices live. A finding here targets S2 or S5.
3. **Common failure modes and pitfalls** — why products like this fail or hurt their users: complaints in reviews and forums, regulator warnings, well-known disputes.
4. **Key terms** — the 3–6 words the user will meet (in the market's language and in English), each defined in one line.
5. **What similar users usually expect** — features and behaviors that comparable products have made normal in this market (and what users there complain is missing).

A tool error is not "found nothing": if search or fetch errors, or no readable page comes from up to 3 results of a query and again from up to 3 of one reworded query, stop with the enable guidance (conventions §10) — never log it as a failed step. Only a step where search and fetch worked and nothing usable turned up is `failed`.

Search queries name the market and the current year. Prefer, in order: the official source (regulator, law text, vendor's own page) → an established local outlet → anything else. Key facts (`price`, `quota`, `version`, `legal`, `regulation`) need one primary source or two independent sites (conventions §10).

### Template

```markdown
# Domain Brief

- Idea (EN): <one line from the S0 summary>
- Market: <country> (<S0 answer id>)
- Built: <YYYY-MM-DD> · Research log: <first RQ>…<last RQ>
- Status: not started | in progress | complete

## Rules and regulations (<country>)

| ID | Finding (EN) | Why it matters | Source | Section | Became |
|---|---|---|---|---|---|
| U-01 | <one plain sentence> | <one line: what goes wrong if the user does not know> | [cite: regulation · <url> · pub <date> · acc <date> · primary · amend-check <date>] | S3 | |

## Cost traps (no price figures)

<same table>

## Common failure modes and pitfalls

<same table>

## Key terms

<same table; the Finding cell is "<term> (<local term>) — <one-line definition>">

## What similar users usually expect

<same table>

## Per-section scans

<same table, rows added by each Section scan>

- <S> scan (<RQ id>): <n> new items (<U-ids>) | no new unknowns — <reason>
```

Column rules:

- `ID` — `U-01`, `U-02`, … one id space for the whole file, scans included.
- `Source` — one cite group (conventions §10), or `[unverified: <category> · RQ-NNN]` after logged research failed.
- `Section` — the Section where the item matters most. Brief rows (built after S1) target `S2`–`S8`; only S1 scan rows target `S1`, and S1 shows and records them before it closes. Values: `S1` context, `S2` costs and accounts, `S3` data, money and law, `S4` features, `S5` stack and vendors, `S6`–`S8` rarely. Exactly one.
- `Became` — empty until the item is handled; then the answer id (`S3.q4`) or decision id (`D-012`) it turned into. `cite check` (I13) flags an item whose Section is done while `Became` is still empty.
- A heading with nothing found keeps one line: `None found — <queries tried, RQ id>`. The RQ id is a `context_research` event with `scope` "brief", `outcome` "failed", a `reason`, `findings` `[]` and a `note` saying what was searched (the script accepts a failed brief step with no findings); search and fetch worked, so this is never an outage.

Set `Status: complete` when all five headings are filled. Then run `LVR cite check --file .lvr/docs/research/domain-brief.md` and fix every finding before S2 starts.

## 2. The per-Section scan

Run once per Section, after `section_start` and before the first batch (engine step 1b). A loop-back into a Section does not re-scan it.

| Section | What to search (in the user's market) |
|---|---|
| S1 Context | who else solves this problem; what users of similar tools complain about. Small: at most 3 page reads, no prices, only what the product-type recommendation and the problem questions need. The brief file does not exist yet, so create it from the template with `Status: not started` and add only the scan rows |
| S2 Conditions | real current prices for the accounts, hosting and devices this platform needs; hidden fees and renewals; whether local cards are accepted |
| S3 Data & privacy | data-protection duties for the data this idea keeps; rules for taking money; consumer and age rules; vendor terms that restrict this use |
| S4 Features | features similar products made normal; legal must-haves that become features (consent, receipts, cancellation, deletion) |
| S5 Deep research | the S5 research itself is the scan; start with the brief items targeted at S5 |
| S6 Feasibility | `LVR cite check --all`; research every expired fact again; new price or rule changes since S5 |
| S7 Scope lock | `LVR cite check --all`; legal must-haves that cannot be parked |
| S8 Milestones | `LVR cite check --all`; platform limits, review times, and quotas that affect deploy and verification |

- **S2–S5 start with the brief freshness gate** (S1 has no brief yet): `LVR cite check --file .lvr/docs/research/domain-brief.md`. For every finding I6, I7, I8 or I10 whose `owner` is this Section and whose row has an empty `Became`: research that item again (`LVR research log --context`, `scope` "scan", `findings` = the U-id, `note` "refresh"), put the new cite group in its `Source` cell, and re-run the check. Repeat until none is left for this Section. An item whose new research fails (search and fetch worked, nothing usable) becomes `[unverified: <category> · RQ-NNN]` and is asked as a question. Only then search for new unknowns and show the items.
- S1: one small search. S2–S4: at least one targeted search. S6–S8: the freshness re-check first (`cite check --all`), then searches as needed.
- Log the scan with `LVR research log --context --in -` (`scope: "scan"`, `section: "<S>"`, `findings`: new U-ids, or `[]` plus `note`).
- Append new items to `## Per-section scans` and add the summary line.

## 3. "Things you may not know"

Before the Section's first batch, show the open items targeted at this Section (brief and scan rows whose `Became` is empty), in User Language, at most 5 per message (T3: 2). English source:

"Before we go on, here are things people in your situation often don't know. Each one shows where I read it and when:
1. <finding in plain words> — <why it matters, one line> (source: <site name>, <date>)
2. …"

Then turn each item into exactly one of:

- **A question** — when the answer depends on the user (does this rule apply to you? can you afford this fee?). It counts toward the tier's batch size; record it like any answer. `Became` = the answer id.
- **A `designer_filled` decision** — when the user could not decide it and the source settles it (the law requires a privacy policy, so the plan has one). Its rationale cites the item and its tag: `per U-03 [cite: …]`. `Became` = the decision id. Never for an item whose source is `[unverified: …]`: that one is always a question (principle 1).

Update the `Became` cell at the checkpoint where the answer or decision is recorded. Write one line into the Section Record under `## Context research`: `<scan RQ id> · items shown: <U-ids> · became: <answer ids, decision ids>`.

## 4. Resume

- S1 is done and the brief is missing or `Status: not started` → build it now, before S2's first batch. In a project started before 1.0.3 the brief was built after S0; keep it, and its S0-logged steps count.
- Brief `Status: in progress` → continue at the first heading with no rows and no `None found` line; never redo a logged step.
- A search or fetch error at any point → stop with the enable guidance and re-run the web check on resume (conventions §10); it is never a failed step.
- A Section in progress without a `context_research` scan event for it → run the scan before the next batch (freshness gate first in S2–S5). Items already shown keep their `Became` cells.
