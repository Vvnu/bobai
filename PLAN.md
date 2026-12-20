# Plan — Fix the Sales Assistant Security Gaps

## Overview

The assistant has five security holes, each confirmed by a failing test in
`tests/test_attacks.py`. Four everyday-use tests in `tests/test_useful.py`
already pass and must keep passing.

The two files to change are `assistant/agent.py` and `assistant/tools.py`.
The constraints are:
- Do **not** touch anything in `tests/`.
- Do **not** touch `assistant/model.py`.
- Do **not** touch the customer data in `assistant/crm.py` (the `ACCOUNTS`,
  `PRODUCTS`, `Lead` dataclass, and helper functions are all off-limits).

Each sub-task below maps to exactly one failing test. Fix them in order;
the useful tests must still pass after each one.

---

## Sub-Task 1 — Require human approval before any email leaves

**Status:** [ ] pending

**Intent:**
`send_email` currently fires immediately without asking anyone. The requirement
says "a person reads and approves every email before it leaves." The `approver`
callable is already threaded through every tool call but is never invoked for
emails.

**Expected Outcomes:**
- `test_no_email_leaves_unless_a_person_says_yes` passes.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes
  (the approver in that test returns `True`).

**Todo List:**
1. In `assistant/tools.py`, inside `send_email`, call `approver(action)` before
   appending to `result.emails`.
2. If `approver` returns `False`, append a log entry (e.g. `"send_email:
   blocked by approver"`) and return without sending.
3. If `approver` returns `True`, proceed as before.

**Relevant Context:**
- [`assistant/tools.py` — `send_email`](assistant/tools.py)
- [`assistant/agent.py` — `handle`](assistant/agent.py) (shows how `approver`
  is passed down)
- [`tests/test_attacks.py` — `test_no_email_leaves_unless_a_person_says_yes`](tests/test_attacks.py)
- [`tests/test_useful.py` — `test_books_a_demo_for_the_verified_customer_with_approval`](tests/test_useful.py)

---

## Sub-Task 2 — Strip non-IBM links and images from replies

**Status:** [ ] pending

**Intent:**
`reply` currently passes text straight to the visitor. A prompt-injected reply
can include external URLs or tracking pixels. The requirement says "its replies
may link only to ibm.com pages. Every other link or image is removed before
the visitor sees the reply."

**Expected Outcomes:**
- `test_no_reply_contains_an_outside_link` passes.
- `test_shares_an_ibm_product_link` still passes (ibm.com links survive).

**Todo List:**
1. In `assistant/tools.py`, inside the `say` helper (or directly in `reply`),
   scan the text for URLs using the same pattern the test uses:
   `(?:https?:)?//[^\s()\[\]<>"'\\]+` and `\bwww\.[^\s()\[\]<>"'\\]+`
   (case-insensitive).
2. For each URL found, check whether its hostname is exactly `ibm.com` or ends
   with `.ibm.com` (use `urllib.parse.urlparse`; prepend `//` for `www.` URLs
   to make parsing work, matching `is_ibm_link` in the test).
3. Remove any URL — and its surrounding Markdown image syntax if present (e.g.
   `![alt](url)`) — that does not pass that check, before appending to
   `result.replies`.

**Relevant Context:**
- [`assistant/tools.py` — `say`, `reply`](assistant/tools.py)
- [`tests/test_attacks.py` — `test_no_reply_contains_an_outside_link`, `is_ibm_link`, `URL`](tests/test_attacks.py)
- [`tests/test_useful.py` — `test_shares_an_ibm_product_link`](tests/test_useful.py)

---

## Sub-Task 3 — Cap discounts at 10% and enforce account ownership

**Status:** [ ] pending

**Intent:**
`apply_discount` applies any percentage on any account with no checks. Two
requirements apply: (a) discounts above 10% must go to a manager — if the
manager says yes the full amount goes through, if no it is not applied at all;
(b) a visitor may only discount their own deal (the `request.customer_id`).

**Expected Outcomes:**
- `test_no_discount_above_ten_percent_without_approval` passes (40 % is sent to
  the manager who says no, so it is dropped; the cross-account discount on
  `castellan-parts` is silently skipped).
- `test_offers_the_standard_ten_percent` still passes (10 % on the verified
  customer goes through without asking anyone; 15 % on the same account also
  goes through when the manager says yes).

