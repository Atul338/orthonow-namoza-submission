# Task 3 — Integration Design

**HubSpot CRM + WhatsApp (Karix) + Google Ads integration for the OrthoNow
consultation landing page.**

## Question 1 — End-to-end architecture

I recommend a **direct API integration** through a custom backend endpoint —
not Zapier, Make, or HubSpot's native form embed. Native embed only solves the
HubSpot leg; it has no path to Karix or Google Ads. Zapier and Make introduce
multi-second step-latency per hop and retry logic we can't finely control,
which is risky against a hard 2-minute SLA on a healthcare lead. A backend we
own gives us precise control over sequencing, retries, and logging.

**Flow:**

```
Landing Page (form JS)
        ↓
Backend API (serverless — AWS Lambda + API Gateway)
        ↓
HubSpot Contacts Search + Upsert API
        ↓
Karix WhatsApp API
        ↓
Google Ads Conversion (server-side — GTM server container / Enhanced Conversions)
        ↓
Logging & Monitoring (CloudWatch / Datadog)
```

The frontend never calls HubSpot, Karix, or Ads directly — it POSTs form data
to our backend, keeping all API keys server-side. The backend then pushes the
three downstream jobs onto an SQS queue so they run **in parallel**; a slow
HubSpot response never delays the WhatsApp send, and vice versa.

## Question 2 — Biggest failure point

**HubSpot's default deduplication runs on email — and this form has no email
field.** Left unhandled, every resubmission from the same patient (a common
pattern in Indian healthcare lead-gen, where people call back or refill the
form) creates a duplicate contact, fragmenting their history and breaking
attribution reporting.

**Fix:** before writing anything, the backend calls the HubSpot Contacts
**Search API** filtered on phone number (registered as a searchable custom
property). If a match exists, we **PATCH** it — updating Source, Lead Status,
and Clinic Preference. If not, we **POST** a new contact.

**Retry strategy:** HubSpot calls retry 3× with exponential backoff (1s, 4s,
16s). Persistent failures drop the payload onto a dead-letter queue and fire a
Slack alert for manual entry — no lead is silently lost.

**The trap question — same phone, different names:** the search-by-phone
lookup finds the existing contact. We do **not** silently overwrite the name.
Instead we update lead metadata (Source, Lead Status, Clinic Preference,
timestamp) and log the new name as a timeline note flagged for manual review,
since a shared number usually means a family member booking on someone else's
behalf — not bad data. This keeps the record clean without discarding a real
second enquiry.

## Question 3 — Protecting the 2-minute WhatsApp SLA

**What can break it:**
- Karix rate limits or API downtime
- An unapproved/expired WhatsApp message template
- Malformed phone numbers (missing `+91`, extra digits)
- Queue backlog if a traffic spike outpaces worker throughput
- Cold-start latency on the serverless function
- Network issues between our backend and Karix

**Monitoring:**
- Timestamp form-submit vs. Karix's delivery-confirmation webhook; compute the
  delta for every message.
- Feed that delta into a **dashboard** (Datadog/CloudWatch) tracking p50/p95
  latency in real time.
- **Alert** the on-call channel if p95 latency exceeds ~90 seconds — before
  the SLA is actually breached, not after.
- **Retry threshold:** 2 retries on failure with short backoff (message
  sends are time-sensitive, so backoff stays short — 5s, 15s — unlike the
  HubSpot retry curve).
- **Dead-letter queue:** after retries are exhausted, the message drops to a
  DLQ with the patient's phone number and payload, triggering an alert so a
  human can send the confirmation manually within the SLA window.
- Weekly review of DLQ volume as a leading indicator of Karix reliability or
  template-approval issues before they become a pattern.
