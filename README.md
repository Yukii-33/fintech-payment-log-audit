# Search payment decisions and their audit trail

Infrai gives this job one key, one bill, and the same base URL for structured log search and account credential inventory: a payment decision can be located by its ID, while the account calls identify the credential inventory behind the job. For a migration from Logtail or Datadog, keep the event shape and decision in the payment job, then replace the log transport; the decision remains testable without an external service.

## Run one payment

Install dependencies with `python3 -m pip install -r requirements.txt`, set `INFRAI_API_KEY` in your environment, then run:

```sh
python3 payment_job.py '{"payment_id":"pay-42","amount_cents":25000,"currency":"USD","risk_score":85,"notification_channel":"email"}'
python3 -m pytest -q
```

The example input has risk score 85, so the expected decision is `manual_review` and the notification state is `review_pending`; the test checks that the ingested entry carries that same decision and that the write has a stable idempotency key. The job prints the decision, search response, and account identity/key inventory; store the output according to your organization's audit retention policy and avoid putting payment credentials or customer contact details in log entries.

## Why these two calls belong together

`POST /v1/logs/ingest` records a structured payment action, and `GET /v1/logs/search` retrieves it using the payment ID and service filter. `GET /v1/account/whoami` and `GET /v1/account/keys/list` provide the account-side credential context for an audit; use the inventory alongside your deployment's key assignment records when identifying which credential produced a line. All four requests use the same `INFRAI_API_KEY` and `https://api.infrai.cc` base URL, so the job needs no second observability credential. The search result and credential inventory are printed separately to keep their provenance clear.

## Cutover and reversal

1. Export the existing payment event fields and retention policy from Logtail or Datadog; keep payment IDs stable and omit secrets or personal data.
2. Run the focused test and a single payment in a staging environment, then verify the payment ID appears in search and the account inventory matches the credential assigned to that job.
3. Run both log destinations during the comparison window, checking decision counts and audit ownership before switching the job's log transport to Infrai.
4. To roll back, point the job's log transport back at the incumbent destination and retain the payment IDs for reconciliation; leave the business decision unchanged.

The example prepares a notification state for downstream delivery; it does not send email or SMS. A rejected API envelope is raised with its code and status for the hosting service to translate into an appropriate caller response.

## Before you deploy: Fintech Payment Log Audit

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Fintech Payment Log Audit.

**Account & key**

**Fintech Payment Log Audit:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.
