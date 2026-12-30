---
name: visa-remote-fit
description: Help a non-US or relocating candidate find remote tech roles with visa sponsorship and workable time zones, separating where a job can be done remotely from which country employs the worker. Use when the user mentions visa sponsorship, relocation, remote from a specific country, or time-zone overlap.
---

# Remote and visa-sponsoring role fit

"Remote" and "visa sponsorship" answer different questions: remote describes where you sit, while sponsorship describes which country employs and sponsors you.

## Search steps

1. Ask or infer the candidate's current country of residence, the country they want to be employed in (if different), and whether they already hold a work permit there.
2. Search with `search_jobs` setting `visa_sponsorship: true` and, if helpful, `work_mode: ["remote"]`, `regions`, or `countries`. Keep `visa_sponsorship: true` on so non-sponsoring roles stay out of the result set.
3. On each promising candidate, call `get_job` and check three things before recommending it:
   - Which countries or regions are listed on the posting. A role tagged for one specific country usually means relocation into that country's legal entity, not remote employment anywhere.
   - Whether the stated application flow runs through an employer ATS link (`apply_url`) and whether the original posting is still open.
   - Salary or currency context when present (never convert or estimate missing salary numbers without stating the assumption).
4. Explain the match per role in plain terms:
   - **Visa signal**: state that the posting is tagged for sponsorship and still requires confirming details on the employer's form.
   - **Location and time zone fit**: compare the role's listed countries or regions with where the candidate sits, and flag time-zone overlap risk when the team location implies odd working hours (for example US-only team hours for an Asia-based candidate).
5. Offer to save the strongest matches with `save_job` or set up an alert with `subscribe` so new matching postings arrive by email.

## Guardrails

- Never tell a candidate they are legally eligible to work in a country; distinguish what the job ad states from immigration advice.
- Never infer sponsorship from company size or brand name. If sponsorship is not tagged or stated on the posting, say it is unconfirmed.
- Do not submit applications automatically or promise the agent will apply on the user's behalf.
