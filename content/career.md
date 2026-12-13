---
title: "Lead / Staff Software Engineer: Backend, Data Platforms, AI Engineering"
description: "CV of Davit Sargisyan, lead software engineer: Java and Go backends, petabyte-scale data platforms, Kubernetes infrastructure, and products built end to end with AI agents."
draft: false
---

{{< cv-header
    name="Davit Sargisyan"
    role="Lead / Staff Software Engineer: Backend, Data Platforms, AI Engineering"
    location="Abu Dhabi, UAE"
    email="contact@davvi.io"
    website="davvi.io"
    linkedin="linkedin.com/in/dsargisyan"
    github="github.com/davvi"
    note="Open to roles in the UAE, Armenia, or remote." >}}

## Profile

Lead software engineer with 10+ years in backend systems and infrastructure. For the last seven years I have led a team of 6 on a data analysis and intelligence platform that does heavy processing over petabytes of data, where I work hands-on on the core framework, its performance and its security. Outside that role I designed, built and now run two products of my own, from the data model to the deployment pipeline, including a system for running AI coding agents safely on real projects.

## Core Skills

- **Languages:** Java, Go, TypeScript, SQL
- **Backend:** Spring Boot, microservices, gRPC/ConnectRPC, REST and OpenAPI, RabbitMQ, service discovery, event-driven and job-queue systems
- **Data:** Elasticsearch, ClickHouse, Oracle, PostgreSQL, Valkey, clustered deployments, large data pipelines
- **Infrastructure:** Kubernetes (k3s), Docker, Terraform, AWS, Linux, GitHub Actions, GitLab CI, Jenkins
- **Security and identity:** Keycloak, OAuth2 and OpenID Connect, secrets management, sandboxing
- **AI engineering:** Claude Code, Anthropic API, tool use and MCP, agent orchestration, approval and review workflows
- **Leadership:** leading a team of 6, hiring and technical interviews, architecture, code review
- **Spoken languages:** Russian (native), Armenian (native), English (upper-intermediate)

## Professional Experience

### Lead Java Developer
**Ascalon, Abu Dhabi** | *Feb 2020 – Present*

Data analysis and data intelligence platform that does heavy processing over petabytes of data. Most details are confidential.

- Lead a team of 6 engineers: architecture, code review, hiring and technical interviews.
- Build the platform's core framework, the layer that handles communication between services, service discovery, authentication and data processing.
- Focus on performance optimisation and security of that framework and of the processing that runs on it.
- Run everything clustered: Elasticsearch, ClickHouse, Oracle, RabbitMQ, Valkey and Keycloak, with services talking over gRPC.

*Java, Spring Boot, gRPC, RabbitMQ, Keycloak, Elasticsearch, ClickHouse, Oracle, Valkey*

### Lead Java Developer & DevOps Engineer
**Menu Group UK LTD, Yerevan** | *Aug 2018 – Feb 2020*

Food-delivery company operating in 3 countries and tens of cities.

- Designed the dispatching system that assigned thousands of orders a day in each country, and owned it from architecture to deployment within a team of 20.
- Built the GitLab CI/CD pipeline, with automated tests, that the whole team released through.

### Senior Java Developer
**LLC Vocalize, Moscow** | *Jul 2017 – Aug 2018*

- Led a team of 6 engineers building an automated IVR (voice menu) product on an Avaya VoIP gateway, for personal and business use.
- Integrated it with external applications, including a personal assistant on the phone, and built an outbound calling system that collected statistical survey data.

### Java Developer & DevOps
**T-Solutions, Yerevan** | *Dec 2016 – Jul 2017*

- Developed telecom applications hosted on AWS; configured and operated an Asterisk VoIP gateway.

### Senior System Administrator
**Beeline Armenia, Yerevan** | *Jul 2015 – Dec 2016*

- Administered switch control systems, Oracle databases and the CRM for a mobile operator.

## Independent Products

*2024 – Present. Designed, built and run alone, alongside a full-time role. Details on the [projects page](https://davvi.io/projects/).*

### OpenPlan — [openplan.am](https://openplan.am)
A 2D floor-plan CAD tool that runs in the browser, with an AI drafting assistant. Started from a tool I needed and could not find; people now use it daily.

- Wrote the CAD engine in TypeScript: wall joins, openings, room detection, snapping, automatic dimensions and undo.
- Built "Draft with Claude", an agent that reads the plan and draws on it through about 25 tools. Each change is a proposal the user accepts or discards.
- Built a PDF-to-plan import that extracts vector geometry, has the model redraw it, and cleans the result deterministically.
- Run the whole service: API, PostgreSQL, sign-in, per-user key storage, usage metering, Kubernetes deployment and Terraform-managed AWS.

*TypeScript, React, Fastify, PostgreSQL, Keycloak, Anthropic API, Kubernetes, Terraform, AWS, GitHub Actions*

### Hospes — [hospessystems.com](https://hospessystems.com)
QR menus, ordering and table service for restaurants and cafés. A guest scans a code and orders from their phone with nothing to install; the order appears on the kitchen screen.

- Designed a modular, multi-tenant Go backend: each module owns its tables, tenancy comes from membership, and every change is audited.
- Built real-time ordering over server-sent events and PostgreSQL notifications, with idempotent retries and staff screens that survive a dropped connection.
- Built the guest app with no sign-in (encrypted, short-lived sessions bound to a table's QR code) and the merchant panel in three languages.
- Run it on my Kubernetes cluster, deployed from the main branch, with error tracking, alert rules and a rehearsed database restore.

*Go, PostgreSQL, React, TypeScript, OpenAPI, Keycloak, Kubernetes (k3s), Terraform, AWS, Playwright*

### Aurelo — [aurelo.arche.am](https://aurelo.arche.am)
A self-hosted system for handing engineering work to AI agents and reviewing what they do. I use it daily to automate development across my projects.

- Agents run in Docker sandboxes with no direct network route. Every outward action (network, credentials, git push) waits for my approval.
- Wrote a security test suite in which a scripted hijacked agent attacks the real server and runner.
- Go backend generated from a single OpenAPI specification, PostgreSQL for data, jobs and live updates, React front end.
- Developed with a repeatable multi-agent process: a written plan per phase, parallel agents in separate git worktrees, a merge step, and a full quality gate before release.

*Go, PostgreSQL, React, TypeScript, OpenAPI, ConnectRPC, MCP, Docker, Kubernetes (k3s), Terraform, AWS*

## Education

**B.Sc. in Computer Science**, National University of Architecture and Construction, Yerevan, 2016
