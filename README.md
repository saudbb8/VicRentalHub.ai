# 🏠 VicRentalHub.ai

**Victorian Rental Compliance & Optimisation Super Dashboard**

> A production-ready micro-SaaS platform for Victorian landlords, property managers, tenants, and international students — powered by official Victorian government data and AI insights.

---

## 📋 Overview

VicRentalHub.ai is a two-sided compliance and information platform that:

- **Helps landlords** comply with 2025–2030 Victorian rental regulations
- **Empowers tenants** (especially international students and immigrants) with plain-English rights guidance
- **Delivers AI-powered insights** on energy efficiency, compliance scores, rebates, and ROI
- **Promotes sustainability** through energy efficiency guidance aligned to Victorian standards

**⚠️ All data sourced exclusively from official Victorian government sources: consumer.vic.gov.au, energy.vic.gov.au, solar.vic.gov.au, tenantsvic.org.au**

---

## 🚀 Quick Start

### 1. Clone & Install

```bash
git clone https://github.com/yourusername/VicRentalHub.git
cd VicRentalHub
pip install -r requirements.txt
```

### 2. Configure Secrets

Copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and fill in your keys:

```toml
OPENAI_API_KEY = "sk-your-key-here"
ANTHROPIC_API_KEY = "sk-ant-your-key-here"
STRIPE_SECRET_KEY = "sk_test_..."
MOCK_MODE = "true"  # Set to "false" when API keys are configured
```

### 3. Run

```bash
streamlit run app.py
```

### 4. Test with Sample Data

Click **"Load Test Property (Sunshine VIC)"** in the sidebar to load the reference test case:
- Address: 123 Example St, Sunshine VIC
- Year Built: 1975 | Bedrooms: 3
- Heating: Gas | Hot Water: Gas | Insulation: None
- Issues: Mould + Draughts

---

## 📁 Project Structure

```
VicRentalHub/
├── app.py                    # Main Streamlit application
├── modules.py                # All 13 module logic (8 landlord + 5 tenant)
├── advanced_features.py      # Premium features (Score™, Portfolio, ESG™, etc.)
├── rules.py                  # Hardcoded Victorian regulations (source of truth)
├── ai_prompts.py             # Structured AI prompt templates for all modules
├── pdf_generator.py          # ReportLab PDF report generation
├── stripe_utils.py           # Stripe payment integration
├── sample_data.py            # Test data including reference Sunshine VIC case
├── requirements.txt          # Python dependencies
├── README.md                 # This file
└── .streamlit/
    └── secrets.toml          # API keys (DO NOT COMMIT)
```

---

## 🏘️ Landlord Modules (8)

| # | Module | Description |
|---|--------|-------------|
| 1 | ⚡ Energy Efficiency Scanner | Analyses heating, cooling, hot water, insulation against 2027 standards |
| 2 | 📋 Minimum Standards Checker | Full 15-point checklist with pass/fail/uncertain per standard |
| 3 | 💰 ROI Simulator | Energy upgrade cost vs savings with 10-year projection chart |
| 4 | 📝 Listing Optimiser | AI-generated rental listings highlighting energy features |
| 5 | 💸 Rebate Tracker | Solar for Rentals ($1,400), VEU program, insulation subsidies |
| 6 | 🔍 Pre-Ad Auditor | Criminal offence warnings, compliance status before advertising |
| 7 | 🛡️ Safety Scanner | Risk assessment by age, mould, gas, electrical |
| 8 | 📅 Compliance Timeline | Personalised milestone timeline with calendar export |

## 🏠 Tenant Modules (5)

| # | Module | Description |
|---|--------|-------------|
| 9 | 🏠 Property Health Checker | Identifies issues and what landlord must fix |
| 10 | 💡 Bill & Comfort Predictor | Estimates annual energy costs by property type |
| 11 | ⚖️ Tenant Rights Guide | Repairs, rent, entry, bond, eviction rights |
| 12 | 🔎 Affordable Rental Finder | Budget analysis + suburb tips + inspection checklist |
| 13 | 💪 Negotiation Booster | Scripts, talking points, escalation paths |

## ✨ Premium Features

- **Smart Compliance Score™** (0–100) — weighted across standards, energy, safety, sustainability
- **Digital Rental Compliance Passport™** — shareable PDF with scores and ratings
- **Tenant Affordability Stress Index™** — rent-to-income ratio analysis
- **ESG Rental Rating™** — Environmental, Social, Governance rating
- **Regulation Impact Simulator** — 10-year cost projection for upcoming regulations
- **AI Dispute Risk Predictor** — VCAT risk assessment
- **Portfolio Dashboard** — Multi-property management via session_state
- **Suburb Intelligence Dashboard** — (Phase 2 placeholder)
- **International Student Quick Guide** — Plain English, key phrases in English

