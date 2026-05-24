# Cosmas — Marketing Site

**Live site:** https://cosmas-website.vercel.app
**Application:** https://cosmas-damian.duckdns.org
**Main repo:** https://github.com/vincentdr-code/cosmas-surgical-qc

Built for the CUA AI Vibe Coding Competition 2026.

---

## On the Names

**Cosmas and Damian** were twin brothers, physicians, and early Christian martyrs executed during the Diocletianic Persecution around 287 AD. They practiced medicine without charge — earning the Greek title *Anargyroi*, meaning "the unmercenaries." They are the patron saints of physicians, surgeons, and pharmacists in both the Catholic and Eastern Orthodox traditions, depicted in Byzantine iconography holding medical instruments. Their feast day is September 26 in the Roman Rite.

The naming is intentional. This project is built at the Catholic University of America and addresses a quality problem in surgical instrument manufacturing. The company is **Cosmas**. The application is **DAMIAN**.

There is a second reason: the name grounds the project in something real. Cosmas and Damian treated patients who had no other recourse, without payment, without recognition. A defective surgical instrument reaching an operating room is a failure of the system that was supposed to protect the patient. This project exists to make that failure less likely.

---

## What DAMIAN Does

A QC inspector uploads a photo of a surgical instrument. DAMIAN runs it through a five-step autonomous AI agent pipeline — two-stage YOLOv8 computer vision followed by a Claude tool-use reasoning loop — and returns:

- PASS / FAIL / FLAGGED verdict with confidence score
- Composite Risk Score (FMEA-based, grounded in FDA MAUDE recall data)
- Regulatory citation (FDA 21 CFR Part 820, ISO 14971, ASTM F899)
- Cost-based decision recommendation
- Immutable audit log entry (Device History Record per 21 CFR 820.184)

All in under 60 seconds. Deployed live on AWS EC2 (Free Tier).

---

## Site Structure

Single-file HTML site (`index.html`). Deployed via Vercel on push to `main`.

Sections:
- **Hero** — chrome scan animation, headline, CTA
- **What It Does** — three-column feature cards
- **The Problem** — market size, manual inspection cost, FDA failure risk
- **See It Work** — embedded demo video (live inspection, FAIL verdict)
- **How It Works** — five-step pipeline explainer
- **The Numbers** — ROI: $0.14/unit savings, $16,800/yr at 10k inspections/month
- **Competitors** — Landing AI Vision, Instrumental AI, Cognex, MTI — positioning
- **Tech Stack** — architecture overview
- **Contact** — Formspree form routed to vincentdr@cua.edu

---

## Design System

Custom CSS, no framework. Design language: discomorphism — chrome palette, mirror-tile facet textures, metallic gradients. Chosen to match the precision manufacturing context (surgical-grade stainless steel is chrome).

- **Palette:** `#080808` base, chrome gradient text, gold `#C9963E` accent
- **Texture:** repeating-linear-gradient facet overlay simulating mirror tiles
- **Animation:** canvas hero scan surface, custom cursor, scroll-triggered fade-ins
- **Font:** Jost (Google Fonts)
- **Status colors:** PASS `#4CAF82`, FAIL `#E05555`

---

## Deployment

Vercel auto-deploys on every push to `main`. To deploy from the Cosmas workspace:

```powershell
cd "C:\Users\danie\OneDrive\Documents\Claude\Projects\Cosmas"
.\deploy_website.ps1
```

The script copies `index.html` from the Cosmas workspace into the local `cosmas-website` git repo, commits, and pushes. Vercel deploys within 30-60 seconds.

---

## Competition Context

**Competition:** CUA AI Vibe Coding Competition
**Student:** Daniel Vincent, vincentdr@cua.edu
**Deadline:** June 13, 2026
**Main repo:** [cosmas-surgical-qc](https://github.com/vincentdr-code/cosmas-surgical-qc) (75+ commits)

The question this project answers: **How can AI-powered defect detection in surgical instrument manufacturing reduce quality-control costs while improving patient safety and maintaining FDA compliance?**

---

## Demo Access

Live at https://cosmas-damian.duckdns.org

Demo credentials available on request. The account has 75+ real inspection records. Upload any surgical instrument image or use the one-click sample presets (Clean Surface, Crack, Corrosion, Scratch, Porosity).
