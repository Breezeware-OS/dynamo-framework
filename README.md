<a id="top"></a>


<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/dark/hero.png">
    <img src="https://github.com/user-attachments/assets/6cfed87a-0e6b-4c66-837a-0cbec415a655" alt="Dynamo — The Agentic Platform for Human-Machine Collaboration" width="100%">
  </picture>
</p>

<p align="center">
  <a href="#compatibility"><img alt="Dynamo SDK 2.0.1" src="https://img.shields.io/badge/Dynamo%20SDK-2.0.1-1b3764?style=flat-square"></a>
  <a href="https://openjdk.org/projects/jdk/21/"><img alt="Java 21" src="https://img.shields.io/badge/Java-21-1b3764?style=flat-square&logo=openjdk&logoColor=white"></a>
  <a href="https://spring.io/projects/spring-boot"><img alt="Spring Boot 4.1.3" src="https://img.shields.io/badge/Spring%20Boot-4.1.3-1b3764?style=flat-square&logo=springboot&logoColor=white"></a>
  <a href="https://spring.io/projects/spring-framework"><img alt="Spring Framework 7.0" src="https://img.shields.io/badge/Spring%20Framework-7.0-1b3764?style=flat-square&logo=spring&logoColor=white"></a>
  <a href="https://spring.io/projects/spring-ai"><img alt="Spring AI 2.0.3" src="https://img.shields.io/badge/Spring%20AI-2.0.3-1b3764?style=flat-square&logo=spring&logoColor=white"></a>
  <a href="http://www.apache.org/licenses/LICENSE-2.0"><img alt="License Apache 2.0" src="https://img.shields.io/badge/License-Apache%202.0-1b3764?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://breezeware-os.github.io/dynamo-docs/"><strong>Documentation</strong></a> &nbsp;·&nbsp;
  <a href="#quick-start"><strong>Quick start</strong></a> &nbsp;·&nbsp;
  <a href="#modules"><strong>Modules</strong></a> &nbsp;·&nbsp;
  <a href="#dyna"><strong>Dyna</strong></a> &nbsp;·&nbsp;
  <a href="#architecture"><strong>Architecture</strong></a> &nbsp;·&nbsp;
  <a href="https://breezeware.com/"><strong>breezeware.com</strong></a>
</p>

<br/>

**Dynamo is an open-source, Spring-native platform for business applications that people and AI agents run together.**

Java teams get 29 production modules — identity, workflow, documents, office files, chat, video meetings, learning and credentials — on Java 21 and Spring Boot 4. On top sits **Dyna**, one agent that searches, answers and acts across every module, as the signed-in user, and only with their approval before anything changes.

<br/>

<p align="center">
  <img src="https://github.com/user-attachments/assets/e5899a20-b441-4b5b-85fd-3c3c0ea48c66<img width="2560" height="1248" alt="modules" src="https://github.com/user-attachments/assets/78a0f8f6-d351-48e1-b3a5-b7a919b7b64d" />
<img width="2560" height="1248" alt="modules" src="https://github.com/user-attachments/assets/be893c23-83c2-44a3-8904-8eabd463b85d" />
<img width="2560" height="1248" alt="modules" src="https://github.com/user-attachments/assets/8212224c-fda9-4e28-9bdb-18427f0a7362" />
<img width="2560" height="1248" alt="modules" src="https://github.com/user-attachments/assets/f7a9cd24-2dbe-4953-9a3a-059dbe352aa9" />
<img width="2560" height="1248" alt="modules" src="https://github.com/user-attachments/assets/e6914c18-0cfa-40a7-9869-7aa03573df43" />
" alt="Dyna in Dynamo Workspace: a request planned across modules and waiting for approval" width="100%">
</p>

