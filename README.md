# VoxClinic AI — AI Voice Agent for Dental Clinic Customer Support & WhatsApp Escalation

**Submitted by:** Kundan Sinha  
**Program:** IIT Patna — AI & ML Capstone Project (Project 3: AI Voice Agent for Customer Support)  
**Contact:** kundansinhasmic@gmail.com | +91 7481975110  
**Repository:** https://github.com/kundansinhasmi-droid/VoxClinic-AI-Voice-Agent

## Project Overview
**VoxClinic AI** is a 24/7 conversational AI voice receptionist and automated clinical escalation pipeline built for dental clinics. It answers inbound patient calls, resolves FAQs from a grounded clinic knowledge base, logs structured booking requests into Google Sheets, and automatically alerts the assigned doctor via the **Meta WhatsApp Business Cloud API** when a previously diagnosed patient calls with urgent symptoms.

## End-to-End Architecture
`Inbound Phone Call (Vapi)` ➔ `End-of-Call Webhook (Make.com)` ➔ `Google Sheets CRM (Live Leads + Patient Registry Lookup)` ➔ `Conditional Filter (Previously Diagnosed Only)` ➔ `Meta WhatsApp Business Cloud API (Instant Doctor Alert)`

## Key Features
* **24/7 Inbound Phone Reception (Vapi + GPT-4.1 + Soniox v6):** Bilingual Hindi/English conversational support with strict brevity and medical safety guardrails[cite: 50].
* **Automated Lead Capture:** Logs caller name, mobile number, requested service, preferred appointment slot, and AI call summary into `VoxClinic_AI_Live_Leads`[cite: 52].
* **Smart Patient Triage & Escalation:** Cross-references incoming caller numbers against `Patient_Registry` and triggers an instant formatted WhatsApp alert to the assigned doctor (`+91 7481975110`) for returning diagnosed patients[cite: 53, 54].

## Repository Contents
* `README.md` — Project architecture, features, and submission details
* `VoxClinic_AI_Lead_Capture.blueprint.json` — Exported Make.com automation workflow blueprint[cite: 48, 56]
* `VoxClinic_AI_Live_Leads - Leads.csv` — Captured inbound call logs and booking requests[cite: 52, 56]
* `VoxClinic_AI_Live_Leads - Patient_Registry.csv` — Prior-diagnosis patient lookup database[cite: 53, 56]
* `WhatsApp Image *.jpeg` — End-to-end execution proof (Vapi assistant configuration, Make.com run logs, Google Sheets tabs, and live WhatsApp doctor escalation delivery)[cite: 50, 51, 52, 53, 54, 56]
