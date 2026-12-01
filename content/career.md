---
title: "Lead Software Engineer: Backend, Data Platforms, AI-Assisted Delivery"
draft: false
---

{{< print-button >}}

---

- **Name:** Davit Sargisyan
- **Email:** contact@davvi.io
- **Location:** Abu Dhabi, UAE. Open to roles in the UAE, Armenia, or remote.
- **Website:** [davvi.io](https://davvi.io)
- **GitHub:** [github.com/davvi](https://github.com/davvi)
- **LinkedIn:** [linkedin.com/in/dsargisyan](https://www.linkedin.com/in/dsargisyan/)

---

## Profile

Software engineer with 10+ years in backend systems and infrastructure, the last seven leading a team that builds a data analysis and intelligence platform working on petabytes of data. Alongside that job I design, build and run my own products end to end: the data model, the backend, the interface, the infrastructure and the deployment pipeline. I work with AI coding agents every day and have built a system for running them safely on real projects. Comfortable both leading people and writing the code.

---

## Core Skills

- **Languages:** Java, Go, TypeScript, SQL
- **Backend:** Spring Boot, microservices, REST and OpenAPI, gRPC/ConnectRPC, event-driven and job-queue systems
- **Data:** Elasticsearch, ClickHouse, Oracle, PostgreSQL, large data pipelines
- **Infrastructure:** Kubernetes (k3s), Docker, Terraform, AWS, Linux, GitHub Actions, GitLab CI, Jenkins
- **Security and identity:** Keycloak, OAuth2 and OpenID Connect, secrets management, sandboxing
- **AI engineering:** Claude Code, Anthropic API, tool use and MCP, agent orchestration, approval and review workflows
- **Leadership:** team lead for 6 engineers, hiring and interviewing, code review, architecture
- **Spoken languages:** Russian (native), Armenian (native), English (upper-intermediate)

---

## Independent Products

*2026 – Present, built alone alongside a full-time role. Details on the [projects page](/projects).*

### OpenPlan — [openplan.am](https://openplan.am)
A 2D floor-plan CAD tool that runs in the browser, with an AI drafting assistant. Started from a tool I needed and could not find; people now use it daily.

- Wrote the CAD engine in TypeScript: wall joins, openings, room detection, snapping, automatic dimensions and undo.
- Built "Draft with Claude", an agent that reads the plan and draws on it through about 25 tools. Each change is a proposal the user accepts or discards.
- Built a PDF-to-plan import that extracts vector geometry, has the model redraw it, and cleans the result deterministically.
- Run the whole service: API, PostgreSQL, sign-in, per-user key storage, usage metering, Kubernetes deployment and Terraform-managed AWS.

### Aurelo
My own system for handing engineering work to AI agents and reviewing what they do. I use it daily to automate development across my projects.

- Agents run in Docker sandboxes with no direct network route. Every outward action (network, credentials, git push) waits for my approval.
- Wrote a security test suite in which a scripted hijacked agent attacks the real server and runner.
- Go backend generated from a single OpenAPI specification, PostgreSQL for data, jobs and live updates, React front end.
- Developed with a repeatable multi-agent process: a written plan per phase, parallel agents in separate git worktrees, a merge step, and a full quality gate before release.

---

## Professional Experience

### Lead Java Developer
**Ascalon, Abu Dhabi** | *Feb 2020 – Present*

Data analysis and data intelligence platform. Most details are confidential.

- Lead a team of 6 engineers; take part in hiring and run technical interviews.
- Design and build backend services in Java for a platform of tens of services.
- Build and operate data pipelines and analysis over petabytes of data.
- Work in depth with Elasticsearch, ClickHouse and Oracle for search and analytics at that scale.

### Lead Java Developer & DevOps Engineer
**Menu Group UK LTD, Yerevan** | *Aug 2018 – Feb 2020*

Food-delivery company operating in 3 countries and tens of cities.

- Designed the dispatching system that assigned thousands of orders a day in each country.
- Owned its full lifecycle, from architecture to deployment, within a team of 20.
- Built the GitLab CI/CD pipeline with automated tests that the team released through.

### Senior Java Developer
**LLC Vocalize, Moscow** | *Jul 2017 – Aug 2018*

- Built an automated IVR (voice menu) product for personal and business use on an Avaya VoIP gateway.
- Integrated it with external applications, including a personal assistant on the phone.
- Built an outbound calling system that collected statistical survey data.
- Led a team of 6 engineers.

### Java Developer & DevOps
**T-Solutions, Yerevan** | *Dec 2016 – Jul 2017*

- Developed telecom applications hosted on AWS.
- Configured and operated an Asterisk VoIP gateway.

### Senior System Administrator
**Beeline Armenia, Yerevan** | *Jul 2015 – Dec 2016*

- Administered switch control systems, Oracle databases and the CRM for a mobile operator.

---

## Education

**B.Sc. in Computer Science**
*National University of Architecture and Construction, Yerevan* | *2016*