<br/>

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>Business modules, ready</h3>
      <p>Users and organisations, BPMN workflow, live documents, spreadsheets, chat, meetings, courses and certificates. Tested, tenant-aware and exposed as REST APIs.</p>
    </td>
    <td width="33%" valign="top">
      <h3>One agent across all of them</h3>
      <p>Dyna picks the cheapest mode that answers — search, ask, act or hand off — and plans multi-step goals across modules with Embabel.</p>
    </td>
    <td width="33%" valign="top">
      <h3>Humans approve every change</h3>
      <p>Writes come back as exact proposals. Nothing is sent, booked or updated until the user approves what they see.</p>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>Governed by design</h3>
      <p>Identity from the session, never the model. Row-level tenant isolation, OPA on every tool call, an audit row and a trace for every action.</p>
    </td>
    <td width="33%" valign="top">
      <h3>Your models, your rules</h3>
      <p>Claude or Gemma on Amazon Bedrock, or Gemma fully local — chosen per task and per tenant, for cost and data residency.</p>
    </td>
    <td width="33%" valign="top">
      <h3>Open and standard</h3>
      <p>Apache 2.0 on plain Spring, in your own AWS or Azure account. BPMN, DMN, MCP, Open Badges 3.0, CLR 2.0 and IMS Common Cartridge.</p>
    </td>
  </tr>
</table>

<br/>

## Quick start

Import the BOM, then add only the modules you need. Versions stay aligned.

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>net.breezeware.dynamo</groupId>
      <artifactId>dynamo-sdk-lib-bom</artifactId>
      <version>2.0.1</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>net.breezeware.dynamo</groupId>
    <artifactId>dynamo-auth</artifactId>
  </dependency>
  <dependency>
    <groupId>net.breezeware.dynamo</groupId>
    <artifactId>dynamo-workflow</artifactId>
  </dependency>
