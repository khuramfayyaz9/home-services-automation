# Home Services Booking Automation (n8n + AI + WhatsApp)

An automation system for small home-service businesses (plumbing, electrical and AC repair). A customer asks for a service through a **web form** or an **AI chat**. The system understands the request, asks for any missing details, books the job, saves everything in Google Sheets and Google Calendar, emails the admin and alerts the technician on WhatsApp.

> **Status:** working prototype. It has been tested with simulated requests and test data. It is not yet used by a real business. See [Known limitations](#known-limitations).

Demo videos (narrated in English): [web form booking](https://youtu.be/mSwLFcKig8E) and [AI chat booking](https://youtu.be/p-ANYAvVUVs). In the chat demo, the customer messages are simulated with a testing tool, because real WhatsApp messages need a published business account. The replies are real WhatsApp messages.

## What it does

- **Two ways in.** A web form collects all details at once. An AI chat accepts free-text messages, asks for what is missing and waits for a clear "yes".
- **Understands free text.** The AI extracts the service, problem, urgency, name and location, and keeps details the customer already gave.
- **Books only after confirmation.** In the chat path, nothing is booked until the customer confirms. A refusal such as "No, do not confirm" does not book.
- **One request, one result.** Each booking creates one sheet row, one calendar event, one admin email and one technician alert.
- **No repeat bookings.** The conversation is reset after a booking, so a second "yes" does not book again.
- **Routes by service.** Plumber, electrician or AC. The service the customer chose is trusted.

## How it works

```
 Web form ─────────────────────────────┐
                                       ▼
 Chat message ─► WF-1 Intake + AI ─► WF-2 Routing ─► WF-3 Booking ─► WF-4b Save booking
                    │  ▲                                  │
                    │  └── session lookup (Google Sheets) │
                    ▼                                     ├─► Admin email (Gmail)
             WhatsApp reply to customer                   ├─► Calendar event (Google Calendar)
             WF-4a Update session                         └─► Technician alert (WhatsApp)
```

## Workflows

| File | Purpose |
|---|---|
| `wf-1-customer-intake-ai.json` | Receives a message through a webhook, loads the customer's session, asks the AI to extract details and decide the next step, builds the reply and sends it on WhatsApp. Calls WF-2 only when the customer has confirmed. |
| `wf-2-service-routing.json` | Routes the request by service type and cleans the data (phone format, service, urgency, booking ID). |
| `wf-3-booking-notification.json` | Emails the admin, creates the calendar event and sends the technician alert. |
| `wf-4a-update-active-session.json` | Saves or updates the conversation state in Google Sheets. Clears the session after a booking. |
| `wf-4b-crm-lead-storage.json` | Adds the finished booking to the bookings sheet. |
| `wf-6-web-form-intake.json` | Hosts the web form, cleans the answers and sends them to WF-2. |

## Tech stack

- **n8n**, self-hosted on a VPS (Docker, Traefik, HTTPS)
- **OpenAI API** for message understanding (gpt-4o-mini in my setup), with structured JSON output
- **Meta WhatsApp Cloud API** for customer replies and technician alerts
- **Google Sheets, Google Calendar and Gmail** for records, scheduling and notifications
- **JavaScript** in n8n Code nodes for validation and decision logic

## Google Sheet layout

Create one spreadsheet with two tabs.

**Sheet1 (bookings):**
`booking_id, service, issue, urgency, customer_name, phone, location, technicians, tehcnician_phone, job_status, status, calendar_event_id, created_at`

**Sheet2 (active sessions):**
`phone, booking_id, service, issue, urgency, customer_name, location, status, last_message, updated_at`

The workflows leave `booking_id`, `technicians` and `tehcnician_phone` empty. In my sheet these three columns are filled by the sheet itself, so you need to provide your own logic for them (formulas or a script). The column name `tehcnician_phone` is spelled that way in my sheet. Keep the same spelling or update the mapping in the CRM workflow.

## Setup

1. Import the six workflow files into n8n.
2. Create credentials for OpenAI, Google Sheets, Google Calendar and Gmail.
3. Create a **Header Auth** credential named `Meta WhatsApp token` with the name `Authorization` and the value `Bearer <your token>`. Attach it to the two WhatsApp HTTP Request nodes (in WF-1 and WF-3).
4. Replace the placeholders in the files:
   - `YOUR_SHEET_ID`, the ID of your Google Sheet
   - `YOUR_EMAIL`, the admin email address
   - `YOUR_PHONE_NUMBER`, the number that receives technician alerts
   - `YOUR_PHONE_NUMBER_ID`, your WhatsApp phone number ID
   - `YOUR-N8N-DOMAIN`, your n8n address
   - `PLUMBER_NAME`, `ELECTRICIAN_NAME`, `AC_TECHNICIAN_NAME`, the technician names shown in the alert
5. Re-select the sub-workflow in each Execute Workflow node, because workflow IDs change between n8n instances.
6. Publish the workflows and test with a sample request before using real data.

## What I tested

- A complete request creates exactly one booking, one email, one calendar event and one technician alert.
- A message with missing details gets one reply and creates no booking.
- A second "yes" after a booking does not create another booking.
- "No, do not confirm the booking" does not create a booking.
- A plumbing request that mentions "back wall" is still routed to the plumber.
- Phone numbers typed with spaces or dashes are cleaned to one format.

## What went wrong and how I fixed it

- **Duplicate replies.** One message produced two or three replies because two send nodes were active at the same time. I removed one send path and found a second path that ran the reply logic twice.
- **Booking before confirmation.** A booking was created as soon as the details were complete. I moved the booking step after a confirmation check.
- **Repeat bookings.** The finished conversation stayed "complete", so another "yes" booked again. The session is now cleared after a booking.
- **Wrong technician.** A keyword guess matched the letters "ac" inside "back". The chosen service is now trusted, and the guess runs only as a fallback with whole-word matching.
- **A refusal counted as a confirmation.** "No, do not confirm" contained the word "confirm". Refusals are now detected first.

## Known limitations

- Real customer WhatsApp messages reach the workflow only after the Meta app is published and the business is verified. I do not have a registered business yet, so I tested the chat path with simulated requests and Meta's test events. The web form works without this.
- On Meta's test number, WhatsApp messages reach only approved recipients, and free-text messages need the customer to have messaged first within 24 hours. A real client would use their own WhatsApp Business number and message templates.
- The technician alert currently goes to one configured number. Sending it to each technician's own number is a next step.
- The chat webhook has no authentication yet, and the web form has no spam protection. Do not share the form link publicly.
- Calendar events start at the time of booking. They are not scheduled visit slots.
- The technician alert can break if a form field contains a quotation mark.
- The form accepts any text as a phone number. Length validation is planned.

## Roadmap

- Secret-header check on the webhook and spam protection on the form
- A permanent WhatsApp access token
- A preferred-time field and real appointment slots
- Follow-up and review requests after a job (planned workflow)
- Phone number validation
- Technician-specific alerts

## Author

Built by Khuram Fayyaz as a portfolio project while learning AI automation.
