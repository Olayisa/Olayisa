# Hi, I'm Yisa R. O. (Ola)

### AI Product Manager / Technical Lead who Ships · [Araflo Software Platform](https://www.araflo.com)

I started on oilfield sites, commissioning instruments and keeping processes in spec. Today I lead Araflo, a product I took from an idea to a live platform. The habit carried over: learn how the work is actually done, pick the problem worth solving, build it, then check it from the customer's side before calling it done.

---

## Araflo

[Araflo](https://www.araflo.com) is a vertical fintech SaaS platform embedded with AI automation, built for small businesses, wellness practitioners and service businesses. It has been live in production since 2026. I own the product vision, discovery, roadmap and architecture, and I write, test and release the code.

### Decisions I made

- A practitioner was paying for five separate tools: scheduling, intake forms, payments, bookkeeping and nothing at all for business health. Araflo replaces them with one, for people who have never used a CRM.
- Pricing has three tiers ($39, $69 and $99 a month) that follow how far a practice has grown, from payments and intake up to AI insights and community.
- I turned down a video option that needed every practitioner to hold a Google Workspace licence. We self-host branded video instead, so it works whatever email a customer uses.
- Ara, the built-in business companion, analyzes each merchant's own numbers and never talks in finance jargon. "Churn" becomes "clients who haven't returned", and each answer ends with one next step.
- Ara only uses the merchant's own data, sends at most three insights a night, and the owner reviews anything before it goes to a client.

### What I shipped

| Area | Delivered |
|---|---|
| Payments | Stripe Connect Express onboarding, virtual terminal, subscriptions, invoices, signature-verified webhooks with database-enforced idempotency |
| Booking and intake | One-link client booking with consent, server-checked pricing, deposits, calendar export and reminders |
| AI and ML | Ara Agent; payment anomaly scoring that trains per merchant once there's enough history; retention scoring and cash-flow forecasting |
| Araflo Meet | Web and Android video for sessions, inside the booking flow |
| Trust and security | OAuth sign-in, protected sessions, email verification, optional two-step sign-in, tenant isolation and audit records |
| Release discipline | 490+ automated tests, owner approval for every production release, migration review and a rollback plan each time |

Built with Python, FastAPI, PostgreSQL, Stripe, Ara Agent, the Claude API, VS Code, Claude Code, Codex and pytest.

---

## How I work

I start with the operator's real day: what they do, where it hurts, what they'd pay to stop doing. Scope, user journeys and acceptance criteria come out of that.

Work gets prioritized on customer pain, risk and what it's worth. Prototypes and tester feedback decide whether something gets refined, pushed back or dropped.

I use AI Agent Assistant to find out quickly whether an idea is feasible. Checking what they produce is my job, not theirs.

Before anything launches it has tests, human review, privacy controls and a way back.

And I keep three statements apart: "the tests pass", "it's deployed" and "the customer flow works". Each one gets checked on its own.

---

## Other AI work

| Project | What it shows |
|---|---|
| Multi-AI Agent System for Healthcare | Coordinated agents with deterministic retrieval, cited summaries, limited tool permissions and a hand-off to a human, with 159 passing tests. Protected health information is kept away from external services. |
| LLMGuard Infrastructure Safety Lab | A gateway that works with any model provider. It catches prompt injection and leaked secrets, enforces tool-use rules, asks a human before risky actions and runs repeatable safety evaluations. |
| [Customer Churn Prediction](https://customer-churn-ml.streamlit.app) | A churn model you can question with SHAP, live on Streamlit (XGBoost, LightGBM, Optuna) |
| [CyberShield AI](https://github.com/Olayisa/cybershield-ai-streamlit-ML) | Flags phishing emails and malicious links with a confidence score, one at a time or in batches |

---

## My path

Oilfield electrical/electronics, instrument configuration and automation → Scrum Product Owner, Business Analyst, Gen AI/ML, Program Specialist (government) and TheSkillGarage's Araflo Validation → Araflo

| Stage | Where | What I did |
|---|---|---|
| Oilfield electrical/electronics, instrument configuration and automation | Schlumberger, C&J Energy Services, Point Forward | Configured master and slave board firmware. Commissioned and tested pumps and their HMI functions. Ran loop checks, calibration, PLC/DCS configuration and process control. Used SAP ERP for preventive maintenance and inventory. Prevented more than $1M in potential losses. |
| Scrum Product Owner, Business Analyst, Gen AI/ML, Program Specialist (government) | Scrum Alliance (Certified Scrum Product Owner), Prepzee Learning (Gen AI/ML program), TheSkillGarage, Texas state government | Discovery, roadmaps, user stories and KPIs for AI and data products. Procurement, vendor coordination and audit-ready operations in a regulated setting. |
| Araflo | Technical Lead and Product Manager / Product Owner | Built a vertical fintech SaaS platform with AI automation from zero: vision, strategy, roadmap, code and production release. |

---

## Toolkit

Product: `Discovery` `Roadmaps` `Prioritization` `PRDs` `User stories` `Acceptance criteria` `KPI design` `Experimentation` `Launch readiness`

AI and data: `LLM applications` `Agent orchestration` `RAG and grounding` `Evaluation` `Python` `SQL` `scikit-learn` `XGBoost` `Prophet` `pandas`

Build and delivery: `FastAPI` `PostgreSQL` `REST APIs` `pytest` `Git/GitHub` `Docker Compose` `Claude Code` `Codex` `Power BI` `Tableau` `Streamlit`

---

## Education and credentials

- B.S. in Industrial Technology, University of Texas Permian Basin
- Associate degrees in Electrical and Electronics Engineering, and in Physical Science
- Certified Scrum Product Owner (CSPO), Scrum Alliance
- Generative AI and Machine Learning Professional Program, Prepzee Learning (2026)
- Industrial Network Architecture Engineer, Rockwell Automation

---

## Connect

[![Araflo](https://img.shields.io/badge/Araflo-araflo.com-0A2E6F?style=flat)](https://www.araflo.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-olayisa-0077B5?style=flat&logo=linkedin)](https://linkedin.com/in/olayisa)
[![Email](https://img.shields.io/badge/Email-olayisa%40outlook.com-blue?style=flat&logo=gmail)](mailto:olayisa@outlook.com)