</dependencies>
```

**Requires** Java 21, Spring Boot 4.1.3 and Maven 3.9 or later. PostgreSQL for modules with tables, with pgvector for `dynamo-ai`.

<details>
<summary><strong>Wiring notes</strong> — database, security and module layout</summary>

<br/>

| Topic | What to do |
|---|---|
| **Module layout** | Modules with a REST layer ship a `-svc` artifact (entities and services) and a `-bff` artifact (controllers). Add `-bff` to expose the endpoints, or only `-svc` to call the services from your own controllers. |
| **Database** | Modules that need tables ship SQL in their `docs/` folder. Copy it into your Flyway migrations. |
| **Security** | Restrict admin paths such as `/api/lms/admin/**` and `/api/credentials/admin/**`. Leave `/api/credentials/public/**` and the LMS Stripe webhook open. |
| **Configuration** | Each module documents its properties in the [documentation](https://breezeware-os.github.io/dynamo-docs/). |

**Build from source**

```bash
git clone https://github.com/Breezeware-OS/dynamo-framework.git
cd dynamo-framework
mvn clean install
```

</details>

<p align="right"><a href="#top">Back to top</a></p>

## Modules

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/dark/modules.png">
    <img src="https://github.com/user-attachments/assets/a425a2c2-efd0-4b5b-b2fe-82944aca60c4" alt="Dynamo modules: 29 modules in six groups" width="100%">
  </picture>
</p>

Every module is published under `net.breezeware.dynamo` and versioned through `dynamo-sdk-lib-bom`. Expand a group for details, or read the complete feature list with endpoints in **[docs/FEATURES.md](docs/FEATURES.md)**.

<details>
<summary><strong>Foundation</strong> — security, audit, CRUD, logging and testing</summary>

<br/>

| Module | Capabilities |
|---|---|
| `dynamo-auth` | JWT security layer with CORS and HTTP configuration. FusionAuth, Azure Active Directory (Microsoft Graph) and Cognito behind common interfaces. Password reset. |
| `dynamo-audit` | `@Auditable` records who changed what, and when, through an aspect and a stored change trail. |
| `dynamo-generics-crud` | Generic controller and service for any entity: list, get, create, update, delete, bulk operations and QueryDSL filtering. |
| `dynamo-logging` | Method entry and exit logging, request and user context in the MDC for correlation IDs, central Log4j2 configuration. |
| `dynamo-utils` | Exception model with a global handler, `@ValidUuid`, string, date and regex helpers, and the `ObjectStorageService` abstraction. |
| `dynamo-test` | Playwright, Cucumber and Allure foundation for BDD and UI tests. |
| `dynamo-iac` | Reusable service construct for CDK-style deployments. |
| `dynamo-sdk-lib-bom` | Bill of materials that keeps every module version aligned. |

</details>

<details>
<summary><strong>Cloud and I/O</strong> — AWS, Azure, files, batch and messaging</summary>

<br/>

| Module | Capabilities |
|---|---|
| `dynamo-aws` | S3 with presigned URLs, SES templated email with SMTP fallback, SNS push and SMS, DynamoDB entity manager. |
| `dynamo-azure` | Blob Storage behind `ObjectStorageService`, and templated email through Azure Communication Services. |
| `dynamo-artifacts` | A complete file manager on S3: folders, rename and move, trash with retention, starring, sharing by user or link, storage usage. |
| `dynamo-batch` | Spring Batch 6 builders for jobs, steps, readers, writers and listeners. |
| `dynamo-rabbitmq` | Asynchronous messaging between services. |
| `dynamo-csv` | CSV read and write with OpenCSV and custom mapping. |
| `dynamo-image` | Image compression and resizing. |

</details>

<details>
<summary><strong>Rules and workflow</strong> — BPMN processes and DMN decisions</summary>

<br/>

| Module | Capabilities |
|---|---|
| `dynamo-workflow` | Operaton 2.2 (Camunda 7 fork) orchestration: processes, user tasks and forms, processes linked to domain entities, start on Spring events, opt-in Cockpit, Tasklist and Admin. |
| `dynamo-drools` | Drools rules engine with DMN decision tables. |

</details>

<details>
<summary><strong>Collaboration</strong> — people, notifications, chat, meetings and calendar</summary>

<br/>

| Module | Capabilities |
|---|---|
| `dynamo-user-management` | Users, roles, groups and organisations on Cognito and Entra ID: invitations, sign-up, suspend and activate, search, bulk lookup, profile photos. |
| `dynamo-notification` | In-app notifications, Firebase push with device registration, and email through the AWS or Azure modules. |
| `dynamo-chat` | Messaging on AWS Chime and Socket.IO: 1:1 and group channels, member roles, attachments, reactions, read receipts, stars, pins, mentions and search. |
| `dynamo-meeting` | Video meetings on Chime: instant and scheduled sessions, lobby and guest links, recording, live transcription, speaker insights, action items, AI summaries, analytics, and BPMN reminders and reports. |
| `dynamo-calendar` | Sessions, schedules and participants with roles and statuses. |

</details>

<details>
<summary><strong>Content</strong> — documents, office files, forms and blogs</summary>

<br/>

| Module | Capabilities |
|---|---|
| `dynamo-docs` | Documents and collections with publish, archive and trash, live collaboration rooms, revisions and restore, threaded comments with mentions, and a drive-wide search index. |
| `dynamo-poi` | Office files on Apache POI. **Sheets:** workbooks, cells, columns, filter, sort, search and grid editing. **Slides:** decks, reorder and duplicate, images, .pptx import. **Words:** documents with attachments. |
| `dynamo-form-builder` | Forms with draft, publish and version history, email invitations, responses and submissions, and Google Forms import. |
| `dynamo-blogs` | Authoring with statuses and tags, public reading, likes and comments. |

</details>

<details>
<summary><strong>Learning and AI</strong> — courses, credentials and RAG</summary>

<br/>

| Module | Capabilities |
|---|---|
| `dynamo-lms` | Course builder, catalog and search, enrolment and progress, server-graded quizzes, notes, Q&A, reviews, assignments, video on S3 and CloudFront, analytics, IMS Common Cartridge import, paid courses with Stripe, coupons, cart and wishlist. |
| `dynamo-credentials` | Open Badges 3.0 signed credentials, CASE 1.1 skill frameworks, CLR 2.0 learner records, automatic awards on course completion, printable certificates with QR codes. |
| `dynamo-ai` | Chat assistant and RAG on Spring AI 2.0: models with knowledge artifacts, embeddings on PGVector, test conversations, and OpenAI and Bedrock providers. |

</details>

<p align="right"><a href="#top">Back to top</a></p>

<a id="dyna"></a>

## Dyna — one agent across every module

Dyna (Dynamo Ask) is a single search-and-ask entry point for every Dynamo application. A small router picks the mode before any agent runs, so most requests never pay for planning.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/dark/dyna-flow.png">
    <img src="https://github.com/user-attachments/assets/49c4c424-3755-450b-bfb2-eb16dbcc84ba" alt="Dyna request flow: the intent router chooses Search, Ask, Act or Handoff" width="100%">
  </picture>
</p>

| Mode | Example | What runs | Target |
|---|---|---|---|
| **Search** | "Q3 budget sheet" | Hybrid pgvector and full-text search, filtered by the user's access. No model call. | Under 400 ms |
| **Ask** | "What did we agree on SLAs?" | Retrieve, rerank and answer with citations. One read-only tool loop for live data. | 2–6 s, streamed |
| **Act** | "Summarise this iteration's blockers and email the team" | Embabel GOAP plans across agents. Every write returns as `NeedsApproval`. | Async, progress over SSE |
| **Handoff** | Low confidence or out of scope | Points to the right screen or person. Raw errors never reach the user. | Instant |

<details>
<summary><strong>Design principles</strong></summary>

<br/>

| Principle | What it means |
|---|---|
| **Route first, plan last** | A small model picks the mode. Only Act reaches the planner, in closed mode, choosing from registered goals. |
| **Identity is never a tool argument** | The authenticated principal flows through `ToolContext`. A prompt injection cannot ask for another user's data. |
| **Propose, don't execute** | Task updates, leave requests, emails and calendar invites return as proposals and run only after approval. |
| **Approvals show the exact change** | The approval card shows the full email, the exact fields or the dates — never a summary. |
| **Three walls for tenant isolation** | Postgres row-level security, ACL-filtered vector search, and an audience-bound token for every downstream call. |
| **One model gateway** | Agents ask for a role, not a model. Policy picks the provider per task, tenant and provider health. |
| **Durable plans** | The plan is checkpointed after every action, so a goal resumes after an approval or a crash. |
| **Measured, not assumed** | Golden-set evals in CI and on sampled live traffic, for every role-to-model pair. |

</details>

<details>
<summary><strong>Model choice per tenant</strong></summary>

<br/>

| Role | Default | Fully local option |
|---|---|---|
| Router, extractor, summariser | Gemma 4 26B-A4B | Same model, local |
| Planner, answerer | Claude Sonnet on Bedrock | Gemma 4 31B, after evals pass |
| Embeddings | Titan Text v2 | EmbeddingGemma |
| Rerank and guard | Cohere Rerank, Bedrock Guardrails | Local cross-encoder, prompt-based guard |

A tenant whose data must stay on its own infrastructure runs every role locally.

</details>

<details>
<summary><strong>Security references and roadmap</strong></summary>

<br/>

Dyna's controls map to the **OWASP Top 10 for Agentic Applications**, the **MCP authorization specification**, and the capability set of managed agent platforms such as AWS AgentCore: tool gateway, policy outside the model, delegated identity, memory provenance, human control, observability and evaluations.

Dyna is in active development and rolls out in four phases.

| Phase | Scope |
|---|---|
| **1 · Search and Ask** | Omni bar, router, model gateway, ingestion with ACL filters, RAG with citations, token exchange, tracing, first eval set |
| **2 · Act on modules** | Embabel in closed mode, Dynamo MCP server, approval inbox, OPA rules, plan checkpoints, budgets and kill switch |
| **3 · Outside the walls** | Google Workspace over MCP with a token vault, MCP allow-list and pinning, sandboxed browser, analytics agent |
| **4 · Open platform** | Dyna exposed over MCP, per-tenant goal packs, open-mode planning behind evals |

</details>

<p align="right"><a href="#top">Back to top</a></p>

## Architecture

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/dark/dynamo-architecture.png">
    <img src="https://github.com/user-attachments/assets/1d567403-4b54-47c5-b0e4-4d98325f5086" alt="Dynamo architecture: experience, Dyna, modules, platform, data and cloud" width="100%">
  </picture>
</p>


Each layer depends only on the one below it. Applications call module APIs directly or through Dyna. Dyna calls modules on behalf of the user with audience-bound tokens, so every module still enforces its own permissions.

<p align="right"><a href="#top">Back to top</a></p>

## Why Dynamo

Teams adopting AI face the same choice. Agent frameworks give you a model loop but none of the business system around it. Low-code platforms give you screens but hold your data and logic. Building it all yourself on Spring takes months before the first customer feature.

Dynamo is the third way: **a complete, open business platform on the stack Java teams already run, with the agent layer designed in rather than bolted on.**

| | Dynamo | Build on Spring yourself | Low-code platform | Agent framework only |
|---|:---:|:---:|:---:|:---:|
| Business modules ready to use | **Yes** | You build them | Vendor-defined | No |
| Agent that works across every module | **Yes** | You build it | Limited | Without the modules |
| Agent acts as the user, with approvals | **Built in** | You build it | Varies | You build it |
| Your code, your cloud, open source | **Yes** | Yes | No | Usually |
| Native to Java 21 and Spring Boot 4 | **Yes** | Yes | No | Rarely |

**Built for** product teams on Java and Spring, regulated industries that need audit trails, tenant isolation and data residency, and services teams shipping many customer applications on one tested base.

<p align="right"><a href="#top">Back to top</a></p>

## Open standards

| Area | Standards |
|---|---|
| Workflow and decisions | BPMN 2.0 (Operaton), DMN (Drools) |
| Identity and security | OAuth 2.0, OIDC with PKCE, JWT, token exchange (RFC 8693 pattern) |
| AI and agents | Model Context Protocol, OpenTelemetry GenAI conventions |
| Credentials | Open Badges 3.0 (W3C Verifiable Credentials), CLR 2.0, CASE 1.1 |
| Learning content | IMS Common Cartridge 1.1–1.3, QTI |
| Documents | Office Open XML (.xlsx, .pptx, .docx), CommonMark |

## Compatibility

| Dynamo SDK | Parent | Java | Spring Boot | Spring Framework | Spring AI | Spring Batch | Operaton |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **2.0.1** | 3.1.0 | 21 | 4.1.3 | 7.0 | 2.0.3 | 6 | 2.2.2 |

Dyna additionally uses Embabel 1.5.

## Built on Dynamo

Dynamo is the foundation of Breezeware's own products: **Propel** (learning, on `dynamo-lms` and `dynamo-credentials`), **Chorus Careflow** (healthcare care management), **CadenceCAM** (asset management) and **CatalystCXP** (customer experience).

## Release highlights

| Version | Highlights |
|---|---|
| **2.0.x** | Platform upgrade to Java 21, Spring Boot 4.1.3, Spring Framework 7, Spring AI 2.0 and Operaton 2.2. |
| 1.76.0 | Chat channels with a meeting purpose, kept out of lists and counts. |
| 1.75.0 | LMS cart, whole-cart coupons and wishlist. |
| 1.74.0 | Paid courses with Stripe Checkout, coupons and refunds; author-only course mode; pin for everyone or for me in chat. |

Check each module's `docs/` folder or README before upgrading.

## Contributing, support and license

Issues and pull requests are welcome; please open an issue to discuss significant changes first. For business enquiries, technical briefings or support, contact [support@breezeware.net](mailto:support@breezeware.net). Dynamo is open source under the [Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0).

<br/>

<p align="center">
  <a href="https://breezeware.com/">breezeware.com</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/company/breezeware/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://youtu.be/Gi6kUB-gNXE">Demo video</a>
</p>

<p align="center"><sub>Copyright 2026 Breezeware ❤️ · Atlanta, Georgia</sub></p>
<img width="2560" height="880" alt="hero" src="https://github.com/user-attachments/assets/ca5f588b-4042-4967-8cfc-d657e68c0629" />
<img width="2560" height="880" alt="hero" src="https://github.com/user-attachments/assets/982a9f8e-27dd-4817-92b3-6707db8505e2" />
