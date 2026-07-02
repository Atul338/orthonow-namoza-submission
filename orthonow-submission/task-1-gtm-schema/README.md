# Task 1 — GTM Event Schema

OrthoNow measurement framework: every event required to move from pageview-only
tracking to a full booking-funnel + call/WhatsApp/content engagement schema.

Full narrative version (with rationale, GA4 funnel setup, and Google Ads
recommendation) lives in the Task 3 consulting deliverable; this file is the
schema itself in submission-ready table + JSON form.

---

## Event Schema Table

| Event Name | Business Purpose | GTM Trigger Type | Trigger Conditions | Key Parameters | GA4 Event Name | Conversion? | GA4 Report / Audience Used |
|---|---|---|---|---|---|---|---|
| `page_view` | Baseline traffic measurement for every page. | Built-in / Initialization | Fires on every page load | `page_location`, `page_title`, `page_referrer` | `page_view` | No | Traffic Acquisition, Landing Page report |
| `clinic_page_view` | Which of the 9 clinics/specialties drive the most organic interest. | Page View | Page Path matches `^/clinics/.*` | `clinic_location`, `clinic_city`, `specialty_offered` | `clinic_page_view` | No | Exploration: sessions by clinic_location; "Location Interest" audience |
| `booking_form_start` | Marks true funnel entry (opened the widget), distinct from landing on the page. | Custom Event (dataLayer) | `event` equals `booking_form_start` | `form_id`, `entry_point`, `clinic_location` | `booking_form_start` | No | Funnel Exploration Step 0; "Started Booking" audience |
| `booking_step1_complete` | Confirms clinic + specialty selected. | Custom Event (dataLayer) | `event` equals `booking_step_complete` AND `step_number` equals `1` | `step_name`, `clinic_location`, `specialty`, `form_id` | `booking_step1_complete` | No | Funnel Exploration Step 1; "Booking Step 1" audience |
| `booking_step2_complete` | Confirms patient contact info entered — highest expected drop-off point. | Custom Event (dataLayer) | `event` equals `booking_step_complete` AND `step_number` equals `2` | `step_name`, `preferred_date`, `clinic_location`, `specialty` | `booking_step2_complete` | No | Funnel Exploration Step 2; drop-off diagnostic |
| `booking_confirmed` | The macro-conversion — a confirmed appointment. | Custom Event (dataLayer) | `event` equals `booking_step_complete` AND `step_number` equals `3` | `booking_id`, `clinic_location`, `specialty`, `form_id` | `booking_confirmed` | **Yes** | Conversions report; Google Ads Primary Conversion; "Booked Patients" audience |
| `generate_lead` | GA4's standard recommended event name, fired alongside `booking_confirmed`. | Custom Event (same trigger) | Fires as a second GA4 tag on the Step 3 trigger | `value`, `currency`, `lead_type` | `generate_lead` | **Yes** | GA4 standard Lead reports; Ads recommended Lead goal |
| `call_now_click` | Phone-call intent across Homepage, clinic pages, LP. | Click — Just Links | Click URL starts with `tel:` OR class contains `call-now-btn` | `click_url`, `page_path`, `page_type` | `call_now_click` | **Yes** | Call intent by page-type Exploration; Ads secondary conversion |
| `phone_click_from_landing_page` | Isolates LP-specific phone clicks for clean ad attribution via gclid. | Click — Just Links | Page Path equals `/book-a-consultation` AND Click URL starts with `tel:` | `click_url`, `gclid`, `utm_campaign` | `phone_click_from_landing_page` | **Yes** | LP true-conversion-rate report; Ads secondary conversion |
| `whatsapp_click` | Engagement with the floating WhatsApp widget. | Click — Just Links | Click URL contains `wa.me` | `click_url`, `page_path`, `widget_position` | `whatsapp_click` | **Yes** | Channel engagement report; "WhatsApp Engaged" audience |
| `patient_guide_form_submit` | Micro-conversion: name + phone submitted to unlock the PDF. | Form Submission (or Custom Event) | Form ID equals `patient-guide-form` | `form_id`, `lead_source_page`, `phone_provided` | `patient_guide_form_submit` | No | Lead-magnet funnel Step 1 |
| `patient_guide_download` | Confirms the PDF was actually delivered. | Click (or Custom Event) | Click URL ends `.pdf` AND Page Path equals `/patient-guide` | `file_name`, `file_url`, `page_path` | `patient_guide_download` | **Yes** | Content engagement report; "Guide Downloaders" audience |
| `blog_scroll_25` | Earliest content-engagement checkpoint. | Scroll Depth | Vertical 25%; Page Path contains `/blog/` | `percent_scrolled`, `page_path`, `article_category` | `blog_scroll_25` | No | Content engagement Exploration |
| `blog_scroll_50` | Mid-article engagement checkpoint. | Scroll Depth | Vertical 50%; Page Path contains `/blog/` | `percent_scrolled`, `page_path`, `article_category` | `blog_scroll_50` | No | Content engagement Exploration |
| `blog_scroll_75` | Deep-read checkpoint. | Scroll Depth | Vertical 75%; Page Path contains `/blog/` | `percent_scrolled`, `page_path`, `article_category` | `blog_scroll_75` | No | Content engagement Exploration |
| `blog_scroll_90` | Near-complete readers — highest-intent content audience. | Scroll Depth | Vertical 90%; Page Path contains `/blog/` | `percent_scrolled`, `page_path`, `article_category` | `blog_scroll_90` | No | "Engaged Blog Readers" remarketing audience |
| `session_engaged` | GA4's automatic engagement flag — context for Smart Bidding quality. | Automatic (GA4-computed) | No GTM build required | `engagement_time_msec`, `session_engaged`, `entrances` | `user_engagement` / `session_start` | No | Engagement Rate metric; quality-traffic qualifier |

