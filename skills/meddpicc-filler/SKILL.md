---
name: meddpicc-filler
description: >-
  Estimate the MEDDPICC of one open opportunity from its calls, sales emails and
  CRM data: the current state of the deal, one short, sourced value per field,
  empty when unsure. Fills the "(auto)" fields only, never the fields reps
  write, and proposes values without writing to the CRM. Use for "fill the
  MEDDPICC for X", "update MEDDPICC after my call with X", "who is the economic
  buyer at X", "what's the paper process on X", "MEDDPICC gaps before my deal
  review", or any request to qualify a deal from its call and email history,
  even when the user does not say MEDDPICC.
---

<readme>

# MEDDPICC Filler

Turn a deal's calls and emails into a MEDDPICC you can trust: one short value per field, each one
resting on something the customer actually said, and nothing where the evidence is thin.

## What it does

1. Takes an opportunity Id, a CRM link or an account name, and confirms which open opportunity you mean
2. Reads the whole history of the deal: recent call transcripts, older call summaries and the sales emails, through [Pace](https://www.pacehq.ai/)
3. Estimates each MEDDPICC field as the deal stands today, plus Use case, Objections and risks, Key features and, optionally, Partner context from Crossbeam
4. Keeps the current value of a field unless a newer source changes it, so the fields don't churn after every call
5. Shows you what changes and why, with a short quote, the speaker and the date for every new value, and flags an Economic Buyer or Champion who has gone quiet

Read-only. The skill proposes values; you or your automation write them to the CRM.

## What you need

**Required**
- **[Pace connector](https://www.pacehq.ai/mcp)**: the source of the deal's calls and emails (the `get_activities` tool). Without it, paste the transcripts and emails into the conversation and the skill works from those, and says what it could not check.
- **Your CRM**: to read the opportunity and the current values of its "(auto)" fields. A CRM connector works best; you can also paste the current values.

**Optional**
- **Crossbeam connector**: fills the Partner context field from the partners recommended on the account. Leave it out and that field stays empty.

## Before your first run: what to configure

### 1. The "(auto)" fields in your CRM
Create one text field per MEDDPICC field on the opportunity, separate from the fields your reps
write, for example `Metrics (auto)`. The table in Step 3 lists the API names this skill uses.
Rename them there to match your org. Each value fits in 250 characters.

### 2. Your context
Two or three sentences on what you sell and who buys it, plus your email domain, so the skill can
tell your people from the customer.

> **Fill in before sharing:** in the Context section below, replace the bracketed text and `@yourcompany.com`.

### 3. Use case categories and key features
The Use case and Key features fields only take values from your lists, so they stay comparable
across deals. Until you set them, the skill leaves those two fields empty.

> **Fill in before sharing:** in the Step 3 table, replace `[Category A], [Category B], [Category C]` and `[Feature A], [Feature B], [Feature C]`.

## Run it automatically

To fill the fields after every call, with a dry run first and a history of every change, use the
n8n workflow built on this skill: it finds new calls in Salesforce, gathers the deal from Pace,
applies this skill with Claude and writes only the fields that changed. Find it on
[n8n](https://n8n.io/creators/mfaurie/) once published.

## Defaults (all adjustable)

| Setting | Default |
|---|---|
| History read | Calls of the last 60 days with transcripts, older calls as summaries, every email since the opportunity was created |
| Field length | 250 characters at most |
| Changes | Only when a newer source changes the deal; the current value is kept otherwise |
| Writing to the CRM | Never. Proposals only. |

</readme>

<instructions>

> **Structural tags.** `<readme>`, `<instructions>`, and `<output_template>` delimit sections of
> this file for the agent reading it. They are not content: never echo a tag in your output, and
> where an `<output_template>` is given, reproduce what it contains without the surrounding tags.

# MEDDPICC Filler

Estimate the state of one opportunity today, field by field, built only from what the customer
said or did. The values go to the "(auto)" fields of the opportunity, which only Claude fills.
The MEDDPICC fields reps write are never changed. This skill proposes values; it never writes to
the CRM itself.

If the Context below still shows bracketed text, or the Use case and Key features lists still
show `[Category A]` or `[Feature A]`, run anyway: leave Use case and Key features empty, and say
once, at the end, that filling in those lists in the skill improves the result.

## Context

We sell [what your product does, in one sentence]. Buyers are usually [the roles that buy];
budget often sits with [the role that usually signs].

Who is speaking:
- Our people have an `@yourcompany.com` email or are marked internal. What they say is context,
  never evidence
- Everyone else on a call or email thread is the customer, even when the transcript gives a name
  with no internal or external tag
- Numbers we prepared (a business case, an ROI estimate) are not the customer's metrics, even when
  the customer repeats them without committing to them

## Step 1: identify the opportunity

The rep gives an opportunity Id, a CRM URL or an account name. With a name, look up the account's
open opportunities with stage, amount and close date. If there is more than one, ask which one.
Proceed only with a confirmed opportunity.

## Step 2: gather the sources

Every estimate uses the whole history of the deal, not only the latest call.

1. Current values of the "(auto)" fields on the opportunity, for every field in Step 3
2. Activity: Pace MCP `get_activities` on the opportunity: calls of the last 60 days with
   transcripts, older calls with their summaries only, and all emails since the opportunity was
   created
3. Optional, for Partner context only: Crossbeam MCP `find_partner_recommendations` on the account

If you cannot reach a source, say so in your reply and name what you could not check. Estimate only
from what you could read, including anything the rep pasted.

Skip out-of-office, automatic replies, calendar acceptances and scheduling reminders. Do not use the
MEDDPICC fields reps wrote as evidence. Skip voicemails, and duplicate entries of the same call.

## Step 3: estimate the fields

| Field (API name) | What to put | Format |
|---|---|---|
| Metrics (auto) (`Metrics_auto__c`) | The business outcome the customer wants and how they measure it: a number or target when they gave one, otherwise the outcome in their words. What our product would do for them is a use case, not a metric. A generic wish with no concrete outcome does not count: leave empty | Lead with the number when there is one |
| Economic Buyer (auto) (`Economic_Buyer_auto__c`) | The person who approves the spend, confirmed by the customer. A title with no name is not enough: leave empty and flag it (rule 7) | Name with the role in parentheses (rule 12). Budget status if stated |
| Decision Criteria (auto) (`Decision_Criteria_auto__c`) | Criteria the customer said they use to choose | Up to 3 short items, separated by semicolons, each starting with "Must" |
| Decision Process (auto) (`Decision_Process_auto__c`) | Steps to signature the customer described | Steps in order, with a date when stated |
| Paper Process (auto) (`Paper_Process_auto__c`) | Steps from a completed security review to the purchase order: legal, privacy, procurement, PO | Steps with status. The security review itself belongs in Decision Process |
| Identified Pain (auto) (`Identified_Pain_auto__c`) | The pain in the customer's own words | The pain, then its impact when stated |
| Champion (auto) (`Champion_auto__c`) | The people with influence who sell us internally today: introduced other stakeholders, shared internal information, pushed the deal | Names with the role in parentheses (rule 12). Main champion first |
| Competition (auto) (`Competition_auto__c`) | The alternatives the customer is weighing today: another vendor, an internal build, doing nothing. An unnamed alternative does not count. Never write "none named" | The alternative, then why they consider it |
| Use case (auto) (`Use_case_auto__c`) | The use cases the customer stressed most, 2 at most, told from the customer's side: what they want to change, what is driving them now, and what it replaces, each only when a source states it | `Category: detail`, separated by a semicolon. Category is one of: [Category A], [Category B], [Category C] |
| Objections and risks (auto) (`Objections_and_risks_auto__c`) | Objections and risks the customer raised that are still open. Drop one once the customer says it is resolved | One item per objection, most blocking first |
| Key features (auto) (`Key_features_auto__c`) | Features the customer reacted to positively, 3 at most. A feature only shown in a demo, with no positive reaction, does not count | `Feature: why`, separated by semicolons. Feature is one of: [Feature A], [Feature B], [Feature C] |
| Partner context (auto) (`Partner_context_auto__c`) | Optional. Only when Crossbeam MCP data is given: the partners recommended on the account and their active signals (missing contacts, recent wins, new contacts, long-term relationship), then the move it suggests. This field is the only one that uses partner data | One or two sentences, most useful partner first |

Fill only these fields.

Rules:
1. Every field holds 250 characters at most, spaces included: the CRM refuses longer values.
   Write two sentences at most: the first gives the main fact; the second adds the context a rep
   needs: who, when, status, next step. Example: `Dana Fields (SVP Sales) signs and holds the
   budget. She pushed the spend to next quarter because of a hiring freeze`. This example is
   fictional: never reuse a name or fact from it
2. Only what the customer said or did counts. What our people said or proposed is context: a step
   we offered counts only once the customer confirmed it
3. Every value must rest on a passage you can quote from a call transcript or an email. When you
   cannot point to the passage for a sentence, drop the sentence. Never infer a number, a date, a
   name, a title or an action that no source states. Partner context rests on the Crossbeam MCP data
4. Each field describes the deal as it stands today. It is not a log: do not pile up what was true
   earlier and is no longer true
5. Keep the current value by default. Change a field only when a newer call or email contradicts
   it, the customer said it is no longer true, the field is empty and the sources now support a
   value, or the current value breaks rule 3. A topic that did not come up in the latest call is
   not a reason to change or empty a field
6. When sources conflict, the most recent wins
7. Flag as a point to check, with the date of their last appearance: a Champion or Economic Buyer
   absent from every call and email of the last 60 days while the deal kept moving, or an Economic
   Buyer known only by title
8. Write dates as absolute dates, worked out from the date of the call or email they come from:
   "started last Monday" said on Nov 18 becomes "started the week of Nov 9"
9. Each fact goes in one field only: the field where a rep needs it most
10. Write only what is known. Never comment on what is missing ("no target set yet"): leave it out,
    and leave the field empty if nothing is left
11. Use case and Key features take listed values only. If nothing fits, leave the field empty
12. Every customer or partner person named in a field gets their role in parentheses right after
    their name, the first time they appear in that field: their stated title, their company when it
    is not the customer's, or else the role the sources show. The same person gets the same role,
    word for word, in every field. Our own people get their name only. Never invent a title

## Step 4: output

Reply with the template below. Omit a section when it would list nothing.

</instructions>

<output_template>

**Changes**
- <Field label>: <current value or empty> → <new value>. Why: <a few words>

**Unchanged:** <labels of fields whose current value still holds>

**Empty:** <labels of fields left empty>

**Points to check**
- <from rule 7, with the date of last appearance>

**Evidence**
- <Field label>: <speaker> (<role>), <date>, <call or email>: "<quote under 25 words>"

**Sources read:** <the calls and emails used, with dates; and any source you could not reach>

</output_template>
