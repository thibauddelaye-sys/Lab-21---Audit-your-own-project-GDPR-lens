# GDPR Self-Audit Pack — Lab 21

**Author:** Thibaud Delaye
**Project audited:** Hyrox Coach Agent ([github.com/thibauddelaye-sys/hyrox-coach-agent](https://github.com/thibauddelaye-sys/hyrox-coach-agent))
**Module:** AI Bootcamp · Module 3 · GDPR Lessons
**Date:** May 27, 2026

---

## 📋 Repository contents

| File | Description |
|---|---|
| `GDPR-Self-Audit-Pack-Hyrox-Coach-Agent.md` | The main deliverable: scoping note, data processing brief, six-phase audit, recommendation memo, reinforce + stretch. |
| `README.md` | This file. |

---

## 🔗 Audit scope

This audit covers the **Hyrox Coach Agent** Module 3 project — an AI-powered Hyrox training and nutrition coaching system built with n8n + Airtable + OpenAI + Pinecone + Cohere + Telegram + Streamlit.

The single-user MVP would fall under the GDPR household exemption (Recital 18). To produce a pedagogically useful audit, I scope the analysis to the **Phase 5 commercialisation scenario** of my roadmap — a POC with 5–10 amateur Hyrox coaches and their ~50 client athletes. The justification for this scoping is set out at the top of the audit document.

---

## 🎯 Audit conclusion (one-liner)

**Proceed with conditions.** The system is GDPR-compatible in principle but cannot be commercialised without: (i) fixing a Google Calendar exfiltration leak affecting third-party data; (ii) signing five missing DPAs and a joint controller arrangement; (iii) building a consent UI and data subject rights workflow. A DPIA is required (four EDPB criteria met).

---

## 📝 What this submission is NOT

A first-pass risk assessment prepared for an AI Bootcamp lab. Not a legal opinion, not a DPIA, not a regulatory submission.
