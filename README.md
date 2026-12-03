# CliffGuard UK — Real Take-Home, Benefit Cliff & Student Visa Shift Copilot

**Live Prototype:** [https://husainicecream.github.io/cliffguard-uk/](https://husainicecream.github.io/cliffguard-uk/)  
**Built for:** East London AI Summit 2026 — AI Challenge (Community Impact)  
**Author:** Husain Icecreamwala (MSc Business Analytics, Kingston University London)

---

## The Community Problem
Every week across East London boroughs such as **Barking & Dagenham, Newham, and Tower Hamlets**, part-time retail, care, and hospitality workers are offered extra overtime shifts at £12.71–£14.20/hr—only to lose up to 70% of that extra pay when Universal Credit tapers, Council Tax Reduction step-downs, school grant cliffs, and extra TfL bus fares collide. At the same time, international students working part-time face a strict **20-hour Monday–Sunday UKVI Student visa cap** where weekly rota averaging can trigger accidental visa breaches.

## What CliffGuard UK Does
CliffGuard UK is a free, zero-login decision-support web app that answers one question in 15 seconds: **"If I accept these extra hours, how much money will I actually keep—and is it safe?"**

### Key Features
* **Multimodal Gemini Vision Payslip & Rota Scanner:** Upload a photo or screenshot of a payslip/rota—or click **"Try Sample Barking Payslip"**—to extract hourly rates, contracted base hours, offered overtime, rent, and travel costs via **Google Gemini 2.5 Flash**.
* **Deterministic 2026/27 HMRC, DWP & London Borough Engine:** Models 20% Income Tax, 8% Employee NI, £427/£710 Universal Credit Work Allowances, the 55% UC taper, £7,400/yr school uniform/holiday grant cutoffs, local LHA caps, Council Tax Reduction steps, and TfL travel costs without AI math hallucination.
* **Interactive Cliff Chart & Sweet-Spot Finder:** Plots marginal real hourly pay across shift blocks (Green = high retention, Amber = 55% UC taper, Red = benefit cliff or visa breach) and identifies the optimal weekly shift cap.
* **International Student Visa Guardrail (Term-Time):** Switches to UKVI compliance mode (No Recourse to Public Funds + strict **20h/wk Monday–Sunday limit**) and flags rota overloads immediately.
* **Beat-the-Cliff Fixes & Action Cards:** Simulates **8% Workplace Pension Sacrifice** and **Shift Consolidation** (grouping hours onto existing workdays to save TfL fares), displays Before-vs-After savings, and exports a downloadable **PNG Shift Action Card**.
* **5-Language Accessibility + Voice Readout:** Explains curve diagnoses in **English, हिन्दी (Hindi), বাংলা (Bengali), اردو (Urdu), and Română (Romanian)** with browser speech synthesis while drafting a polite, ready-to-copy UK English shift proposal for line managers.

## Architecture
* **Frontend:** Single-file static web app (`index.html`) built with HTML5, Tailwind CSS, and Chart.js, hosted on **GitHub Pages**.
* **AI Backend Proxy:** Domain-locked **Cloudflare Worker** (`cliffguard-proxy`) routing structured JSON prompts and inline image payloads securely to **Google Gemini 2.5 Flash** (`gemini-2.5-flash`).

## Community Pilot Validation
Tested with London shift and hourly workers (**Azlan Khan, Tanusha Reddy, and Mahek Sultan**), who validated that the tool clarifies hidden overtime deductions and provides formal, ready-to-send manager messages for shift negotiations.

## Disclaimer
Educational decision-support simulator only. Models 2026/27 UK tax, Universal Credit, borough Council Tax Reduction, and UKVI Student visa rules for illustrative purposes; always verify personal claims with Citizens Advice, GOV.UK, or your university international student advisory team.
