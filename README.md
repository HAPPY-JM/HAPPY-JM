<div align="center">

![HAPPY JM - Forward Deployed Engineering](https://capsule-render.vercel.app/api?type=waving&color=000&height=200&section=header&text=HAPPY%20JM&desc=Forward%20Deployed%20Engineering%20%7C%20From%20Field%20Problems%20to%20Working%20Products&descSize=15&fontSize=52&fontColor=fff&animation=twinkling&fontAlignY=35&descAlignY=55)

</div>

## About Me

I'm JeongMin SEO, a software engineer with a frontend foundation and a focus on **Forward Deployed Engineering (FDE)**.

I visit the field, interview users, and work with them to understand what gets in the way of their work. From there, I connect UI, APIs, data, and automation into practical solutions, then keep improving them through real usage and feedback.

My experience spans smart-farm operations, internal business systems, ERP integration, and data-heavy dashboards. I care about making software useful in the workflow it is meant to support, not just shipping a screen.

[Portfolio](https://happy-jm-portfolio.vercel.app/) · [OK-marble / 옥구슬](https://ok-marble.vercel.app/)

---

## How I Work

| Stage | What I do |
| --- | --- |
| **Discover** | Visit users on site, listen to their pain points, and understand existing workflows and constraints. |
| **Define** | Work with users to clarify the problem, agree on priorities, and decide what a useful solution should do. |
| **Deliver** | Build across UI, APIs, databases, and integrations, including the validation and operational details needed for field use. |
| **Iterate** | Follow up after rollout, incorporate feedback, and use shared components and regression tests to support continued improvement. |

---

## Featured Work

### DRAG / DoctorAg

Smart-farm applications, internal operations, and management dashboards built around day-to-day business needs.

- **Shipment workflows:** Worked on the migration from Power Apps, connecting Vue screens with Spring Boot APIs and PostgreSQL persistence. Implemented change history, concurrent-edit handling, and Airflow-based daily preparation.
- **ERP-linked purchasing:** Built purchase review and approval workflows with permission checks, ERP status validation, revision checks, and approval snapshots.
- **Field data and decisions:** Developed cultivation-environment analysis APIs and screens, React production dashboards, and UI/API integration for Dr.Myco analysis results and feedback.
- **Delivery quality:** Added shared UI components, Storybook coverage, and unit, API-contract, and browser regression tests.

[Explore the projects](https://happy-jm-portfolio.vercel.app/projects.html)

### [OK-marble / 옥구슬](https://ok-marble.vercel.app/)

A Korean language web service that connects standard Korean with regional dialects, extending dictionary data from the original desktop project into an accessible web experience.

- Explore **21,426 dictionary entries across 18 regions** through search, regional filters, and standard Korean / dialect conversion.
- Learn through dialect quizzes, discover featured words, and save vocabulary in a personal wordbook stored in the browser.
- Connect a **Vue 3** interface to a **Python / UTagger** analysis server through a Vercel API gateway for morphology- and meaning-aware sentence conversion.
- Support responsive layouts, keyboard navigation, and explicit analysis-server status. Sentence conversion requires the server to be online; simple word conversion, dictionary search, quizzes, and the wordbook run in the browser.

**Built with:** Vue 3 · Vue Router · JavaScript · Vite · Python · UTagger · Vercel

[Try OK-marble](https://ok-marble.vercel.app/)

### [Samoiro / 사장님의 1분 경영회의](https://github.com/samoiro/hackathon)

A team hackathon project that turns public data into a one-minute weekly briefing for small restaurant owners: what changed around the store this week, and what to prepare first.

- Search a store by name; the industry is filled in from the place category, and the server collects **nearby cultural events (1.5 km, next 7 days), ingredient price trends, the weather forecast, real-time area congestion, and government support programs**.
- The server computes every number (distance, price change, prepare-by date); the LLM only writes the action cards, and each card cites the evidence it came from.
- One dashboard puts the week's key changes, AI-recommended tasks, and a shared checklist on top, followed by events, prices, area status, and support programs, with dark mode and layouts that adapt to the content width.
- **My part:** evidence collectors and the analysis API in Spring Boot, the FastAPI AI-server integration, switching the weather source to the Korea Meteorological Administration forecast, and a usability-focused redesign of the dashboard UI.

**Built with:** React 19 · TypeScript · Vite · Ant Design · Tailwind CSS · TanStack Query · Spring Boot · PostgreSQL / PostGIS · FastAPI · OpenAI

**Desktop**

https://github.com/user-attachments/assets/d00fd757-8c79-453e-8dcd-fb59c8c9ead0

**Mobile**

https://github.com/user-attachments/assets/3fb24ba5-758e-4c20-b3b8-e65a8ab8f363

[View the repository](https://github.com/samoiro/hackathon)

---

## Tech Stack

### Frontend & Product UI

<p>
  <img src="https://skillicons.dev/icons?i=vue,react,ts,js,vite,html,css,scss,tailwind&theme=light" alt="Vue, React, TypeScript, JavaScript, Vite, HTML, CSS, SCSS, and Tailwind" />
</p>

Vue 3 · React · TypeScript · Pinia · Vite · AG Grid · AG Charts · DevExtreme

### Backend & Data Integration

<p>
  <img src="https://skillicons.dev/icons?i=java,spring,postgres,python&theme=light" alt="Java, Spring, PostgreSQL, and Python" />
</p>

Spring Boot · JPA · MyBatis · PostgreSQL · REST / OpenAPI · ERP integration

### Automation & Quality

<p>
  <img src="https://skillicons.dev/icons?i=python,vitest,githubactions&theme=light" alt="Python, Vitest, and GitHub Actions" />
</p>

Python · Airflow · Storybook · Vitest · Playwright · API-contract and regression testing

### Cloud, Collaboration & Design

<p>
  <img src="https://skillicons.dev/icons?i=aws,docker,vercel,git,github,gitlab,figma&theme=light" alt="AWS, Docker, Vercel, Git, GitHub, GitLab, and Figma" />
</p>

AWS-connected services · Bedrock / CometChat API integration · Vercel · Monorepo collaboration · Figma · Reusable component design
