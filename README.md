# Fraud Sentinel & Ring Investigator

An automated **AI Fraud Detection & Step-Up OTP Verification** workflow built with **n8n**, **Supabase**, **SHA-256 hashing**, and **Gmail alerts**. It intercepts high-risk transactions, detects potential fraud rings, flags suspicious activity in real time, and enforces deterministic 60-second one-time passcode (OTP) security with automatic expiration and replay protection.

---

## Architecture Overview

![n8n Workflow Architecture](Workflow.png)

The system runs as two coordinated webhook flows inside n8n:
1. **Transaction Risk & Alert Pipeline** — Receives incoming transactions, parses context via NLP, runs fraud and ring-cluster scoring, logs risk decisions to **Supabase**, responds with the recommended action (`HOLD_AND_ALERT`), and dispatches a time-limited 60-second OTP via Gmail.
2. **OTP Verification & Burn Pipeline** — Validates submitted codes against the stored SHA-256 hash and UTC expiration window, rejects expired or reused codes, and immediately burns valid OTPs in **Supabase** to prevent replay attacks.

---

## Live Execution Walkthrough

### 1. High-Risk Transaction Trigger (`TX-9016`)
Submitting a high-risk transfer (`15,000` to `Unknown Crypto Exchange` from a new device) triggers an immediate `HIGH` risk flag, detects a ring cluster (`CLUSTER-DEV-DEV-NEW-99`), and enforces `HOLD_AND_ALERT` with `otp_required: true`.

![PowerShell High-Risk Trigger](Trigger.png)

### 2. Real-Time 60-Second OTP Alert
The workflow immediately emails the account holder a 6-digit step-up OTP (`233395`) with an explicit UTC expiration timestamp (60 seconds from issuance).

![Gmail Fraud Alert OTP](Otp-email.png)

### 3. Expiration & Replay Protection
Submitting the OTP after its 60-second window expires returns `verified: False` with `reason: OTP_EXPIRED`, blocking the transaction automatically while logging the full trace in n8n Executions.

![OTP Expiration Check and n8n Execution Trace](verify-expired.png)

---

## Tech Stack
* **Orchestration:** n8n (self-hosted)
* **Database:** Supabase (PostgreSQL)
* **Security:** SHA-256 OTP hashing, 60-second TTL, single-use OTP burn
* **Notifications:** Gmail API / OAuth
* **Testing:** PowerShell (`Invoke-RestMethod`)

---

## Repository Contents
* `Workflow.png`, `Trigger.png`, `Otp-email.png`, `verify-expired.png` — Workflow architecture and execution screenshots
* `workflow.json` — Exported n8n workflow (ready to import)
* `schema.sql` — Supabase table definitions for transactions, risk logs, and OTP tracking

---

## Quick Start
1. Import `workflow.json` into your **n8n** instance.
2. Run `schema.sql` in your **Supabase** SQL Editor to create the required tables.
3. Configure your **Supabase** and **Gmail** credentials inside the n8n nodes.
4. Activate the workflow and send a test `POST` request to the intake webhook to trigger risk scoring and step-up OTP verification.
