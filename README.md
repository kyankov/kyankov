### Hi, I'm Kostadin 👋

**Applied AI engineer in Plovdiv, Bulgaria** — Python · data & LLM workflows · client delivery.
I take a real user's problem, build a working system around it and keep it running in production.
Before software: 20 years in the US in hands-on, customer-facing technical roles.

**How I deliver — example: Saldo, an AI news bulletin built for an accountant**

```mermaid
flowchart LR
    U["The user's problem<br/>reading 5 news sources every morning<br/>to find what affects her clients"] --> R["Requirements<br/>which sources · what “important” means<br/>what she must do about it"]
    R --> B["Build<br/>Cloudflare Worker + cron every 30 min<br/>LLM scores 0–10 and summarises"]
    B --> T["Verify<br/>real-browser tests · daily cost cap<br/>(≈ €0.50 / month)"]
    T --> S["Ship + monitor<br/>failed items retried next run"]
    S --> F["Her feedback"] --> R
```

**What I'm building**

- **TICKDECK** — a real-time market-data platform running 24/7 with real capital: 46 instruments (crypto, gold,
  oil, indices, equities), 20+ independent signal paths, an ML model and a local LLM as a second opinion,
  risk controls and monitoring that reconciles the server with the exchange every 5 minutes.
  [tickdeck.xyz](https://tickdeck.xyz) · infrastructure sample with a system diagram: [apex-one](https://github.com/kyankov/apex-one)
- **Nasheto Studio** — five apps for Bulgarian users (Android + web): *Bulgaria in your pocket*, Panitsa, Lotos,
  Knizhovnik and Saldo. [nasheto.app](https://nasheto.app)
- **nasheto-tour** — the onboarding tour used in those apps, open source (MIT), works under strict CSP and
  Trusted Types: [repo](https://github.com/kyankov/nasheto-tour) · [live demo](https://kyankov.github.io/nasheto-tour/)

**Tools:** Python (pandas, scikit-learn, LightGBM, FastAPI, pytest) · SQL / SQLite · JavaScript · Linux (systemd, cron) ·
GitHub Actions · Cloudflare Workers · Anthropic API · local LLMs · *learning now:* Docker, PostgreSQL

**How I work with AI tools:** Claude Code is my pair programmer — I write the spec, review every diff,
own the tests and the production decisions.

**The lesson I value most:** in May 2026 I found that 99% of the trades in my database were simulations, not real
ones — the great results were an illusion. Since then: nothing goes live without being measured.

📫 [kostadin@nasheto.app](mailto:kostadin@nasheto.app) · [linkedin.com/in/kokalito](https://www.linkedin.com/in/kokalito) · [About me & CV](https://nasheto.app/kostadin)
