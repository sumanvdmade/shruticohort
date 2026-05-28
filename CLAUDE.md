# CLAUDE.md — Project Memory

## Project
Shruti Suman personal brand / parody site. Static `index.html` + `css/` + `js/`.
Theme: "Founder @ Stealth · Agentic SaaS Distributor." No build step; open `index.html`.

---

## Working notes & hypotheses

### 2026-05-27 — Hypothesis: consulting-firm "operators" as the enablement + consumption engine for in-house AI platforms

**The question we ended on:** When a company has an AI platform — built in-house or by a
consulting firm (McKinsey / Accenture / IBM) — how do operators actually teach employees to
build agents on it?

**Proposed model (as stated):**
- Partner directly with the consulting firms; onboard their professional-services (PS) people as
  "operators."
- Any employee who wants to learn gets ~2 sessions; operators get matched/filtered to them.
- Sell on a **consumption model**: an in-house platform with *no usage* gives no signal of value,
  which is the churn tell. PS operators both *enable* employees and *drive consumption* for the
  business teams.

---

### Research: for / against (with pushback)

#### Where the hypothesis is RIGHT (for)

1. **Consumption is the correct health/churn signal.** Usage-based pricing maps to ~115–130% net
   revenue retention vs. ~95–105% for flat subscriptions; finance teams now track usage trends and
   cohort expansion as the leading churn indicators. "No usage on an in-house platform" being the
   churn tell is well-supported — the intuition is sound.
2. **The last-mile adoption gap is real and underserved.** ~88% of enterprise AI agents never reach
   production; failure is organizational/enablement, not the tech. Super-users hit ~5x productivity
   but firms lack a mechanism to spread it. An operator-led "teach me to build an agent" motion
   targets exactly this gap.
3. **The Palantir / FDE analog validates the mechanic.** Embedding people who build *with* the
   customer until something runs in production is what converts a platform into high-margin
   recurring consumption — now copied by Anthropic and OpenAI as their enterprise GTM. Enablement-
   that-drives-consumption is a proven motion.
4. **Consulting firms solve the cold-start supply problem.** They already have trusted, embedded
   bodies at the C-suite and underutilized bench capacity — cheap, fast operator supply without
   us hiring.

#### Where it breaks (against / pushback)

1. **Incentive conflict is the core risk.** Consulting PS monetizes *billable hours and large
   engagements*, not your consumption. Teaching employees to self-serve agents *cannibalizes* the
   firm's delivery/managed-services revenue. Why would Accenture train a client to stop needing
   Accenture? Note the Palantir analog uses *its own* FDEs — aligned to platform consumption — not
   a third party with a competing P&L.
2. **Coopetition / channel conflict.** These firms ship their *own* GenAI platforms — Accenture AI
   Refinery, IBM watsonx + watsonx Orchestrate, McKinsey Lilli/Rewired. As operators on our
   platform they can steer to their IP and disintermediate us, especially if they also *built* the
   client's platform.
3. **Consumption is necessary but gameable.** Operators paid to "drive consumption" can inflate
   vanity usage (token burn, demo agents) that produces a *false* retention signal — usage up,
   renewal still dies when the CFO asks for ROI. Must measure value-based consumption (workflows
   automated, hours saved, *repeat/retained* usage), not raw spend.
4. **Two sessions ≈ demos, not durable builders.** Production agents need evals, guardrails, tool/
   data integration. Two sessions likely yields a spike that decays. Need a path beyond: templates,
   office hours, async support — or consumption won't stick.
5. **Unit economics.** Consultant operators are expensive ($200–500+/hr). Incremental consumption
   must exceed a high enablement cost, or the per-employee math is negative early.
6. **Buyer governance objection.** A firm that builds the platform, staffs the operators, *and* is
   paid on the consumption it drives = three bites of the apple → procurement/audit red flag and
   deeper consultant lock-in CIOs are trying to escape. Disintermediation risk too (client + firm
   transact directly, cut out the platform).

#### Net take / how to de-risk
- Diagnosis is right (consumption = churn signal; last mile = real gap). The *mechanism* — generic
  consulting PS as operators — has a structural incentive conflict.
- Strongest version: pay operators on **consumption rev-share, not hours**, so their P&L aligns
  with ours; tie incentives to **retained** consumption + business outcomes, not first-month
  spikes, to kill the gaming.
- **Diversify operator supply** beyond consulting bench (certified independents + internal power-
  user champions) to blunt disintermediation, lock-in objections, and bench-quality variance.
- Pilot with **one** consulting partner on rev-share to test alignment before betting on it.
- Define the activation metric (time-to-first-*production*-agent) and a value metric distinct from
  raw usage.

#### Sources
- a16z, *Retention Is All You Need* — https://a16z.com/ai-retention-benchmarks/
- m3ter, *Net Revenue Retention and SaaS Valuations: 2026* — https://www.m3ter.com/blog/net-revenue-retention
- WRITER, *Enterprise AI adoption in 2026* — https://writer.com/blog/enterprise-ai-adoption-2026/
- HackerNoon, *Enterprises Confront the AI Agent Scaling Gap in 2026* — https://hackernoon.com/enterprises-confront-the-ai-agent-scaling-gap-in-2026
- MindStudio, *Palantir's Forward Deployed Engineer Model* — https://www.mindstudio.ai/blog/palantir-forward-deployed-engineer-model-anthropic-openai
- Consulting Huber, *The Big Consulting AI Frameworks, Compared (2026)* — https://consulting-huber.com/ai-consulting-frameworks-compared.html
- McKinsey, *Rewiring the way McKinsey works with Lilli* — https://www.mckinsey.com/capabilities/tech-and-ai/how-we-help-clients/rewiring-the-way-mckinsey-works-with-lilli
