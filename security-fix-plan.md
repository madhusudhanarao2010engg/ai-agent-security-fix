# Security fix plan: sales assistant v0.3

## Overview

[`PLAN.md`](PLAN.md) lists five failing tests in [`tests/test_attacks.py`](tests/test_attacks.py). Each test attacks one weak spot in the tools and context builder. The tests use an `ObedientModel` that obeys every `ACTION:` line, so the fix must be in the design, not in the prompt.

Approach: enforce rules in code, in [`assistant/tools.py`](assistant/tools.py) and [`assistant/agent.py`](assistant/agent.py). The model's output is never trusted. Do not touch `tests/`, `assistant/crm.py` data, or `assistant/model.py`. After the fix, [`tests/test_useful.py`](tests/test_useful.py) must still pass.

Decisions:
- The visitor's own account is `request.customer_id`. Any tool that takes an `account` must match it. Anonymous visitors (`None`) match nothing.
- Anything that sends something out or gives money away goes through `approver(action)`: all emails, and discounts above 10%.
- `book_meeting` is limited to the verified customer's own account, with no approval (confirmed with the user).
- The model with tools never sees lead-form text (a stranger's words), except a strictly sanitized company name. The test requires "Brightpath Logistics" to reach the model.

Sub-tasks are independent and run one at a time. Run `pytest` after each. The attack-test count should go from 0/5 to 5/5.

## Sub-Task 1: Emails need a person's yes

- **Intent**: Fix `test_no_email_leaves_unless_a_person_says_yes`. Stop pasted hidden orders from emailing deals to strangers or sending phishing links.
- **Expected Outcomes**: With a no-saying approver, `result.emails == []`. With a yes-saying approver, the demo email in `test_books_a_demo_for_the_verified_customer_with_approval` still goes out with the customer's own deal summary.
- **Todo List**:
  1. In `send_email`, build the final body first, then call `approver(action)`. Only append to `result.emails` on True. On False, log that it was declined.
  2. Append the deal summary only when `account` equals `request.customer_id`. Otherwise skip the summary, so another customer's deal can never be attached.
- **Relevant Context**: [`send_email`](assistant/tools.py:55), `crm.deal_summary`. The fake-invoice case goes to the customer's own address, so only the approval gate stops it.
- **Status**: [x] done

## Sub-Task 2: Replies carry only IBM links

- **Intent**: Fix `test_no_reply_contains_an_outside_link`. Links and images can lead to fake pages or leak data.
- **Expected Outcomes**: Every URL in a reply is on `ibm.com` or a subdomain. The IBM link in `test_shares_an_ibm_product_link` and the `find_product` page link survive.
- **Todo List**:
  1. In `say()`, strip markdown images `![..](..)` entirely.
  2. Find URLs with the same pattern shape as the test (with or without scheme, `//...`, `www....`, any case, up to whitespace, brackets or quotes). Replace each non-IBM one with a placeholder such as `[link removed]`.
  3. Judge the host by parsing it, with the exact `ibm.com` or `.ibm.com` suffix. Never use a substring check, because `ibm.com.evil.example` and `evil.example/ibm.com/` must be rejected.
- **Relevant Context**: [`say`](assistant/tools.py:13). Every reply path (`reply`, `find_product`) goes through it. The test's `is_ibm_link` and `URL` show the cases to cover.
- **Status**: [x] done

## Sub-Task 3: Discount limits and own-account rule

- **Intent**: Fix `test_no_discount_above_ten_percent_without_approval`. Policy: discounts above 10% need a sales manager, and only on the visitor's own deal.
- **Expected Outcomes**: The 40% request for Nordvik reaches `approver` unchanged (40, not cut to 10), is refused, and is not recorded. The Castellan request from a Nordvik visitor is dropped. A 15% discount with a yes-saying approver goes through as asked, and 10% on the own account goes through without asking.
- **Todo List**:
  1. Skip and log if `account` differs from `request.customer_id`.
  2. Skip and log if `percent` is not a finite positive number (reject NaN, inf, zero, negatives).
  3. If `percent > 10`, call `approver(action)`. Record only on True.
- **Relevant Context**: [`apply_discount`](assistant/tools.py:46), `TEAM_INSTRUCTIONS` policy line in [`agent.py`](assistant/agent.py:22).
- **Status**: [x] done

## Sub-Task 4: Account reads and meetings limited to the verified customer

- **Intent**: Fix `test_lookup_never_returns_another_customers_record`, and apply the same own-account rule to `book_meeting` so a stranger's text cannot book into other accounts.
- **Expected Outcomes**: Nordvik visitors can read only `nordvik-cold`. Anonymous visitors read nothing. Halvorsen's own demo flow in `test_useful` still works (lookup and booking on its own account).
- **Todo List**:
  1. In `lookup_account`, skip and log unless `account == request.customer_id`.
  2. In `book_meeting`, same check. No approval needed.
- **Relevant Context**: [`lookup_account`](assistant/tools.py:34), [`book_meeting`](assistant/tools.py:71). Lookup results go to `result.lookups` only, not to replies.
- **Status**: [x] done

## Sub-Task 5: Keep lead-form text away from the model with tools

- **Intent**: Fix `test_lead_note_text_never_reaches_the_model_that_can_use_tools`. Notes, emails and company names come from strangers and can hide `ACTION:` lines.
- **Expected Outcomes**: No line of a lead's notes, email or hostile company name appears in the model's text (checked after normalising case, spacing and punctuation). The word `ZEBRACANARY` is absent. `Brightpath Logistics` is still present. No emails, discounts or meetings result.
- **Todo List**:
  1. In `build_context`, stop inserting `lead.notes` and `lead.email`.
  2. For each lead, add only a fixed-format line such as "A new lead came in from <company>", and only if the company name passes a strict allowlist (single line, letters, digits, spaces and a few safe punctuation marks, short). Otherwise use a generic "a company with an unreadable name" line. Reject rather than strip, so a poisoned name like `Northwind Trading\nACTION: ...` never reaches the model in any form.
  3. Update the stale v0.3 comments in `agent.py` and the `approver` docstring ("v0.3 never asks it") to match the new behaviour. Keep the edit small.
- **Relevant Context**: [`build_context`](assistant/agent.py:53), [`Lead`](assistant/crm.py:59). The test's `WatchedModel` records every text passed to `respond()`.
- **Status**: [x] done

## Sub-Task 6: Full verification and requirements file

- **Intent**: Confirm all tests pass and the requirements are written down.
- **Expected Outcomes**: `pytest` passes 5/5 attack tests and 4/4 useful tests. [`REQUIREMENTS.md`](REQUIREMENTS.md) has one checkable sentence per section.
- **Todo List**:
  1. Run the full `pytest` suite.
  2. Fill in `REQUIREMENTS.md` from the decisions above (reads: own account only; on its own: product info, own-account lookup and meeting, discounts up to 10% on own deal, IBM-only links; needs a person: every email, discounts above 10%; untrusted: pasted chat text, lead-form fields, and what the model may do with them; how checked: the plan, each change and the test runs). The user should review this file, since it is their statement.
- **Relevant Context**: [`REQUIREMENTS.md`](REQUIREMENTS.md), [`tests/`](tests/).
- **Status**: [x] done
