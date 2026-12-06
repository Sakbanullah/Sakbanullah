<div align="center">

```
$ whoami
sakbanullah — software engineer · backend · full-stack · ai applications
```

# Sakbanullah

**Software Engineer** — Backend Engineering · Full-Stack Development · AI Application Engineering

[![GitHub](https://img.shields.io/badge/GitHub-Sakbanullah-0D1117?style=flat-square&logo=github&logoColor=C9D1D9)](https://github.com/Sakbanullah)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-sakbanullah--dwi--oktavian-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sakbanullah-dwi-oktavian-52b7362a2/)
![Status](https://img.shields.io/badge/status-open_to_opportunities-238636?style=flat-square)

</div>

---

## About

Informatics Engineering graduate (Universitas Bina Darma, 2021–2025, GPA 3.72). I build server-side systems, and I care most about the parts that are hard to get right: relational schema design, transaction boundaries, settlement and credit logic, and role-based access control.

Most of my work is TypeScript on the backend — NestJS, Prisma, PostgreSQL or MariaDB — paired with a Next.js or React frontend. I am currently extending into AI application engineering: integrating LLM providers, defining structured outputs, and constraining model behaviour so results stay verifiable instead of plausible-looking.

I write systems where the money, the scores, and the permissions have to be correct.

<table>
<tr>
<td width="50%" valign="top">

**🎓 Education**

Informatics Engineering
Universitas Bina Darma · 2021–2025
GPA 3.72

</td>
<td width="50%" valign="top">

**🎯 Focus**

- Backend Engineering
- Full-Stack Development
- AI Application Engineering

</td>
</tr>
</table>

---

## Stack

| Layer | Technologies |
| :-- | :-- |
| **Languages** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **Backend** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) |

---

## Featured Projects

### AgroLedger
*Agricultural finance and settlement management for palm and rubber plantations.*

[![Repo](https://img.shields.io/badge/repository-agroledger-0D1117?style=flat-square&logo=github&logoColor=C9D1D9)](https://github.com/Sakbanullah/agroledger)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) ![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)

Replaces the weekly handwritten ledger with a digital one: recording sales, splitting proceeds between plot owners and workers, and tracking the resulting credit and settlement obligations.

- **Sales workflow** — explicit `PENDING → CONFIRMED → COMPLETED` state machine; confirmed sales are edit-restricted, and cancellations and deletions are recorded rather than lost.
- **Immutable rate history** — commission rate and applied commission are stored per sale, so changing the default rate in settings never rewrites past transactions.
- **Settlements and credit** — owner settlements and worker settlements are recorded as their own entities, kept separate from sale data; worker credit balances drive kasbon deductions.
- **Multi-plot accounts with scoped ownership** — a single account manages many plots, each with a commodity and an `OWN` / `RELATIVE` ownership type.
- **Multiweighing model** — a worker can be weighed multiple times per sale; a `RubberSaleWorkerWeighing` table holds each weighing while the worker row keeps the rolled-up totals.
- **LLM-assisted data entry** — provider-agnostic LLM configuration (base URL, key, model, timeout) behind a note-scanning workflow, with every result reviewed and confirmed by the user before it is committed.

<sup>Backend: NestJS · Prisma 7 (`@prisma/adapter-mariadb`) · MariaDB · 21 Prisma models. Frontend: Next.js (App Router) · React 19 · TypeScript · Tailwind CSS.</sup>

### TryoutSim
*CPNS SKD examination practice platform, built local-first.*

[![Repo](https://img.shields.io/badge/repository-tryoutsim-0D1117?style=flat-square&logo=github&logoColor=C9D1D9)](https://github.com/Sakbanullah/tryoutsim)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)

Runs tryouts and practice sessions for the Indonesian CPNS SKD exam across its three sub-tests (TWK, TIU, TKP) and keeps all data on the user's own machine.

- **Frozen-snapshot scoring** — scores are computed deterministically from a snapshot of the session taken at start, so a later question-bank edit cannot retroactively change a result.
- **Session runner** — answer autosave, pause/resume, submit, scoring, result, and review, with a deletion-impact check before any destructive action.
- **Question bank lifecycle** — draft, review, lifecycle transitions, bulk archive, duplicate-cluster detection, and sampling outcomes.
- **Layered PostgreSQL** — Prisma schema plus versioned migrations, running with separate migration and application database roles.
- **Honest degradation** — the frontend ships a mock-data mode for development; routes the backend does not implement yet return an explicit "not available", never fabricated data.
- **Provider routing for generation** — AI providers, model capabilities, routing rules, and generation jobs modelled as first-class backend resources.

> Status: actively developed. The frontend, backend, and PostgreSQL schema are working; the analytics and recommendation endpoints that turn stored history into progress reports are in progress. See the repository README for the exact boundary.

<sup>Backend: Node.js 24 (`node:http`, no framework) · Prisma 7 (`@prisma/adapter-pg`) · PostgreSQL · `node:test` suites. Frontend: React 19 · Vite · TypeScript · React Router 7 · Tailwind CSS.</sup>

### Raccoon Coffee
*Coffee shop website and community platform — freelance engagement.*

[![Repo](https://img.shields.io/badge/repository-raccoon--coffee-0D1117?style=flat-square&logo=github&logoColor=C9D1D9)](https://github.com/Sakbanullah/raccoon-coffee)
![Next.js](https://img.shields.io/badge/Next.js_13-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS_10-E0234E?style=flat-square&logo=nestjs&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

Delivered as Freelance Web Developer: a public storefront, an admin CMS, and the community photo submission flow known as the Raccoon Wall.

- **Full-stack architecture** — a Next.js 13 frontend over a NestJS 10 API, with the Prisma schema and data-access layer owned by the backend.
- **Admin CMS** — separate authenticated surface for managing content rather than editing data by hand in the database.
- **Community submissions and moderation** — user-submitted photos enter a review queue and are published only once approved.
- **Authentication hardening** — JWT authentication with bcrypt password hashing and request throttling on the API.

<sup>Frontend: Next.js 13.5 · React 18 · TypeScript. Backend: NestJS 10 · Prisma 6 · JWT · bcryptjs · MySQL (MariaDB-compatible).</sup>

---

## Engineering Interests

**Transaction handling and database consistency** — Multi-step writes that cross several tables — a sale, its commission, its settlement, a credit deduction — held inside a single transaction boundary so a failure halfway through leaves nothing partial behind. Forward-only migrations, constraints enforced in the schema, and immutable historical records kept immutable by design.

**Authentication and authorization** — JWT issuance and lifetime handling, password hashing and request throttling on the way in, and scoped access where the same account can only act on the plots or records it owns.

**API design and error handling** — Resource modelling with explicit state machines instead of free-form status strings, and error contracts a client can branch on: which routes are unavailable, why a transition was rejected, what a deletion will affect before it runs.

**AI integration and structured outputs** — Multiple LLM providers behind one configuration (base URL, key, model, timeout), routing generation jobs per model capability, and constraining output so it is validated and confirmed at the boundary rather than trusted as free text.

**Software testing and validation** — Domain rules and deterministic scoring covered by tests, fixture-based self-checks that run without a server, and validation placed at the point untrusted input enters rather than scattered through the call stack.

---

## Contact

Open to backend, full-stack, and AI application engineer roles.

- **LinkedIn:** [sakbanullah-dwi-oktavian](https://www.linkedin.com/in/sakbanullah-dwi-oktavian-52b7362a2/)
- **GitHub:** [@Sakbanullah](https://github.com/Sakbanullah)

<div align="center"><sub>Built and maintained by Sakbanullah.</sub></div>
