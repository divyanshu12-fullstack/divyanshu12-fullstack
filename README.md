<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/mission-control.png">
  <img src="assets/mission-control.gif" alt="Mission Control. An amber shipment route hands off to a cyan voice waveform." width="1280">
</picture>

# Divyanshu Dwivedi

**Full-stack AI engineer · Lucknow, India**

I build web products with explicit order states, scoped permissions, recovery paths, and AI agents that act on real data.

[DispatchPro](#dispatchpro) · [ClientConnect](#clientconnect) · [Portfolio](https://www.divyanshu.engineer/) · [LinkedIn](https://www.linkedin.com/in/divyanshu-dwivedi-4963282b9/) · [Email](mailto:divyanshudwivedi1290@gmail.com)

## Featured systems

### DispatchPro

**Logistics operations across customer, courier, and admin consoles.**

[![DispatchPro shipping rate calculator with a completed sample quote and a breakdown of billable weight and surcharges](assets/dispatchpro.jpg)](https://dispatch-pro-wine.vercel.app/quote)

The pricing engine quotes shipments by pincode, parcel dimensions, and billable weight. After booking, role-based transition rules and MongoDB transactions keep order state and history consistent. Race-safe assignment picks the least-loaded courier. One-time codes verify handoffs, and failed deliveries can be rescheduled or returned to origin.

**Stack** · React 19 · Node.js / Express · MongoDB · Atlas Vector Search

[Open DispatchPro](https://dispatch-pro-wine.vercel.app/) · [Try the rate calculator](https://dispatch-pro-wine.vercel.app/quote)

<details>
<summary>Inspect the order lifecycle</summary>

```mermaid
flowchart TD
    created[Created] --> assigned[Courier assigned]
    assigned --> transit[Picked up and in transit]
    transit --> out[Out for delivery]
    out --> delivered[Delivered with OTP]
    out --> failed[Failed attempt]
    failed --> reschedule[Reschedule when eligible]
    failed --> return[Return to origin]
```

The assistant combines curated FAQs with role-scoped live tools for tracking, pricing, and rescheduling.

</details>

### ClientConnect

**A multilingual voice assistant for project enquiries, bookings, and support.**

[![ClientConnect browser voice console on the AsterByte demo site, showing language options and consent before starting a conversation](assets/clientconnect.jpg)](https://asterbyte.divyanshu.engineer/demo)

The agent retrieves answers from **7 approved company documents** and uses **6 tool workflows** to handle enquiries, check and reserve consultation slots, and manage support tickets. Customer actions are gated by consent and access rules. The app records actions, sends follow-up emails, and has **50+ automated tests**.

**Stack** · React · Node.js / Express · Supabase · Bolna · Sarvam · Gemini

[Open the project walkthrough](https://asterbyte.divyanshu.engineer/demo) · [Open the voice interface](https://asterbyte.divyanshu.engineer/#conversation)

## More builds

### Draftly

Four CrewAI agents research, write, check brand rules, and prepare visual direction for LinkedIn and X drafts. FastAPI streams generation progress while a review screen shows the policy verdict and lets the user send the draft back or approve it for publishing. Built solo for the **Economic Times Hackathon 2026**, where it placed in the **Top 100**.

[![Draftly hackathon demo showing the approval workspace, a rejected compliance verdict, channel copy, and a visual-direction panel](assets/draftly.jpg)](https://enterprise-content-ai.vercel.app/)

**Stack** · Next.js 16 · FastAPI · CrewAI · PostgreSQL · OpenRouter

[Open Draftly](https://enterprise-content-ai.vercel.app/) · [View source](https://github.com/divyanshu12-fullstack/enterprise-content-ai)

### FormPilot

A local-first Chrome extension for repetitive applications. Its heuristic cascade handles roughly **85% of standard fields locally**. For ambiguous questions, the extension lets users request AI help field by field and saves corrections for the next form.

**Stack** · Chrome Manifest V3 · FastAPI · SQLite · OpenRouter

[View source and installation guide](https://github.com/divyanshu12-fullstack/FormPilot#readme)

### AI Call Analyzer

I built the web interface for a synthetic-speech detector backed by an SE-ResNet audio model. The project placed in the **Top 100 nationwide** at the HCL GUVI AI Impact Buildathon 2026.

[View the project repository](https://github.com/divyanshu12-fullstack/AI-Call-Analyzer)

## Experience

- **DekNek3D · Full-stack development intern** (Dec 2025–Mar 2026). Built two client-facing MERN applications, including a model-preview interface for an AI image-generation product.
- **Data Science Club, VIT Bhopal · Software development core member** (Jan 2025–May 2026). Helped build the club platform for **500+ active users** and reduced load times by **40%** through code splitting and lazy loading.
- **CertifyO · Technical trainer intern** (May–Jun 2025). Taught modern JavaScript and web APIs to **100+ students** through hands-on projects.
- **GirlScript Summer of Code · Open-source contributor** (2024–2025). Contributed fixes and feature improvements.

<details>
<summary>Toolkit, education, and achievements</summary>

- **Interfaces** · TypeScript, React, Next.js, Tailwind CSS, Chrome extensions
- **Services and data** · Python, FastAPI, Node.js, Express, PostgreSQL, MongoDB, Redis, Supabase
- **AI systems** · Voice AI, document-grounded retrieval, tool calling, CrewAI, Gemini, OpenRouter
- **Education** · B.Tech in Computer Science and Engineering, VIT Bhopal · 2023–2027 · **9.03/10 CGPA**
- **Credentials** · Oracle Agentic AI Foundations Associate · NPTEL Marketing Analytics Elite, Top 1% · NPTEL Introduction to Machine Learning Elite
- **Smart India Hackathon 2025** · Top 45 teams nationwide

</details>

## Contact

I’m open to full-stack, backend, and applied AI engineering roles. [Email me](mailto:divyanshudwivedi1290@gmail.com) or [connect on LinkedIn](https://www.linkedin.com/in/divyanshu-dwivedi-4963282b9/).