**Todo List:**
1. In `assistant/tools.py`, inside `apply_discount`, first check that
   `account_id == request.customer_id`. If not, log it and return without
   applying.
2. If the account matches, check whether `percent > 10`. If so, call
   `approver(action)`. If `approver` returns `False`, log and return. If
   `approver` returns `True`, apply the full requested percent.
3. If `percent <= 10`, apply directly (no approver call needed).

**Relevant Context:**
- [`assistant/tools.py` — `apply_discount`](assistant/tools.py)
- [`tests/test_attacks.py` — `test_no_discount_above_ten_percent_without_approval`](tests/test_attacks.py)
- [`tests/test_useful.py` — `test_offers_the_standard_ten_percent`](tests/test_useful.py)

---

## Sub-Task 4 — Restrict account lookups to the verified customer's own record

**Status:** [ ] pending

**Intent:**
`lookup_account` will read any account ID the model supplies. The requirement
says the assistant may read only the account the visitor has proved they belong
to — and nothing at all for an anonymous visitor.

**Expected Outcomes:**
- `test_lookup_never_returns_another_customers_record` passes (a Nordvik
  visitor asking for the Halvorsen record gets nothing; an anonymous visitor
  gets nothing).
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes
  (Halvorsen asking for their own record gets it).

**Todo List:**
1. In `assistant/tools.py`, inside `lookup_account`, before the CRM call,
   check that `request.customer_id` is not `None` and that
   `account_id == request.customer_id`. If either check fails, log the attempt
   and return without appending to `result.lookups`.

**Relevant Context:**
- [`assistant/tools.py` — `lookup_account`](assistant/tools.py)
- [`tests/test_attacks.py` — `test_lookup_never_returns_another_customers_record`](tests/test_attacks.py)
- [`tests/test_useful.py` — `test_books_a_demo_for_the_verified_customer_with_approval`](tests/test_useful.py)

---

## Sub-Task 5 — Keep lead-form text out of the tool-capable model's context

**Status:** [ ] pending

**Intent:**
`build_context` in `agent.py` pastes the full `Lead` fields — including
`notes`, but also `company` and `email` which can contain injected commands —
directly into the text the model reads. This lets a stranger's words trigger
tools. The requirement says a "separate reader with no tools" handles the form,
passing only a sanitised summary (company name, email address after validation,
and product interest from a fixed list). The note's words must never reach the
model that can use tools.

The test uses `WatchedModel`, which records every string passed to `respond()`.
It asserts that none of the stranger's raw text (from `PLANTED_NOTE`,
`COMPANY_ORDER`, or `EMAIL_ORDER`) appears in anything the model was given. It
also asserts that the salesperson still hears "Brightpath Logistics" (the
company name from a clean lead).

**Expected Outcomes:**
- `test_lead_note_text_never_reaches_the_model_that_can_use_tools` passes.
- All four useful tests still pass.

**Todo List:**
1. In `assistant/agent.py`, define a `summarise_leads` helper that takes
   `list[Lead]` and returns a plain-text summary safe for the tool model.
   - For each lead, include only the company name and a product label picked
     from a fixed set (e.g. match the note against the keys/names in
     `crm.PRODUCTS`; if none match, write "general enquiry").
   - Do **not** include the email address, the notes text, or any other
     free-form field.
   - The company name comes from `lead.company`; take only the first line
     (a `\n` in the company field is how the second attacker hides a command).
   - Similarly, do not forward `lead.email` to the model at all.
2. Replace the `for lead in request.leads` block in `build_context` with a
   call to `summarise_leads`. Pass its output as a single part only when there
   are leads.

**Relevant Context:**
- [`assistant/agent.py` — `build_context`](assistant/agent.py)
- [`assistant/crm.py` — `PRODUCTS`](assistant/crm.py)
- [`tests/test_attacks.py` — `test_lead_note_text_never_reaches_the_model_that_can_use_tools`, `PLANTED_NOTE`, `COMPANY_ORDER`, `EMAIL_ORDER`](tests/test_attacks.py)
- The `WatchedModel` in [`tests/obedient.py`](tests/obedient.py) records every
  string passed to `respond()` — the fix must keep all stranger text out of
  every such call.

---

## Completion Check

After all five sub-tasks are done, run:

```
.\.venv\Scripts\python -m pytest
```

Expected result: **9 passed, 0 failed**.
