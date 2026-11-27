# Awesome-Low-Code-Database-Backend-As-A-Service

# Awesome-Low-Code-Database-Backend-As-A-Service



Top Low Code Database Backend As A Service (Opensource) 🌟 Star if you like it! 🌟



A curated list of top low-code databases, Backend-as-a-Service (BaaS) platforms, instant REST/GraphQL API generators, headless data studios, and real-time sync engines—featuring commercial SaaS/Hosted platforms alongside their open-source equivalents.



---



## Table of Contents



- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source Equivalents & Tools](#open-source-equivalents--tools)

  - [Full-Stack Open-Source Backend-as-a-Service (BaaS)](#full-stack-open-source-backend-as-a-service-baas)

  - [Single-Binary & Lightweight Self-Hosted BaaS](#single-binary--lightweight-self-hosted-baas)

  - [Headless CMS & Low-Code Data Studios (Airtable Alternatives)](#headless-cms--low-code-data-studios-airtable-alternatives)

  - [Instant REST & GraphQL Database API Generators](#instant-rest--graphql-database-api-generators)

  - [Real-Time Sync, Local-First & Edge Database Backends](#real-time-sync-local-first--edge-database-backends)

- [Contributing](#contributing)



---



## Sector Overview & Market Dynamics

The global Backend-as-a-Service (BaaS) and low-code database backend market is estimated between **$4.7B and $27.5B** (projected to reach over $19B–$35B by the late 2020s at a CAGR of ~15–24%). The sector exhibits a bifurcated competitive structure: it is **heavily concentrated at the top** around cloud hyperscalers (notably Google Firebase and AWS Amplify) with powerful ecosystem lock-in, yet **moderately fragmented across the modern independent/open-source tier**, where platforms like Supabase, Appwrite, and Hasura capture significant developer mindshare through open SQL/GraphQL architectures, self-hosting options, and data sovereignty.

---

## SaaS/Hosted Platforms

Commercial, fully managed cloud Backend-as-a-Service (BaaS) providers, serverless application backends, and hosted low-code database platforms. Sorted in descending order by company scale (market cap / valuation / estimated revenue footprint).

| Platform | Company Scale (Valuation / Revenue) | Starting Paid Tier Price | Free Tier Limits / Free Trial | Description |
| :--- | :--- | :--- | :--- | :--- |
| **[Firebase (Google)](https://firebase.google.com)** | ~$2.1T Market Cap (Parent Alphabet / Google) | Pay-as-you-go (Blaze plan: usage rates, e.g. $0.06/100k doc reads, $0.18/100k writes) | **Spark Plan (Free forever)**: 1 GiB stored data, 50k reads/day, 20k writes/day, 20k deletes/day (Firestore); 100 concurrent connections, 1 GB storage, 10 GB download/mo (RTDB); 10 GB storage & 10 GB/mo transfer (Hosting). Standard auth free. | Google's flagship managed BaaS offering Firestore/Realtime DB, authentication, cloud functions, storage, and mobile/web SDKs. |
| **[Supabase Cloud](https://supabase.com)** | ~$10.5B Valuation (~$170M–$250M ARR, $1.1B+ raised) | $25/month per organization (Pro Plan) | **Free Plan (Free forever)**: Up to 2 active projects, 500 MB database per project, 50,000 MAUs, 1 GB file storage, 5 GB monthly egress, 500k edge function invocations/mo, 200 realtime connections (projects paused after 1 week inactivity). | Managed PostgreSQL-backed BaaS providing instant APIs, auth, edge functions, real-time subscriptions, and vector storage. |
| **[Hasura Cloud / Hasura DDN](https://hasura.io)** | $1.0B Valuation (~$28M–$40M ARR, $139M raised) | $5/active model/month (DDN Base Tier) / $1.50/GB for legacy Cloud | **DDN Free Plan (Free forever)**: 1 developer seat, unlimited models and requests, 15-min metrics/trace retention. (Legacy Cloud v2 Free: 3 projects, 2 data connectors, 3M requests/mo, 100 MB passthrough/mo). | Managed GraphQL and supergraph data delivery network providing instant, low-latency APIs with fine-grained authorization. |
| **[Convex Cloud](https://convex.dev)** | ~$128M Valuation ($110.5M raised, including $57M Series B) | $25/developer/month (Professional Plan; or Starter Pay-as-you-go with same free baseline) | **Free Plan (Free forever)**: Up to 6 developers, 40 deployments, 1M function calls/mo, 0.5 GB database storage, 1 GB file storage, 1 GB monthly database I/O, 20 GB-hours action compute, 1 GB egress. | Hosted reactive TypeScript backend platform featuring ACID transactions, real-time queries, cron jobs, and file storage. |
| **[8base](https://8base.com)** | ~$80M Valuation (~$3.1M ARR, $23M raised) | $25/month (Developer Plan) | **Free Plan (Free forever)**: 1,000 database rows, 1,000 GraphQL API calls/mo, 1,000 GraphQL subscriptions/mo, 500 MB base storage, 10 GB-min serverless execution, 5 client app users. | Commercial low-code GraphQL Backend-as-a-Service and frontend builder engineered for enterprise SaaS applications. |
| **[Appwrite Cloud](https://appwrite.io)** | Estimated ~$37M Total Funding Raised (~$7M–$10M ARR) | $25/month per organization (Pro Plan; regional Start plans from $5/mo) | **Free Plan (Free forever)**: 2 projects per org, 1 database per project, 75,000 MAUs, 2 GB storage, 5 GB bandwidth/mo, 750,000 function executions/mo (projects paused after 1 week inactivity). | Fully managed cloud version of Appwrite offering databases, authentication, storage, serverless functions, and messaging. |
| **[Directus Cloud](https://directus.io)** | Estimated ~$7.8M ARR ($7M Series A raised) | $89/month (Directus Cloud Core Plan, billed annually, or $99/mo billed monthly) | **14-day free trial** of Directus Cloud Core/Team tier with full features and managed infrastructure (no permanent free cloud tier; self-hosted community core is free up to 3 seats, 25 collections). | Hosted enterprise data platform wrapping any SQL database with an instant no-code admin studio and REST/GraphQL APIs. |
| **[Backendless](https://backendless.com)** | Estimated ~$2.9M–$3.7M ARR (Bootstrapped, no outside VC) | $15/month (Scale Variable Plan starting base) | **Free Plan (Free forever)**: Up to 5 apps, 50 API requests/min (capped at 1,000 requests/day), 20 data tables, 15,000 database records, 1 GB file storage, 10 concurrent realtime connections, 100k push notifications. | Commercial visual app development platform combining a real-time database, codeless logic, user management, and push notifications. |
| **[Nhost](https://nhost.io)** | Estimated ~$660K ARR ($3.1M Seed raised) | $25/month (Pro Plan) | **Starter Plan (Free forever)**: 1 active project per free org, 1 GB Postgres database, 1 GB file storage, 5 GB egress/mo, unlimited users (projects paused after 1 week inactivity). | Managed open-source-powered GraphQL BaaS combining PostgreSQL, Hasura, authentication, and file storage. |
| **[PocketHost (PocketBase Cloud)](https://pockethost.io)** | Bootstrapped Indie / User-Supported (<$200K ARR, $0 VC) | $9.99/instance/month ($59.99/yr or $149.99 lifetime) | **30-day money-back guarantee** (No permanent free tier; 1 GB baseline storage for inactive accounts, 10 GB pooled storage per paid instance slot; 10k requests/hr per instance). | Zero-config managed cloud hosting platform specialized for spinning up PocketBase instances in seconds. |



---



## Open-Source Equivalents & Tools



Free and open-source software (FOSS) Backend-as-a-Service platforms, single-file Go/Rust backends, Airtable-like low-code database UIs, and instant API engines.



### Full-Stack Open-Source Backend-as-a-Service (BaaS)



* **[Supabase (Open-Source Self-Hosted)](https://github.com)** - The leading open-source Firebase alternative built on PostgreSQL, PostgREST, GoTrue, Realtime, and Kong.

* **[Appwrite](https://github.com)** - Complete, self-hosted open-source BaaS platform packaged in Docker providing databases, auth, storage, functions, and realtime APIs.

* **[Convex (Open-Source Backend)](https://github.com)** - Open-source reactive database and TypeScript backend engine with end-to-end type safety and deterministic functions.

* **[Parse Platform (Parse Server)](https://github.com)** - Mature, battle-tested open-source BaaS framework for Node.js/Express supporting MongoDB and PostgreSQL.

* **[Amplication](https://github.com)** - Open-source low-code backend development tool generating production-ready Node.js/NestJS services with GraphQL, REST, Prisma, and auth.

* **[Back4App / Kinto (Mozilla)](https://github.com)** - Minimalist open-source JSON storage and synchronization service designed for offline-first web and mobile apps.



### Single-Binary & Lightweight Self-Hosted BaaS



* **[Lalabase (lalabase)](https://github.com)** - Lightweight, open-source low-code database and Backend-as-a-Service engineered for fast, self-hosted application backends.

* **[PocketBase](https://github.com)** - Ultra-popular open-source Go backend in a single executable file featuring embedded SQLite (WAL mode), real-time subscriptions, auth, and an admin dashboard.

* **[TrailBase](https://github.com)** - Blazingly fast, open-source single-executable BaaS written in Rust and SQLite offering sub-millisecond REST/realtime APIs, auth, and JS/ES6 runtime.

* **[Manifest](https://github.com)** - Micro-backend open-source BaaS where your entire database, REST API, validation, and admin panel are defined in a single YAML file.

* **[pb_hooks / PocketBase Extensions Ecosystem](https://github.com)** - Extensible Go and JavaScript JSVM runtime built into PocketBase for custom routes, cron jobs, and database triggers.



### Headless CMS & Low-Code Data Studios (Airtable Alternatives)



* **[Directus](https://github.com)** - Open-source real-time API and App dashboard wrapping any SQL database (PostgreSQL, MySQL, SQLite, MS SQL) with a rich no-code studio.

* **[NocoDB](https://github.com)** - The premier open-source Airtable alternative turning any MySQL, PostgreSQL, SQL Server, or SQLite database into a smart spreadsheet with REST APIs.

* **[Baserow](https://github.com)** - Open-source no-code database and Airtable alternative built with Django and Vue.js featuring real-time collaboration and webhooks.

* **[Teable](https://github.com)** - Next-gen, super-fast open-source PostgreSQL-based spreadsheet-database interface capable of handling millions of rows with real-time APIs.

* **[Strapi](https://github.com)** - Leading open-source headless CMS and API builder allowing developers to model content types visually and expose REST/GraphQL endpoints.

* **[Payload CMS](https://github.com)** - Code-first, Next.js-native open-source headless CMS and application framework with TypeScript schemas, auth, and Postgres/MongoDB support.



### Instant REST & GraphQL Database API Generators



* **[Hasura GraphQL Engine](https://github.com)** - Blazing-fast, open-source Haskell server giving you instant, real-time GraphQL and REST APIs over PostgreSQL and other databases.

* **[PostgREST](https://github.com)** - Standalone open-source web server written in Haskell that turns any PostgreSQL database directly into a standards-compliant RESTful API.

* **[PostGraphile](https://github.com)** - Extensible open-source tool generating a lightning-fast, customizable GraphQL API directly from your PostgreSQL schema and RLS policies.

* **[Data API Builder (Microsoft)](https://github.com)** - Cross-platform open-source engine turning Azure SQL, PostgreSQL, MySQL, and Cosmos DB into modern REST and GraphQL endpoints.

* **[DreamFactory (Open-Source Core)](https://github.com)** - Open-source REST API automation platform generating documented APIs for SQL/NoSQL databases with RBAC and Swagger docs.



### Real-Time Sync, Local-First & Edge Database Backends



* **[ElectricSQL](https://github.com)** - Open-source active-active Postgres sync engine enabling local-first, reactive web and mobile apps directly over SQLite/PGlite.

* **[Zero (Rocicorp)](https://github.com)** - Open-source general-purpose sync engine built on PostgreSQL delivering instant client-side queries and real-time sync.

* **[PowerSync (Open-Source Client & Self-Hostable Sync)](https://github.com)** - Sync engine keeping local SQLite databases in mobile/web apps automatically synchronized with backend PostgreSQL/MongoDB.

* **[SurrealDB](https://github.com)** - Scalable, distributed open-source multi-model database written in Rust functioning simultaneously as a database and real-time BaaS with client SDKs.

* **[InstantDB (Open-Source Core)](https://github.com)** - Modern open-source client-side database and real-time sync engine bringing Firebase-like ergonomics to relational queries.



---



## Contributing



Contributions are welcome! Feel free to open a Pull Request to add more open-source Backend-as-a-Service platforms, low-code databases, instant API generators, or sync engines.



1. Fork the repository.

2. Add your project under the appropriate category with a concise description.

3. Submit a Pull Request.
