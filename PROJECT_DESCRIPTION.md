# Project Description — SaaS Intelligence Bot

---

## Project Name
**SaaS Intelligence Bot** — Automated SaaS Analytics & AI Reporting via Telegram

---

## What It Does
A fully automated Telegram bot that transforms raw SaaS subscription CSV data into a
professional AI-powered PDF intelligence report. The user simply sends a ZIP file to
the bot on Telegram and receives a complete business analysis report within 90 seconds
— no manual work, no dashboards, no technical knowledge required.

---

## Problem It Solves
SaaS founders and operators collect subscription data every month but spend hours
manually calculating churn, MRR, and growth metrics — then more time writing analysis.
This bot eliminates that entirely: upload your data, get your report.

---

## Technologies Used
- **n8n** — automation workflow platform (32 nodes, 7 pipeline stages)
- **Telegram Bot API** — user interface for file upload and report delivery
- **Groq AI** (`llama-3.1-8b-instant`) — strategic business analysis and health score narrative
- **Python + Matplotlib** — automated chart generation (3 charts per report)
- **Python + wkhtmltopdf** — HTML-to-PDF report generation
- **JavaScript** — KPI engine, data cleaning, health score formula

---

## Automation Flow (7 Stages)
1. **Input Validation** — detects ZIP files, rejects invalid uploads
2. **Data Cleaning** — normalises dates, MRR formats, status synonyms, deduplicates
3. **KPI Engine** — calculates MRR, churn rate, ARPU, growth rate per month
4. **Dataset Intelligence** — computes metadata + programmatic health score (1–100)
5. **Chart Generation** — creates 3 matplotlib charts saved as PNG
6. **AI Analysis** — 2 Groq API calls: health narrative + full strategic analysis
7. **PDF Delivery** — generates styled 4-page PDF, sends to user, cleans up temp files

---

## Key Features
- **Data cleaning** — handles 4 date formats, 3 MRR formats, status/plan synonyms, duplicates
- **Health Score** — programmatic 1–100 score with 4 KPI components (not just AI guessing)
- **Dual AI calls** — separated concerns: one call for health narrative, one for full analysis
- **Multi-user** — all files isolated by chat_id, supports concurrent users
- **Professional PDF** — 7 sections including charts, KPI cards, and actionable recommendations
- **Error handling** — 4 graceful error paths with descriptive Telegram messages

---

## Live Access
- **Telegram Bot:** `@SaaSIntelbot` hosted locally
- **GitHub:** `https://github.com/o-danalyst/Saas-Analytics-bot `

---

## Sample Output
See `saas_report_sample.pdf` in the repository for a real output generated from the
included sample dataset.

The project was hosted locally due to the high cost of hosting n8n on the cloud