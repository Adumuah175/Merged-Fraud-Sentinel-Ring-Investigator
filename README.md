# Hybrid AI Fraud Sentinel

A backend security layer designed to stop unauthorized, high-risk transactions **before** money leaves an account. 

Built as a plug-and-play system for mobile money wallets, banking apps, and fintech checkouts, it separates **probabilistic AI risk scoring** from **deterministic cryptographic security**.

> **Demo Video:** [Watch the 60-Second Demo](YOUR_DEMO_VIDEO_LINK_HERE) *(Coming soon / replace link once uploaded)*

---

## The Problem
Relying purely on AI to make final security decisions is risky, while static rule-based systems miss subtle fraud patterns. Financial platforms need a way to spot suspicious activity fast and lock down high-risk actions with strict, tamper-proof verification.

## How It Works
This system handles fraud detection in two clear stages:

1. **AI Risk Triage (Probabilistic):** Incoming transaction data is analyzed and scored. Low-risk transactions pass through; suspicious ones are flagged as `HIGH` risk.
2. **OTP Generation & Hashing (Deterministic):** When a transaction is flagged `HIGH`:
   * A random 6-digit One-Time Password (OTP) is generated.
   * The OTP is hashed using **SHA-256** (so plaintext codes are never stored in the database).
   * A **60-second expiration timer** is set and logged in **Supabase (PostgreSQL)**.
   * An automated fraud alert email is dispatched to the account holder with the transaction details and verification code.
3. **Verification & Replay Protection:** When the user submits their code:
   * The system hashes the input and verifies it against Supabase.
   * If valid and within 60 seconds, it returns `verified: true` and immediately **burns** the OTP.
   * Reusing an already-verified code returns `OTP_ALREADY_USED`.
   * Submitting a code after 60 seconds returns `OTP_EXPIRED`.

---

## Tech Stack
* **Orchestration:** n8n (self-hosted workflow automation)
* **Database:** Supabase (PostgreSQL)
* **Security:** SHA-256 hashing & time-bound OTP expiration
* **AI Layer:** LLM inference for risk scoring & classification
* **Notifications:** Automated email alerts

---

## What's in This Repo
* `workflow.json` — Sanitized n8n workflow (all API keys and credentials removed)
* `schema.sql` — Supabase PostgreSQL table schema for the OTP & transaction ledger
* `screenshots/` — Visual proof of the n8n canvas, alert email, and terminal verification tests

---

## Quick Setup
1. **Database:** Run `schema.sql` in your Supabase SQL Editor to create the ledger table.
2. **Workflow:** Import `workflow.json` into your n8n instance.
3. **Credentials:** Connect your own Supabase, email (SMTP/Gmail), and AI API credentials to the respective nodes.
4. **Test:** Trigger the webhook with a high-risk transaction payload, grab the OTP from the alert email, and hit the verification endpoint to test:
   * Valid verification (`verified: true`)
   * Replay attack block (`OTP_ALREADY_USED`)
   * Timeout block (`OTP_EXPIRED` after 60 seconds)

---

## Author
**Clifford Adumuah** — AI Automation & AI Agent Engineer  
* [GitHub](https://github.com/Adumuah175)
* [LinkedIn](https://www.linkedin.com/in/adumuah-clifford-ds-ml-ai-automation/)