**Legend:** Bold **Yes** in the Conversion column = flagged as a GA4 Conversion,
available for Google Ads / Meta CAPI import. `booking_confirmed` is the
recommended **Primary** Google Ads conversion (see Task 3); the other Yes-rows
stay Secondary.

---

## JSON Snippets

### Booking funnel — dataLayer pushes (front-end implements these)

**Step 1 — Location & specialty selected**
```javascript
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 1,
  step_name: "location_specialty_selected",
  clinic_location: "Bengaluru - Indiranagar",
  specialty: "Knee Replacement",
  form_id: "book_consultation"
});
```

**Step 2 — Patient information entered**
```javascript
window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 2,
  step_name: "patient_information_entered",
  clinic_location: "Bengaluru - Indiranagar",
  specialty: "Knee Replacement",
  preferred_date: "2026-07-15",
  form_id: "book_consultation"
});
```

**Step 3 — Booking confirmed**
```javascript
window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 3,
  step_name: "booking_confirmed",
  clinic_location: "Bengaluru - Indiranagar",
  specialty: "Knee Replacement",
  booking_id: "BK123456",
  form_id: "book_consultation"
});
```

> **PII note:** name and phone number are intentionally excluded from every
> dataLayer push. GA4 prohibits PII, and it risks Google Ads account
> suspension. Those fields stay server-side in the CRM only.

### GTM trigger configuration (per booking step)

```json
[
  {
    "triggerName": "CE - booking_step_complete - Step 1",
    "triggerType": "Custom Event",
    "eventName": "booking_step_complete",
    "condition": "step_number equals 1",
    "firesGa4Tag": "GA4 Event - booking_step1_complete",
    "variablesUsed": ["clinic_location", "specialty", "form_id"]
  },
  {
    "triggerName": "CE - booking_step_complete - Step 2",
    "triggerType": "Custom Event",
    "eventName": "booking_step_complete",
    "condition": "step_number equals 2",
    "firesGa4Tag": "GA4 Event - booking_step2_complete",
    "variablesUsed": ["clinic_location", "specialty", "preferred_date"]
  },
  {
    "triggerName": "CE - booking_step_complete - Step 3",
    "triggerType": "Custom Event",
    "eventName": "booking_step_complete",
    "condition": "step_number equals 3",
    "firesGa4Tag": ["GA4 Event - booking_confirmed", "GA4 Event - generate_lead"],
    "variablesUsed": ["clinic_location", "specialty", "booking_id"]
  }
]
```

### Consultation landing page (Task 2) — dataLayer push

```javascript
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  event: "consultation_form_submitted",
  form_name: "orthonow_consultation_form",
  page_name: "book_consultation_landing_page",
  user_name: name,
  phone_length: phone.length
});
console.log(window.dataLayer);
```

**GTM capture:** Custom Event trigger, Event name equals
`consultation_form_submitted` → fires a GA4 Event tag with
`form_name`, `page_name`, `phone_length` attached as event parameters
(`user_name` kept out of GA4 reporting dimensions to avoid storing PII in
GA4 — it's passed through only for internal QA/CRM matching upstream of GA4).
