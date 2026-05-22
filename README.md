# COSMAS — AI Defect Detection for Surgical Instruments

**Marketing site:** https://cosmas-website.vercel.app  
**Live application:** https://cosmas-sentry.duckdns.org  
**Main repo:** https://github.com/vincentdr-code/cosmas-surgical-qc

---

## What This Is

This is the marketing and landing site for **COSMAS SENTRY**, an AI-powered quality-control system for surgical instrument manufacturing (SIC 3841). The site explains the product, the business case, and links directly to the live inspection demo.

Built for the **CUA AI Vibe Coding Competition** (deadline: June 13, 2026).

---

## What COSMAS SENTRY Does

A QC inspector uploads a photo of a surgical instrument. The system runs it through a five-step autonomous AI agent pipeline — YOLOv8 computer vision + Claude tool-use reasoning — and returns:

- PASS / FAIL / FLAGGED verdict with confidence score
- Composite Risk Score (FMEA-based, grounded in FDA MAUDE recall data)
- Regulatory citation (FDA 21 CFR Part 820, ISO 7153-1, ASTM F899)
- Cost-based decision recommendation
- Immutable audit log entry (Device History Record)

All in under 60 seconds. All deployed live on AWS EC2.

---

## Site Structure

Single-file HTML site (`index.html`, ~1,500 lines). Deployed via Vercel on push to `main`.

Sections:
- **Hero** — chrome scan animation, headline, "Launch Demo" CTA
- **What It Does** — three-column feature cards
- **The Problem** — market size, manual inspection cost, FDA failure risk
- **See It Work** — embedded demo video (inspection #60, FAIL verdict, CRS 192.5)
- **How It Works** — five-step pipeline explainer
- **The Numbers** — ROI: $0.14/unit savings, $16,800/yr at 10k inspections/month
- **Competitors** — Landing AI Vision, Instrumental AI, Cognex, MTI — positioning
- **Tech Stack** — architecture overview
- **Contact** — Formspree form → vincentdr@cua.edu

---

## Design System — Discomorphism

Custom CSS design system (no framework):
- **Palette:** `#080808` base · chrome text gradients · gold `#C9963E` accent
- **Texture:** Facet grid overlay (`repeating-linear-gradient`) — disco ball chrome surface
- **Animation:** Canvas hero scan, custom cursor (dot + ring), scroll-triggered fade-ins
- **Font:** Jost (Google Fonts), fallback system-sans
- **Status:** PASS `#4CAF82` · FAIL `#E05555`

---

## Deployment

The site deploys automatically when `main` is updated on GitHub (Vercel CI).

To deploy manually from the Cosmas workspace:

```powershell
# From PowerShell — updates cosmas-website repo and triggers Vercel deploy
.\deploy_website.ps1
```

The script copies `index.html` from the Cosmas workspace into the local `cosmas-website` git repo, commits with an appropriate message, and pushes. Vercel detects the push and deploys within ~30 seconds.

---

## Competition Context

**Competition:** CUA AI Vibe Coding Competition  
**Student:** Daniel Vincent · vincentdr@cua.edu  
**Deadline:** June 13, 2026  
**Main application repo:** [cosmas-surgical-qc](https://github.com/vincentdr-code/cosmas-surgical-qc) (65+ commits)

The question this project answers: **How can AI-powered defect detection in surgical instrument manufacturing reduce quality-control costs while improving patient safety and maintaining FDA compliance?**

---

## Demo Credentials

| URL | Username | Password |
|-----|----------|----------|
| https://cosmas-sentry.duckdns.org | admin@cosmas-sentry.com | Z7%Gui56 |

The demo account has 60+ real inspection records. Upload any surgical instrument image or use the built-in one-click sample presets (Clean Surface, Crack, Corrosion, Scratch, Porosity).
