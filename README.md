<!-- Add this README and the assets/ folder to divyanshu12-fullstack/divyanshu12-fullstack. -->
<!-- Project descriptions and credentials follow the supplied portfolio content. -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="Divyanshu Dwivedi — Full Stack Developer. Interfaces, APIs, and stateful workflows." src="./assets/header-light.svg" width="1200">
</picture>

<p align="center">
  <a href="https://www.divyanshu.engineer/"><b>Portfolio ↗</b></a> &nbsp;·&nbsp;
  <a href="https://drive.google.com/file/d/1ALqRn5NbCD5QrsnllB3iYZvp-V95eQjr/view?usp=sharing"><b>Résumé ↗</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/divyanshu-dwivedi-4963282b9/"><b>LinkedIn ↗</b></a> &nbsp;·&nbsp;
  <a href="mailto:divyanshudwivedi1290@gmail.com"><b>Email ↗</b></a>
</p>

<p align="center">
  Lucknow, India &nbsp;·&nbsp; VIT Bhopal, CSE ’27 &nbsp;·&nbsp; CGPA&nbsp;9.03&nbsp;/&nbsp;10<br>
  <b>Open to full stack and backend opportunities</b>
</p>

I build web products, browser tools, and AI workflows—from the interface to the API and data model. I’m especially interested in what happens after the happy path: a delivery that fails, a form field that was matched incorrectly, or an AI draft that needs a second look.

**Stateful backends · Local-first tools · Reviewable AI**

<p>
  <a href="#selected-builds">Selected builds</a> &nbsp;/&nbsp;
  <a href="#decisions-i-care-about">Engineering decisions</a> &nbsp;/&nbsp;
  <a href="#my-toolkit">Toolkit</a> &nbsp;/&nbsp;
  <a href="#experience">Experience</a>
</p>

---

## Selected builds

### [DispatchPro](https://github.com/divyanshu12-fullstack/DispatchPro) · Courier operations

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/dispatchpro-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/dispatchpro-light.svg">
  <img alt="DispatchPro journey: quote, book, assign, track, and confirm delivery." src="./assets/dispatchpro-light.svg" width="1200">
</picture>

A courier platform connecting customers, field agents, and admins. The interesting part is coordinating delivery pricing, courier capacity, and order changes when several people act at once.

- **Guard the workflow:** role permissions, transition rules, MongoDB transactions, and concurrency guards protect order updates and assignment.
- **Handle the exceptions:** an assignment queue, manual admin intervention, OTP confirmation, and rescheduling give orders a route forward.
- **Ground the support:** FAQ retrieval and role-scoped tools connect AI assistance to tracking, pricing, and rescheduling data.

`React 19` `Express` `MongoDB` `Atlas Vector Search`

[Explore the code ↗](https://github.com/divyanshu12-fullstack/DispatchPro) · [Open the app ↗](https://dispatch-pro-wine.vercel.app/)

### [FormPilot](https://github.com/divyanshu12-fullstack/FormPilot) · Form autofill with a review step

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/formpilot-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/formpilot-light.svg">
  <img alt="FormPilot separates detection, local matching, filling, and read-back verification. Open-ended answers stay reviewable." src="./assets/formpilot-light.svg" width="1200">
</picture>

Repeated placement and hackathon applications inspired a Chrome extension that fills routine answers from a local profile and saved corrections.

- **Separate the stages:** site adapters detect controls; local matching selects answers; control-specific methods fill them; read-back verification checks the result.
- **Keep judgment visible:** open-ended questions get per-field AI drafts for review. Consent stays with the user, and existing answers are preserved.

Routine profile matching stays local. Résumé parsing and answer drafting use AI.

`Manifest V3` `FastAPI` `SQLite` `Playwright`

[Explore the code ↗](https://github.com/divyanshu12-fullstack/FormPilot)

### [Draftly](https://github.com/divyanshu12-fullstack/enterprise-content-ai) · Policy-aware content workflows

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/draftly-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/draftly-light.svg">
  <img alt="Draftly workflow: research, writing, policy checks, visual direction, and human review." src="./assets/draftly-light.svg" width="1200">
</picture>

Built solo for the Economic Times AI Hackathon, Draftly moves a content brief through research, writing, brand policy checks, and visual direction.

- **Make handoffs visible:** CrewAI coordinates four specialist agents while FastAPI streams progress to the Next.js interface through SSE.
- **Give people control:** users can inspect, edit, reject, or retry a draft before publishing. User API keys are stored with Fernet encryption.

`Next.js 16` `FastAPI` `PostgreSQL` `CrewAI` `OpenRouter`

[Try the workflow ↗](https://enterprise-content-ai.vercel.app/) · [Explore the code ↗](https://github.com/divyanshu12-fullstack/enterprise-content-ai)

### [RepoLens](https://github.com/divyanshu12-fullstack/github-analyzer) · Explainable repository analysis

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/repolens-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/repolens-light.svg">
  <img alt="RepoLens scoring weights: README 25%, commits 20%, tech stack 30%, and complexity 25%, producing a deterministic score from 0 to 100." src="./assets/repolens-light.svg" width="1200">
