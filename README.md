# AI Job Application Assistant — Resume Review, Cover Letter & PDF by Email

> A webhook-driven n8n service. A job seeker submits a resume (pasted or as a PDF link) and a job post; seconds later a branded PDF lands in their inbox with a **tailored resume summary**, a **cover letter** and a **resume review**. Built with n8n and Google Gemini.

![n8n](https://img.shields.io/badge/built%20with-n8n-ea4b71) ![LLM](https://img.shields.io/badge/LLM-Google%20Gemini-4285f4) ![Delivery](https://img.shields.io/badge/delivery-PDF%20%2B%20Gmail-d44638) ![API](https://img.shields.io/badge/interface-REST%20webhook-0f3460)

---

## 1. TL;DR

| | |
|---|---|
| **Problem** | Tailoring a resume summary and cover letter for every job is slow, and most job seekers don't know how their resume reads to a recruiter or an ATS. |
| **Solution** | A REST endpoint any web form can call. It validates the request, reads the resume (text or PDF), extracts the role and company, runs three AI writers in parallel, renders a branded PDF and emails it. |
| **Who it's for** | Career coaches, bootcamps and university career centres, job-board and recruiting startups, and job seekers via a simple front-end form. |
| **Business value** | Turns ~45 minutes of manual tailoring into one form submission, and gives coaches a consistent, branded deliverable at scale. |
| **Stack** | n8n · Google Gemini · HTML-to-PDF community node · Gmail · Google Sheets · any front-end (static form, Webflow, Lovable, etc.) |

**Design principles:** *validate early* (before spending tokens), *never invent* (the writers may only use facts from the resume), and *fail cleanly* (every failure returns a clear JSON error instead of a hung request).

---

## 2. Architecture & Data Flow

```mermaid
flowchart TD
    W[POST /webhook/job-application] --> V[Validate Request<br/>code, never throws]
    V --> OK{Valid?}
    OK -- no --> E400[400 validation_failed]
    OK -- yes --> T{Pasted text?}
    T -- yes --> N1[Normalize: pasted text]
    T -- no --> D[Download resume<br/>https only, no redirects]
    D --> X[Extract PDF text]
    D -. error .-> E422
    X -. error .-> E422
    X --> N2[Normalize: PDF text]
    N1 --> C{Enough text?}
    N2 --> C
    C -- no --> E422[422 resume_unreadable]
    C -- yes --> J[Extract Job Details<br/>Gemini, JSON, temp 0]
    J --> P[Parse Job Details<br/>safe fallbacks]
    P --> L[Cover letter]
    P --> S[Resume summary]
    P --> R[Resume review]
    L --> M1[Join]
    S --> M1
    M1 --> M2[Join]
    R --> M2
    M2 --> B[Build Documents<br/>escape + render HTML]
    B -. error .-> E500[500 processing_failed]
    B --> PDF[HTML to PDF]
    PDF -. error .-> E500
    PDF --> G[Send email with PDF<br/>Gmail]
    G -. error .-> E500
    G --> LOG[Log to Google Sheets<br/>metadata only]
    LOG --> OK200[200 success JSON]
```

### Step-by-step

1. **Request in.** A web form POSTs JSON: `name`, `email`, `job_post`, and either `resume_text` or `resume_url`.
2. **Validate first.** A Code node checks required fields, email shape, length limits and the resume URL (https only; no IP addresses, `localhost` or internal host names). Bad input gets a `400` before any AI call is made.
3. **Resume text.** Pasted text is used as-is. A PDF link is downloaded (no redirects, 20 s timeout) and its text extracted. If too little text comes out (for example a scanned image), the user gets a `422` explaining what to do.
4. **Job details.** A tiny Gemini call (temperature 0) returns `{jobTitle, companyName}` as JSON. A parser applies safe defaults. This replaced fragile regex extraction.
5. **Three writers in parallel.** Cover letter, resume summary and resume review each get the *same* grounded context: resume + job post + role + company.
6. **Join and build.** Two Merge nodes wait for all three. A Code node escapes every value, converts the Markdown output to safe HTML, and renders the PDF and email templates. If any section is empty it **throws**, so no placeholder text is ever emailed as a success.
7. **Deliver.** HTML → PDF, then Gmail sends the email with the attachment.
8. **Log and respond.** Metadata only (name, email, role at company, source, timestamp) is appended to Google Sheets, then exactly **one** JSON response is returned.

---

## 3. API Contract

**`POST https://<your-n8n>/webhook/job-application`** · `Content-Type: application/json`

```json
{
  "name": "Jordan Rivera",
  "email": "jordan@example.com",
  "job_post": "Full job description text (50 – 8,000 chars)...",
  "resume_text": "Pasted resume text (100 – 15,000 chars)...",
  "resume_url": "https://example.com/my-resume.pdf"
}
```

Send **either** `resume_text` **or** `resume_url` (if both are present, the text is used and the URL is never fetched).

| Status | Body | When |
|---|---|---|
| `200` | `{ "success": true, "message": "...", "data": { applicant, email, jobTitle, company, fileName, generatedAt, status } }` | PDF generated and emailed |
| `400` | `{ "success": false, "error": "validation_failed", "errors": ["Email format is invalid.", ...] }` | Bad or missing fields |
| `422` | `{ "success": false, "error": "resume_unreadable", "message": "..." }` | PDF could not be downloaded or contains no readable text |
| `500` | `{ "success": false, "error": "processing_failed", "message": "..." }` | AI, PDF or email step failed |

```js
// Front-end example
const res = await fetch(WEBHOOK_URL, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ name, email, job_post, resume_text })
});
const out = await res.json();
if (!out.success) showErrors(out.errors || [out.message]);
```

> Expect the call to take a while (3 LLM calls, PDF rendering and email). Show a progress state and set your front-end timeout generously.

---

## 4. Node-by-Node Breakdown

### Intake & validation

| Node | Type | Purpose & key details |
|---|---|---|
| **Receive Application** | Webhook | `POST /job-application`, `responseMode: responseNode`, CORS via `allowedOrigins`. |
| **Validate Request** | Code | Trims input, enforces limits, validates email and `resume_url`, returns `{valid, errors, clean}`. **Never throws.** |
| **Request Valid?** | IF | `valid == true`, otherwise → **Respond: Validation Error (400)**. |
| **Has Pasted Text?** | IF | Chooses between the pasted-text path and the PDF path. |
| **Normalize: Pasted Text / PDF Text** | Set | Both paths produce one field: `resumeText` (PDF text capped at 15,000 chars). |
| **Download Resume** | HTTP Request | GET, response as file, 20 s timeout, **redirects off**, 2 retries, error output. |
| **Extract PDF Text** | Extract from File | `operation: pdf`; error output for non-PDF files. |
| **Has Resume Content?** | IF | `resumeText.length >= 100`, otherwise → **Respond: Resume Error (422)**. |

### AI generation

| Node | Type | Purpose & key details |
|---|---|---|
| **Extract Job Details** | AI Agent (Gemini, temp 0) | Returns only `{"jobTitle","companyName"}` JSON. |
| **Parse Job Details** | Code | Parses JSON (tolerates code fences), strips line breaks, trims to 80 chars, falls back to *"the advertised position / the company"*. |
| **Generate Cover Letter (Gemini)** | AI Agent | 3-4 paragraphs, grounded in the resume, honest about gaps, plain text. |
| **Generate Resume Summary (Gemini)** | AI Agent | Exactly 3-5 third-person sentences, no invented facts. |
| **Review Resume (Gemini)** | AI Agent | Structured Markdown review: profile, education, experience, skills, **fit for the target role**, scores out of 10, strengths, weaknesses, recommendations. |
| **Gemini (Writer) / Gemini (Extraction)** | Chat models | One default-temperature model for writing, one at temperature 0 for extraction. |
| **Join: Letter + Summary / Join: + Review** | Merge (append) | Explicit wait-for-all before building documents. |

All agents run with 2 retries and pass errors through, so one failed section is detected by the builder rather than lost.

### Delivery

| Node | Type | Purpose & key details |
|---|---|---|
| **Build Documents** | Code | Escapes all values, Markdown → safe HTML, builds `pdfHtml`, `emailHtml`, `emailSubject`, `fileName`. Throws if any AI section is empty. |
| **Convert HTML to PDF** | Community node | `n8n-nodes-htmlcsstopdf`, output as file, 2 retries. |
| **Send Email with PDF (Gmail)** | Gmail | HTML body + attachment (`property: data`). **No retry**, since sending twice is worse than failing. |
| **Log to Google Sheets** | Google Sheets (append) | Columns `Name `, `Email`, `Job-Post`, `resume`, `Time`. Metadata only. A logging failure does not fail the request. |
| **Respond: Success / Validation / Resume / Processing** | Respond to Webhook | Four responders with explicit status codes; bodies built with `JSON.stringify`. |

---

## 5. Setup & Configuration Guide

### 5.1 Prerequisites

- n8n 1.x or later with AI Agent nodes.
- The community node **`n8n-nodes-htmlcsstopdf`** (Settings → Community Nodes). Community nodes generally require self-hosting or a plan that allows them, so check yours. See *Limitations* for an alternative.
- Google Gemini API key · Gmail account (OAuth) · Google account for Sheets · an HTML-to-PDF service account for the community node.

### 5.2 Google Sheet

One tab with these headers in row 1 (the trailing space after `Name` is intentional and matches the original sheet):

| `Name ` | `Email` | `Job-Post` | `resume` | `Time` |
|---|---|---|---|---|

What is stored: applicant name, email, `"<role> at <company>"`, resume *source* (`pasted text (N chars)` or `PDF link (host)`), and an ISO timestamp. The resume and job post themselves are **not** stored.

### 5.3 Credentials

| Credential | Used by |
|---|---|
| Google Gemini (PaLM) API | Both chat-model nodes |
| Gmail OAuth2 | Send Email with PDF (Gmail) |
| Google Sheets OAuth2 | Log to Google Sheets |
| HTML to PDF API | Convert HTML to PDF |

### 5.4 Endpoints and CORS

- While testing, use the **Test URL** (`/webhook-test/job-application`) and click *Execute workflow*. After activating, use the **Production URL** (`/webhook/job-application`).
- `allowedOrigins` and the `Access-Control-Allow-Origin` header in the four Respond nodes are `*` so any front-end works. **Before going public, replace `*` with your front-end's exact origin** (see 5.6).

### 5.5 Execution data and privacy

The workflow ships with *Save successful executions = none* so resumes and cover letters are not kept in n8n's execution history. Failed executions are saved (useful for debugging, but they may contain the payload, so prune regularly). For development, switch it on under Workflow Settings.

### 5.6 Before you expose it publicly (important)

A public endpoint that calls an LLM and sends email from your Gmail can be abused. The workflow validates input, but you should add at least:

1. **Bot protection**, such as Cloudflare Turnstile or reCAPTCHA token verification as the first step.
2. **Rate limiting** in front of n8n (reverse proxy / Cloudflare), per IP and per email.
3. **Restrict the origin** to your front-end domain.
4. Optionally **email verification** (a confirmation link) so the tool can't be used to send mail to other people.

### 5.7 Testing checklist

- [ ] Pasted resume + job post → `200`, PDF arrives with three sections.
- [ ] PDF link (public `https://…/resume.pdf`) → `200`.
- [ ] Missing `email` → `400` listing the error, **no AI call made** (check the execution log).
- [ ] `resume_url: "http://…"`, `"https://localhost/…"`, `"https://127.0.0.1/…"` → `400`.
- [ ] Image-only / scanned PDF → `422`.
- [ ] A name containing `<b>test</b>` → the PDF shows the literal text, not bold.
- [ ] Break the PDF credential → `500` JSON, no email sent.
- [ ] Weak-fit test: a resume with *no* relevant experience → the letter stays honest and the review says "Weak fit".
- [ ] Sheet row contains metadata only.
- [ ] Exactly **one** response is returned per request.

---

## 6. Limitations & Future Enhancements

### Known limitations

| Limitation | Why it matters | Mitigation today |
|---|---|---|
| **Synchronous response** | The caller waits for 3 LLM calls, PDF and email. Proxies or browsers may time out. | Set generous timeouts; roadmap #1 makes it async. |
| **Community PDF node** | May not be available on every n8n host; depends on a third-party service. | Swap for a self-hosted renderer (e.g. Gotenberg) via HTTP Request. |
| **PDF resumes only** | `.docx` links are rejected with a 422. | Paste text instead; roadmap #3. |
| **Redirects are blocked** | Share links (e.g. Drive) that redirect won't download. | Use a direct file URL. |
| **SSRF guard is host-name based** | It does not resolve DNS, so DNS-rebinding style tricks are not covered. | Run n8n with egress controls; roadmap #2. |
| **AI can still be wrong** | Writers are told never to invent facts, but a model can slip. | The email and PDF both tell the user to review; roadmap #5 adds a verification pass. |
| **No auth / rate limiting in the workflow itself** | See 5.6. | Add at the edge before production. |
| **Gmail limits** | Consumer Gmail has daily send limits and is not a transactional mailer. | Move to a transactional provider for volume. |
| **Personal data** | Resumes contain PII and go to Google's Gemini API. | Add consent text on the form; no resume text is stored by the workflow. |

### Roadmap

1. **Async mode** — respond `202` immediately and email when ready (or provide a status endpoint).
2. **Egress allow-list / DNS validation** for resume downloads, plus a max file size check.
3. **DOCX and Google Doc import.**
4. **Download link instead of attachment** (signed, expiring URL).
5. **Fact-check pass** — a second model compares the letter against the resume and flags unsupported claims.
6. **Tone and length options** (formal / friendly, 1-page letter) via extra request fields.
7. **Multi-language output.**
8. **Template themes** per customer (white-label PDFs for coaches).
9. **Queue and idempotency** (dedupe double submits).
10. **Analytics dashboard** from the log sheet (submissions per day, top roles, error rate).

---

## 7. Repository Layout

```
/
├── job-application-assistant.sanitized.json   # safe-to-share template
├── README.md
├── CHANGES.md                                 # fixes vs. the original and why
└── screenshots/                               # form, canvas, email, PDF (synthetic data only)
```

*Keep your working export (real credential IDs, sheet ID) out of the public repo.*