---

## 🔑 Key Victorian Regulations Hardcoded

### Minimum Rental Standards (25 November 2025)
15 mandatory standards — advertising non-compliant properties is a **criminal offence**:
1. Structural soundness | 2. Weatherproofing | 3. No significant mould (from building defects)
4. Secure locks | 5. Ventilation | 6. RCD safety switches | 7. Fixed heating
8. Smoke alarms | 9. Toilet/bathroom | 10. Kitchen | 11. Laundry | 12. Lighting
13. Vermin-proof bins | 14. Window latches | 15. Window coverings (secure cords from 1 Dec 2025)

### Energy Efficiency Standards
| Date | Requirement |
|------|------------|
| 1 Mar 2027 | Efficient electric heating/HW when gas fails; R5.0 insulation at new lease; 4-star showerheads |
| 1 Jul 2027 | Draughtproofing at new leases |
| 1 Jul 2030 | Efficient electric cooling in main living area — ALL rentals |

### Available Rebates
- **Solar for Rentals** — Up to $1,400 + interest-free loan (solar.vic.gov.au)
- **Victorian Energy Upgrades** — Subsidised heating, cooling, hot water (energy.vic.gov.au)
- **Insulation Rebates** — Via VEU program

---

## 💳 Monetisation

| Plan | Price | Target |
|------|-------|--------|
| Tenant | **Free** | All tenants |
| One-Time Report | **$14.99 AUD** | Individual landlords |
| Pro Monthly | **$29/month AUD** | Active landlords |
| Agency Monthly | **$99/month AUD** | Property management firms |

---

## 🚀 Deployment (Streamlit Community Cloud)

1. Push to GitHub (ensure `.streamlit/secrets.toml` is in `.gitignore`)
2. Go to [share.streamlit.io](https://share.streamlit.io)
3. Connect GitHub repo → select `app.py`
4. Add secrets in Streamlit Cloud dashboard
5. Deploy ✅

**Optional environment variables to set in Streamlit Cloud:**
```
OPENAI_API_KEY = sk-...
ANTHROPIC_API_KEY = sk-ant-...
STRIPE_SECRET_KEY = sk_live_...
MOCK_MODE = false
```

---

## 🛣️ Roadmap

### MVP (Current) — 13 Modules
- [x] All 8 landlord modules
- [x] All 5 tenant modules
- [x] Smart Compliance Score™
- [x] ESG Rating™
- [x] Portfolio Dashboard (session_state)
- [x] PDF reports (ReportLab)
- [x] Stripe integration
- [x] International student guide
- [x] Mock AI mode (free testing)

### Phase 2 — Real Data & Accounts
- [ ] User accounts & authentication
- [ ] Database backend (PostgreSQL/Supabase)
- [ ] Real suburb intelligence data
- [ ] Live API keys for AI
- [ ] Email notifications & reminders
- [ ] Calendar export (.ics)
- [ ] White-label agency reports
- [ ] Mobile app (Streamlit mobile or React Native)

### Phase 3 — Platform Expansion
- [ ] API for real estate platforms
- [ ] Agent network partnerships
- [ ] University housing integration
- [ ] Multilingual support (Mandarin, Vietnamese, Hindi, Arabic)
- [ ] Real-time regulation update alerts

---

## ⚠️ Disclaimer

This tool only aggregates and organises public information from official Victorian government sources. It is NOT professional, legal, financial, compliance, safety, or tenancy advice. Rules can change. Always verify directly with Consumer Affairs Victoria, Tenants Victoria, qualified tradespeople, and your own advisors. You remain fully responsible for your decisions, compliance, and safety. This is for information purposes only.

---

## 🔗 Official Sources

- [Consumer Affairs Victoria](https://www.consumer.vic.gov.au)
- [Energy.vic.gov.au](https://www.energy.vic.gov.au)
- [Solar.vic.gov.au](https://www.solar.vic.gov.au)
- [Tenants Victoria](https://www.tenantsvic.org.au)
- [VCAT](https://www.vcat.vic.gov.au)
- [RTBA](https://www.rtba.vic.gov.au)

---

*© 2025 VicRentalHub.ai | Built with Streamlit + Python | Victorian Government Data Only*
# VicRentalHub.ai
