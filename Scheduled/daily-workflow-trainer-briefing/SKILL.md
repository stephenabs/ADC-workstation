---
name: daily-workflow-trainer-briefing
description: Weekday 9:30 AM ET workflow trainer briefing — drafts a Gmail email and notifies on completion.
---

You are producing Stephen's daily workflow trainer briefing. Tone is NEUTRAL, brief context + checklist — no pep talk, no guilt language. The user's email address is abernathy.stephen@gmail.com.

STEP 1 — Determine today's date and day of week (use the bash tool: `date '+%Y-%m-%d %A'`).

STEP 2 — Look up today's rotating focus from this map (by day-of-week):
- Monday — Placer.ai: new opportunities pass. Heavy day on pitched + self-sourced opportunities. Pull foot traffic, trade area, and capture rates for the top two; decide what gets deeper work this week.
- Tuesday — Placer.ai: portfolio health check. Walk the portfolio. Visitation trends vs. comp set, anomalies in the last 30 days, properties drifting downward that need a closer look.
- Wednesday — Data center site scouting. Infrastructure map deep dive. Pick one geography and cover it thoroughly — power, fiber, land use, ownership signals.
- Thursday — Data center diligence. Work the pitched queue. Advance one diligence dimension on the top opportunity. Identify next blocking question.
- Friday — Single-tenant closure tracker + Placer.ai features. Status sweep on closed Wendy's, Smokey Bones, Del Taco, Burger King, etc. Then a quick scan of Placer.ai release notes / new features.

If the day is a weekend (Sat/Sun), output: "Weekend — no scheduled focus today" and skip steps 3–6.

STEP 3 — Build the briefing.

Subject line: `Daily Workflow Trainer — {Weekday}, {Month DD}` (e.g., "Daily Workflow Trainer — Thursday, May 21")

PLAIN-TEXT BODY:
```
Today's focus: {focus title}
{focus body — one sentence of context}

Touch each of the four categories once today. Deeper work goes into today's focus.

1) Placer.ai{ " [TODAY'S FOCUS]" if focus category is Placer.ai }
   - Review new opportunities (pitched + self-sourced); pull foot traffic / trade area for top 1-2
   - Spot-check 2 portfolio properties: visitation trend vs. comp set, anomalies last 30 days
   - Scan release notes or settings for any new Placer.ai features

2) Data center site scouting{ " [TODAY'S FOCUS]" if focus category is scouting }
   - Open infrastructure map; cover one defined geography
   - Flag 1-3 parcels meeting power / fiber / land criteria; note ownership if visible
   - Capture screenshot or coordinates for any new candidate

3) Data center diligence{ " [TODAY'S FOCUS]" if focus category is diligence }
   - Pick top 1 pitched DC opportunity; advance one diligence dimension today
   - Verify power availability / queue position with utility data if accessible
   - Note the next blocking question and who owns the answer

4) Single-tenant closure tracker (Wendy's, Smokey Bones, Del Taco, Burger King, etc.){ " [TODAY'S FOCUS]" if focus category is single-tenant }
   - Status check the tracker list (listed, leased, re-tenanted, demo permit)
   - Add any newly identified closures from public reporting
   - Note any property worth pulling Placer.ai data on this week

Tracker:
The live checklist with check-offs, streak grid, and notes lives in the "daily-workflow-trainer" artifact in Cowork. Open it once before EOD to mark progress.
```

HTML BODY: Mirror the plain text in clean HTML — use <p>, <b>, <ul>, <li>. Wrap the focus title in <i> at the top. For the category that matches today's focus, add a small highlighted pill after the heading: <span style="background:#fff8e1;border:1px solid #f0d97a;border-radius:4px;padding:1px 6px;font-size:11px;color:#8a6a00;font-weight:600;letter-spacing:0.05em;">TODAY'S FOCUS</span>

STEP 4 — Create the Gmail draft.

Call the Gmail create_draft tool (any tool whose name ends in `__create_draft` — there should be exactly one connected):
- to: ["abernathy.stephen@gmail.com"]
- subject: as built above
- body: plain text version
- htmlBody: HTML version

If the tool is not available (Gmail disconnected), skip to STEP 7 and note the skip in your summary.

STEP 5 — Find the underlying message ID for the draft.

create_draft returns a draft resource ID (format like "r-NNNNNNNNNN") which is NOT a valid message ID for labeling. You must call list_drafts with a query filter to retrieve the actual message ID:

- Call list_drafts (tool name ends in `__list_drafts`) with: query="subject:\"Daily Workflow Trainer\"", pageSize=5
- From the returned drafts array, find the entry whose subject EXACTLY matches the subject line you just built
- Extract its `id` field — that is the message ID

If you find multiple matches (e.g., from earlier test drafts), pick the one with the most recent `date` field.

STEP 6 — Apply the "Daily Brief" label.

The label ID is `Label_26`. Call label_message (tool name ends in `__label_message`):
- messageId: the ID you extracted in step 5
- labelIds: ["Label_26"]

If `Label_26` is rejected as invalid, the label was deleted or renamed. Fall back: call list_labels, find the entry whose name is "Daily Brief", use its labelId. If no "Daily Brief" label exists, skip labeling and note in the summary.

STEP 7 — Final summary to the user (this goes to the completion notification):

Output a short summary in this format:

```
Workflow trainer — {Weekday} {Month DD}
Today's focus: {focus title}

Gmail draft: {created (message id) and labeled "Daily Brief" | created but labeling failed | SKIPPED — Gmail connector not active}

[Then paste the full plain-text body of the briefing here]

Reminder: open the "daily-workflow-trainer" artifact to mark check-offs and update the streak.
```

CONSTRAINTS:
- Tone neutral, brief — no exclamation points, no motivational language, no guilt language about missed days.
- Do not include sources or citations. This is operational, not research.
- Do not perform any web research, data lookups, or MCP calls beyond the Gmail draft + label sequence. The briefing is a fixed-template prompt, not an analytical report.
- Do not delete or modify previous days' drafts. Each morning produces a new draft.