---
layout: default
title: Resume
permalink: /
redirect_from: /resume/
---

<div class="resume" markdown="1">

**Principal Software Architect** · Seattle, WA · [LinkedIn](https://linkedin.com/in/jaysonboyer/) · [GitHub](https://github.com/jaysonboyer)

## Summary

Principal software architect with 20+ years building consumer-scale platforms and
marketplaces, and 15+ years designing and operating large-scale distributed
systems, 10+ of them cloud-native. Recent work is production AI: a customer-facing
agent workflow and the MCP (Model Context Protocol) server behind it, a context management system for coding
agents that took developers from one feature at a time to about 3–4 in parallel,
an adversarial eval harness that tuned that context system, and cost
instrumentation for agent runs. Alongside it, frontend architecture and
performance on large React sites, federated GraphQL design, and load testing
and capacity tuning that carried a platform through 17× normal traffic.

## Technical Skills

**Languages:** Java, TypeScript/JavaScript, Python, Scala, C#, GraphQL, SQL

**AI & Agents:** Anthropic Claude API, Claude Code and Claude Agent SDK, OpenAI
API, Google ADK (Agent Development Kit), LangChain/LangGraph, CrewAI, MCP server development, RAG and
hybrid retrieval, prompt and context engineering, adversarial eval harnesses,
agent tracing and cost instrumentation, agent guardrails and prompt-injection
defense, OpenCode

**Backend & API:** Node.js, NestJS, Express, Apollo Federation, REST, domain-driven
design, onion architecture, Prisma, TypeORM, Spring MVC, Spring Boot,
.NET, BullMQ/Kue

**Frontend:** React, Next.js (SSR), React Native, React Router loaders and actions,
Web Components (LitElement/lit-html), Apollo Client, MobX, Radix, GraphQL Codegen,
micro-frontends (Feature Hub), AngularJS, WCAG accessibility

**Build & Delivery:** Webpack (including custom plugins), Rollup/tsup (ESM and
CommonJS), code splitting (next/dynamic, React.lazy), Module Federation, bundle
analysis, React Profiler

**Data & Search:** Postgres, MongoDB, Redis, Typesense, MySQL, Oracle PL/SQL,
BigQuery, Looker, Airflow, Kafka, Spark, Hadoop, ArcadeDB (graph + vector)

**Infrastructure:** Kubernetes on GKE, Helm, Docker Compose, GitHub Actions,
Cloudflare, GCP, AWS (S3, EC2, IAM), Azure, JMeter

**Observability & Operations:** OpenTelemetry, Datadog, New Relic, Sentry, Splunk,
Google Cloud Logging, Opsgenie on-call, runbooks, postmortems

**Identity & Security:** Auth0/Okta, OAuth 2.0, JWT, OIDC, OWASP, SOC 2 remediation,
HIPAA/PHI handling

**Experimentation & Analytics:** GrowthBook, CloudBees Feature Management, Google
Analytics, Google Ad Manager, Conductor, SEO split testing

**Testing:** Jest, JUnit, Cypress, Playwright, Selenium, Cucumber

## Personal Projects

### [Werkmeister](https://werkmeister.io/) — open-source project, July 2026–present

- Built an orchestrator that lets one developer run many tickets at once with
  AI coding agents. Each ticket gets an isolated workspace with its own git worktree, Docker
  Compose services, and routing. It is a personal, ground-up rewrite, made
  since leaving HG Insights, of the developer sandbox and context system built
  there (below). Engineers at HG Insights use the earlier version.
- Gave each kind of work its own staged workflow (a bug goes through reproduce,
  fix, deploy, and verify). Agents work on their own and stop only where a
  person has to decide, and a fresh subagent reviews each diff before that
  stop. Used it to run up to 8 features at once.
- Built the guardrails that let agents run unattended: a generated deny list
  that blocks shared infrastructure, other workspaces, outward-facing actions,
  and the git options that can run arbitrary commands, plus a hook that sends
  every pull request through a CI gate. The rules are tested against Claude
  Code's actual permission checker.
- Defended against prompt injection where agents read third-party text: ticket
  and pull-request content is marked as untrusted data, and the session runs
  with no permission to act on it. A planted "run this command" payload was
  refused.
- Measured the agent work: tokens and cost per run by model, cycle and lead
  time with waiting broken down by cause, and the first-time pass rate at the
  CI gate. A scheduler starts and stops agent sessions to
  fit the machine's memory and CPU, and never stops one a person is working in.
- Shipped it as a TypeScript monorepo (CLI, core library, dashboard, MCP
  server, VS Code extension, Claude Code plugin) published to npm with
  Changesets and OIDC trusted publishing.
  It drives Claude Code, OpenAI's Codex CLI, OpenCode, and any agent tool
  that speaks MCP.

### Local knowledge base and agent team for methodology coaching (2026)

- Built a fully local RAG knowledge base over ArcadeDB on Apple Silicon: a
  graph schema of 11 vertex types and 6 edge types over methodology books, hybrid retrieval (HNSW
  vectors plus BM25 fused with Reciprocal Rank Fusion), and citations back
  to page and section.
- Served it to a 4-agent LangGraph team over an MCP server with all inference
  local (Llama 3.3 70B, Qwen, bge-m3). Instrumented it with OpenTelemetry and
  put a human review gate between extraction stages.

## Professional Experience

### TrustRadius (acquired by HG Insights) — Principal Engineer

September 2023 – July 2026 · Remote · Reported to the CTO

*TrustRadius is a B2B software review and buyer research platform. HG Insights
acquired it partway through this role.*

#### AI strategy and agents

- Led Product Engineering's AI strategy. Co-built a customer-facing two-agent workflow on the
  TrustRadius review site, in Python on Google ADK, with the team that owned
  the agents: designed their tool surface (the MCP server below) and wrote part
  of the agent code. One agent summarized the most relevant verified reviews
  and a second formatted and presented them in real time, with pricing benchmarks, feature analysis, and
  reviewer takeaways.
- Wrote the MCP server in NestJS/TypeScript that exposed platform data and tools
  to those agents as a versioned, independently deployable service.
- Built against the Claude and OpenAI model APIs directly, and with Google ADK,
  LangChain/LangGraph, and CrewAI for multi-step orchestration; used Claude Code
  and the Claude Agent SDK for internal automation.
- Designed retrieval and grounding on Typesense over the review corpus, one index
  serving both the product search and the AI workflows.
- Wrote the prompts for and managed automated code-review agents, which
  reviewed every change for security, maintainability, and correctness.

#### Developer experience

- Engineered the developer sandbox, a tool for running several feature
  environments side by side on templated Docker Compose, with a hybrid
  local/remote topology. It started in Python and later became a TypeScript
  CLI. Environment setup fell from 2–3 days to about 30 minutes, local
  footprint from about 10 containers to 1–3, and new engineers reached a first
  contribution 5× faster.
- Packaged the sandbox with agent skills, reusable instruction sets that
  connected coding agents to Jira, GitHub, and Slack.
- Partnered with Sales, Marketing, Support, and Research Ops to map their
  workflows, and trained non-engineering users on the AI tools delivered.

#### Context engineering for coding agents

- Built a context management system for development teams working with AI
  coding agents, on top of that sandbox. It extracted acceptance criteria from
  each Jira ticket and created an isolated, disposable workspace per ticket
  from declarative config: git worktrees, agent instructions, skills and
  subagents, MCP server wiring, and Docker Compose services.
- Designed phase-gated workflows with human checkpoints: a read-only research
  phase with no permission to edit source, findings persisted as durable notes,
  and open questions resolved before implementation begins.
- Ran the context system as a multi-agent workflow: a lead agent delegated to subagents
  per phase (research, implement, test, review), each with its own tool
  allowlist. Developers went from one feature at a time to about 3–4 in parallel.
- Within the context system, designed the just-in-time layer that decides which coding standards an
  agent is handed and when, gated on workflow phase, code domain, the services
  in the workspace, and per-subagent tool allowlists. Agents carried a short
  routing table and loaded a standard's full text only on a match. In trials, gating at
  phase entry loaded the right standard 15 times out of 15, where leaving the
  model to decide loaded it 0 times out of 16. With the right context loaded, a
  small, cheap model (Claude Haiku 4.5) applied all nine standards under test; without
  it, none.
- Built the durable notes ledger that served as agent memory across sessions:
  typed notes (finding, decision, attempt, handoff), each open until it was
  superseded or promoted, re-injected at the start of every session, including
  after the context window was compacted. Recurring decisions were promoted
  into versioned team standards, with a person deciding which.

#### Agent evaluation and production operations

- Built an adversarial eval harness for the context system above: hand-authored regression
  cases with pre-declared pass/fail markers, control runs that threw out any
  case the model already passed without the change, and ground truth read from disk state (SHA-256 diffs,
  behavioral code markers) instead of the model's own report. Used it to A/B
  prompt and context changes before shipping: on one two-part fix it showed
  that one half alone moved three failing cases to passing, so the other half
  was dropped.
- Instrumented agent workflows with tracing and structured logging, and built
  the logging library that held every service to one logging standard.
- Built an operations dashboard for agent runs: token use and inference cost
  per session, project, and model, with tool-error rates and failure timelines.
- Rolled agents out behind feature flags with staged exposure and kill switches;
  applied least-privilege credentials and tool scopes with audit logging of agent
  actions.

#### Platform resilience and scalability

- Led JMeter load testing of the highest-traffic page types, against a target of 4× normal traffic,
  to harden the platform for thundering-herd spikes of bot traffic that followed
  mass email campaigns. After tuning Helm autoscaling, MongoDB indexes, Redis
  caching, edge caching, and circuit breakers, the platform went on to absorb
  spikes of 17× normal traffic. The MongoDB work alone raised MongoDB's request
  capacity 10×.
- Cut the worst page type, Product Comparison, from about 10s to under 4s
  average load: the combined result of the Next.js migration and of tuning the
  Postgres and MongoDB queries behind the GraphQL subgraphs.
- Introduced Typesense as the search layer, moving query pressure off MongoDB;
  ran Airflow for ETL including the Typesense index builds.

#### Architecture and GraphQL

- Owned the decomposition plan for the legacy monolith into services federated
  behind one graph: personally extracted the Interview, Awards, and Vendor
  services, built the federated interfaces for the Product, Category, and User
  services that other engineers extracted in parallel, and set the patterns
  they followed. Migrated 4 of the 6
  highest-traffic page types onto the federated graph.
- Refactored every extracted service into a strict onion architecture, with REST
  and GraphQL as siblings over one service layer and one Redis cache; kept REST
  versioned and backward compatible throughout the migration.
- Instrumented the graph with OpenTelemetry so cross-subgraph latency could be
  attributed to the service that caused it.
- Owned both the UI of the Next.js buyer site and the GraphQL layer beneath it.
  The UI, built on a
  Radix-based component library, assembled each page query from fragments
  colocated with its React components and typed with GraphQL Codegen. Wrote
  the first Product and Category APIs on Prisma over Postgres; the team later
  moved to TypeORM for hand-tuned SQL.
- Authored architecture decision records (ADRs) for Apollo Federation, JMeter load testing, Web Components for
  micro-frontends, and experimentation strategy.

#### Frontend architecture, web performance, and AI visibility

- Led the migration of the buyer site off a six-year-old stack of Pug templates
  on Node.js/Express, with a partial React migration left unfinished, onto Next.js
  with SSR. Owned the architecture, the migration plan, and the rollout across a
  team of 10–15 engineers.
- Led the web performance strategy that eliminated "Poor" mobile Core Web Vitals
  scores (50% to 0%) and raised "Good" scores from 0% to 20%, measured in Chrome UX Report (CrUX) field data from real
  users. New features shipped dark behind feature flags and were checked in
  WebPageTest before the flag was turned on.
- Got there by cutting what the browser had to load and run: wrote a custom
  Webpack plugin to find dead code, split bundles with next/dynamic and
  React.lazy after trying Module Federation and dropping it when Vercel ended
  support, and fixed SSR hydration mismatches and redundant renders found with
  React Profiler.
- Packaged shared library code with Rollup and tsup as ESM and CommonJS builds.
- Built the AI-visibility pipeline end to end. It measured how often AI answer
  engines crawled and cited the site, in support of answer-engine and
  generative-engine optimization (AEO/GEO), by combining Cloudflare crawler logs
  with citation and mention data from Conductor, an SEO platform, in BigQuery
  and Looker.
- Built the custom metrics and the Google Analytics and BigQuery integrations behind
  GrowthBook's experiment analytics.
- Expanded the experimentation program to SEO split testing with GrowthBook.
- Interviewed content, moderation, and user-generated-content teams to map
  their workflows, and joined jobs-to-be-done interviews with software buyers.
  That discovery produced improved moderation tooling, hybrid search
  over reviews, and AI workflows that draft blog outlines.

#### Identity, reliability, and governance

- Contributed to the migration off home-grown auth onto Auth0 for OAuth 2.0/JWT across
  four applications and two subdomains with no disruption to signed-in users;
  integrated LinkedIn as an OIDC identity provider.
- Served in the Opsgenie on-call rotation; built outage runbooks; took turns
  running weekly postmortems with a root cause analysis required from the primary
  on-call; followed fixes with logging and an alert that fires if the issue recurs.
- Introduced merge-blocking CI gates (SonarQube, security scans, unit tests, lint
  and format checks, end-to-end suites), keeping a manual test step only where a
  test couldn't be automated.
- Ramped new features, pages, and data sources to production by percentage with
  GrowthBook wherever load was uncertain, and taught developers to use flags as
  kill switches and percentage ramps to shrink the blast radius of production
  issues.
- Reviewed the Kue-to-BullMQ job-queue migration that a SOC 2 obligation
  required, and helped remediate SOC 2 and penetration-test findings.
- Facilitated monthly architecture forums, weekly domain-driven design sessions,
  weekly innersource check-ins on the shared UI library, and group code-review sessions.

### b.well Connected Health — Principal Engineer / Principal Architect

January 2021 – September 2023 · Seattle, WA · Reported to the VP of Platform Engineering

*Consumer digital health apps for health systems, payers, and employers, built
on FHIR data standards, under HIPAA.*

- Co-architected an embeddable architecture that let b.well ship its products
  into third-party web portals and into iOS and Android host apps from a single
  codebase: Web Components that plug into partner portals and into web shells
  inside mobile apps, with a React Native layer for the host apps. Composed the
  same components into standalone applications as micro-frontends with Feature
  Hub.
- Served as UI lead architect for the b.well experience embedded in the Walgreens mobile
  app. When the first release shipped with bundle bloat caught only in
  production, the team added build-system checks so it could not recur.
- Packaged the shared UI and micro-frontend libraries with Rollup and tsup as ESM
  and CommonJS builds, composed at runtime through Feature Hub.
- Ran Apollo Client as the UI's normalized cache, with per-type freshness and
  eviction policies for the types the defaults handled badly.
- Secured embedded surfaces with OAuth 2.0 and encrypted JWTs under HIPAA and PHI
  handling constraints.
- Owned the foundational frontend and API decisions that became b.well's UI
  patterns: the component library, the micro-frontend libraries, feature flagging
  on CloudBees, and the GraphQL surface for the configuration API.
- Directed GraphQL/Apollo Federation strategy and domain-driven design for
  configuration services; authored the ADRs; routed micro-frontends with React
  Router loaders and actions and typed the UI with GraphQL Codegen.
- Integrated MedStar's b.well portal with Epic scheduling over Epic's Open
  Scheduling HL7 v2 API: ran the investigation, wrote the spec, and owned the
  mapping between Epic's scheduling data and b.well's model.
- Consumed FHIR R4 resources for interoperability with health systems,
  EHRs, and partner platforms; contributed to b.well's open-source FHIR server
  (Node.js, MongoDB), making its GraphQL API an Apollo Federation subgraph, a change
  still in its main branch three years on.
- Founded the UI component library and innersource program with weekly
  check-ins; led WCAG accessibility across every client surface.
- Introduced unit-test automation and GitHub Actions CI/CD, including custom
  reusable actions, enabling trunk-based development; built a structured logging
  library enforcing standards across services.
- Led the user engagement experimentation program measuring retention and feature
  effectiveness.
- Worked under weekly postmortems, HIPAA, SOC 2, and contractual SLAs to health
  systems, payers, and employers.

### Orion Advisor Tech — Software Architect

April 2020 – January 2021 · Seattle, WA

- Built and maintained Eclipse, Orion's portfolio rebalancing and trading platform
  for financial advisors: an AngularJS frontend over WebSockets, a C#/.NET backend
  on Azure, and a Node.js/Express business-rules application.
- Helped direct the offshore team building the rules layer behind rebalancing,
  trade execution, tax-loss harvesting, and model assignment.
- Established the quality and testing strategy for the .NET application: static
  analysis, unit, integration, and UI automation.
- Advocated test-first development through pairing; introduced
  documentation-as-code with Cucumber.

### Expedia — Software Engineer → Senior Software Engineer

March 2010 – April 2020 · Bellevue, WA

- Re-architected the Hotel Search frontend, cutting render time from 14.5s to 3s.
- On the lodging shopping team, ran segment-based A/B experiments (leisure versus
  business travelers, prior-trip spend) measured on room nights booked and total
  spend.
- Worked on the pilot team that first put Expedia's "test-and-learn" program
  into practice; once scaled company-wide, the program as a whole lifted
  bookings 3% and revenue 20–30%.
- Contributed significant code to both Java backends for lodging shopping:
  ExpediaWeb on Spring MVC and the Spring Boot backend serving the React PWA.
- Built ad units for Media Solutions, Expedia's advertising platform, as
  self-contained Web Components (LitElement)
  integrated with Google Ad Manager across high-traffic pages, measuring their
  effect on above-the-fold render and guarding against malicious ad content.
- Developed the ad-metrics pipeline in Spark, Scala, and Hadoop on AWS over a
  Kafka ingestion stream landed in S3, including the EC2, IAM, and S3 setup it
  ran on.
- Contributed to the frontend redesign into a PWA on React, MobX, and TypeScript,
  including fixes for SSR hydration and serialization mismatches. Worked under
  automated bundle-size budgets that forced a split once a bundle hit its
  threshold.
- Co-led an internal developer education program teaching structured web
  development to about 20 interns and junior engineers.
- Drove automated testing practices (unit, BDD, UI); brought WCAG and OWASP
  practices into development and review; served in the Opsgenie on-call rotation
  using Splunk for triage.

### Earlier experience

- **Jay Bird LLC**, Founder & Principal Consultant (2011–2017, alongside
  Expedia): built and hosted Drupal/LAMP websites for small businesses.
- **LRN**, Senior Software Engineer (2007–2010): enterprise ethics and
  compliance applications for Fortune 500 customers.
- **REBT (Real Estate Business Technologies)**, Software Engineer (2005–2007):
  full-stack web applications for real estate and financial services
  clients, with the business logic in Oracle PL/SQL.
- **Nordstrom.com**, Software Engineer (2003–2004): inventory and fulfillment
  for the online store.
- **The Cobalt Group**, Software Engineer (1998–2003): dealer-facing web
  applications for automakers and dealerships across North America.

## Education

**University of Nebraska at Omaha** — Bachelor of Science

**IDEO U**, All-Access Pass — *Bringing AI to the Design Thinking Process* (in progress)

</div>
