# Awesome Low-Code Database & Backend-as-a-Service (BaaS) 🚀

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Low-Code Database & Backend-as-a-Service Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Low-Code-Database-Backend-As-A-Service/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Low-Code-Database-Backend-As-A-Service?style=social" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Low-Code-Database-Backend-As-A-Service/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Low-Code-Database-Backend-As-A-Service?style=social" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

<p align="center">
  <strong>Curated collection of top low-code databases, self-hosted Backend-as-a-Service (BaaS) engines, instant REST &amp; GraphQL API generators, headless data studios, and real-time sync platforms. 🌟 Star if you like it! 🌟</strong>
</p>

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS & Hosted Cloud Platforms](#️-saas--hosted-cloud-platforms)
- [🔓 Open-Source Equivalents & Tools](#-open-source-equivalents--tools)
  - [🚀 Full-Stack Open-Source Backend-as-a-Service (BaaS)](#-full-stack-open-source-backend-as-a-service-baas)
  - [⚡ Single-Binary & Lightweight Self-Hosted BaaS](#-single-binary--lightweight-self-hosted-baas)
  - [📊 Headless CMS & Low-Code Data Studios (Airtable Alternatives)](#-headless-cms--low-code-data-studios-airtable-alternatives)
  - [🔌 Instant REST & GraphQL Database API Generators](#-instant-rest--graphql-database-api-generators)
  - [🔄 Real-Time Sync, Local-First & Edge Database Backends](#-real-time-sync-local-first--edge-database-backends)
  - [🛠️ Low-Code Internal Tool & App Builders](#️-low-code-internal-tool--app-builders)
- [🤝 Contributing](#-contributing)
- [⭐ Star History](#-star-history)
- [☕ Support & Sponsorship](#-support--sponsorship)

---

## 📊 Sector Overview & Market Dynamics

The global Backend-as-a-Service (BaaS) and low-code database backend market is estimated between **$4.7B and $27.5B** (projected to reach over $19B–$35B by the late 2020s at a CAGR of ~15–24%). The sector exhibits a bifurcated competitive structure: it is **heavily concentrated at the top** around cloud hyperscalers (notably Google Firebase and AWS Amplify) with powerful ecosystem lock-in, yet **moderately fragmented across the modern independent/open-source tier**, where platforms like Supabase, Appwrite, and Hasura capture significant developer mindshare through open SQL/GraphQL architectures, self-hosting options, and data sovereignty.

---

## ☁️ SaaS & Hosted Cloud Platforms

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

## 🔓 Open-Source Equivalents & Tools

Free and open-source software (FOSS) Backend-as-a-Service platforms, single-file Go/Rust backends, Airtable-like low-code database UIs, and instant API engines. Repositories in each category are sorted in **descending order by GitHub Stars_Count**. Each repo is equipped with a direct link to its stargazers page.

### 🚀 Full-Stack Open-Source Backend-as-a-Service (BaaS)

* **[Supabase](https://github.com/supabase/supabase)** [![Stars](https://img.shields.io/github/stars/supabase/supabase?style=social&color=white)](https://github.com/supabase/supabase/stargazers) - The leading open-source Firebase alternative built on PostgreSQL, PostgREST, GoTrue, Realtime, and Kong.
* **[Appwrite](https://github.com/appwrite/appwrite)** [![Stars](https://img.shields.io/github/stars/appwrite/appwrite?style=social&color=white)](https://github.com/appwrite/appwrite/stargazers) - Complete, self-hosted open-source BaaS platform packaged in Docker providing databases, auth, storage, functions, and realtime APIs.
* **[Parse Platform (Parse Server)](https://github.com/parse-community/parse-server)** [![Stars](https://img.shields.io/github/stars/parse-community/parse-server?style=social&color=white)](https://github.com/parse-community/parse-server/stargazers) - Mature, battle-tested open-source BaaS framework for Node.js/Express supporting MongoDB and PostgreSQL.
* **[Amplication](https://github.com/amplication/amplication)** [![Stars](https://img.shields.io/github/stars/amplication/amplication?style=social&color=white)](https://github.com/amplication/amplication/stargazers) - Open-source low-code backend development tool generating production-ready Node.js/NestJS services with GraphQL, REST, Prisma, and auth.
* **[Convex (Open-Source Backend)](https://github.com/get-convex/convex-backend)** [![Stars](https://img.shields.io/github/stars/get-convex/convex-backend?style=social&color=white)](https://github.com/get-convex/convex-backend/stargazers) - Open-source reactive database and TypeScript backend engine with end-to-end type safety and deterministic functions.
* **[Nhost](https://github.com/nhost/nhost)** [![Stars](https://img.shields.io/github/stars/nhost/nhost?style=social&color=white)](https://github.com/nhost/nhost/stargazers) - Full-stack open-source Firebase alternative with GraphQL, PostgreSQL, Hasura, authentication, storage, and serverless functions.
* **[Kinto (Mozilla)](https://github.com/Kinto/kinto)** [![Stars](https://img.shields.io/github/stars/Kinto/kinto?style=social&color=white)](https://github.com/Kinto/kinto/stargazers) - Minimalist open-source JSON storage and synchronization service designed for offline-first web and mobile apps.

---

### ⚡ Single-Binary & Lightweight Self-Hosted BaaS

* **[PocketBase](https://github.com/pocketbase/pocketbase)** [![Stars](https://img.shields.io/github/stars/pocketbase/pocketbase?style=social&color=white)](https://github.com/pocketbase/pocketbase/stargazers) - Ultra-popular open-source Go backend in a single executable file featuring embedded SQLite (WAL mode), real-time subscriptions, auth, and an admin dashboard.
* **[Manifest](https://github.com/mnfst/manifest)** [![Stars](https://img.shields.io/github/stars/mnfst/manifest?style=social&color=white)](https://github.com/mnfst/manifest/stargazers) - Micro-backend open-source BaaS where your entire database, REST API, validation, and admin panel are defined in a single YAML file.
* **[TrailBase](https://github.com/stalwartlabs/trailbase)** [![Stars](https://img.shields.io/github/stars/stalwartlabs/trailbase?style=social&color=white)](https://github.com/stalwartlabs/trailbase/stargazers) - Blazingly fast, open-source single-executable BaaS written in Rust and SQLite offering sub-millisecond REST/realtime APIs, auth, and JS runtime.
* **[Lalabase](https://github.com/lalabase/lalabase)** [![Stars](https://img.shields.io/github/stars/lalabase/lalabase?style=social&color=white)](https://github.com/lalabase/lalabase/stargazers) - Lightweight, open-source low-code database and Backend-as-a-Service engineered for fast, self-hosted application backends.

---

### 📊 Headless CMS & Low-Code Data Studios (Airtable Alternatives)

* **[Strapi](https://github.com/strapi/strapi)** [![Stars](https://img.shields.io/github/stars/strapi/strapi?style=social&color=white)](https://github.com/strapi/strapi/stargazers) - Leading open-source headless CMS and API builder allowing developers to model content types visually and expose REST/GraphQL endpoints.
* **[NocoDB](https://github.com/nocodb/nocodb)** [![Stars](https://img.shields.io/github/stars/nocodb/nocodb?style=social&color=white)](https://github.com/nocodb/nocodb/stargazers) - The premier open-source Airtable alternative turning any MySQL, PostgreSQL, SQL Server, or SQLite database into a smart spreadsheet with REST APIs.
* **[Payload CMS](https://github.com/payloadcms/payload)** [![Stars](https://img.shields.io/github/stars/payloadcms/payload?style=social&color=white)](https://github.com/payloadcms/payload/stargazers) - Code-first, Next.js-native open-source headless CMS and application framework with TypeScript schemas, auth, and Postgres/MongoDB support.
* **[Directus](https://github.com/directus/directus)** [![Stars](https://img.shields.io/github/stars/directus/directus?style=social&color=white)](https://github.com/directus/directus/stargazers) - Open-source real-time API and App dashboard wrapping any SQL database (PostgreSQL, MySQL, SQLite, MS SQL) with a rich no-code studio.
* **[Teable](https://github.com/teableio/teable)** [![Stars](https://img.shields.io/github/stars/teableio/teable?style=social&color=white)](https://github.com/teableio/teable/stargazers) - Next-gen, super-fast open-source PostgreSQL-based spreadsheet-database interface capable of handling millions of rows with real-time APIs.
* **[Rowy](https://github.com/rowyio/rowy)** [![Stars](https://img.shields.io/github/stars/rowyio/rowy?style=social&color=white)](https://github.com/rowyio/rowy/stargazers) - Open-source low-code Airtable-like data workspace and visual backend for Firebase and Google Cloud Run.
* **[Baserow](https://github.com/bram2w/baserow)** [![Stars](https://img.shields.io/github/stars/bram2w/baserow?style=social&color=white)](https://github.com/bram2w/baserow/stargazers) - Open-source no-code database and Airtable alternative built with Django and Vue.js featuring real-time collaboration and webhooks.

---

### 🔌 Instant REST & GraphQL Database API Generators

* **[Hasura GraphQL Engine](https://github.com/hasura/graphql-engine)** [![Stars](https://img.shields.io/github/stars/hasura/graphql-engine?style=social&color=white)](https://github.com/hasura/graphql-engine/stargazers) - Blazing-fast, open-source Haskell server giving you instant, real-time GraphQL and REST APIs over PostgreSQL and other databases.
* **[PostgREST](https://github.com/PostgREST/postgrest)** [![Stars](https://img.shields.io/github/stars/PostgREST/postgrest?style=social&color=white)](https://github.com/PostgREST/postgrest/stargazers) - Standalone open-source web server written in Haskell that turns any PostgreSQL database directly into a standards-compliant RESTful API.
* **[PostGraphile](https://github.com/graphile/crystal)** [![Stars](https://img.shields.io/github/stars/graphile/crystal?style=social&color=white)](https://github.com/graphile/crystal/stargazers) - Extensible open-source tool generating a lightning-fast, customizable GraphQL API directly from your PostgreSQL schema and RLS policies.
* **[DreamFactory (Open-Source Core)](https://github.com/dreamfactorysoftware/dreamfactory)** [![Stars](https://img.shields.io/github/stars/dreamfactorysoftware/dreamfactory?style=social&color=white)](https://github.com/dreamfactorysoftware/dreamfactory/stargazers) - Open-source REST API automation platform generating documented APIs for SQL/NoSQL databases with RBAC and Swagger docs.
* **[Data API Builder (Microsoft)](https://github.com/Azure/data-api-builder)** [![Stars](https://img.shields.io/github/stars/Azure/data-api-builder?style=social&color=white)](https://github.com/Azure/data-api-builder/stargazers) - Cross-platform open-source engine turning Azure SQL, PostgreSQL, MySQL, and Cosmos DB into modern REST and GraphQL endpoints.

---

### 🔄 Real-Time Sync, Local-First & Edge Database Backends

* **[SurrealDB](https://github.com/surrealdb/surrealdb)** [![Stars](https://img.shields.io/github/stars/surrealdb/surrealdb?style=social&color=white)](https://github.com/surrealdb/surrealdb/stargazers) - Scalable, distributed open-source multi-model database written in Rust functioning simultaneously as a database and real-time BaaS with client SDKs.
* **[InstantDB](https://github.com/instantdb/instant)** [![Stars](https://img.shields.io/github/stars/instantdb/instant?style=social&color=white)](https://github.com/instantdb/instant/stargazers) - Modern open-source client-side database and real-time sync engine bringing Firebase-like ergonomics to relational queries.
* **[ElectricSQL](https://github.com/electric-sql/electric)** [![Stars](https://img.shields.io/github/stars/electric-sql/electric?style=social&color=white)](https://github.com/electric-sql/electric/stargazers) - Open-source active-active Postgres sync engine enabling local-first, reactive web and mobile apps directly over SQLite/PGlite.
* **[Zero (Rocicorp)](https://github.com/rocicorp/mono)** [![Stars](https://img.shields.io/github/stars/rocicorp/mono?style=social&color=white)](https://github.com/rocicorp/mono/stargazers) - Open-source general-purpose sync engine built on PostgreSQL delivering instant client-side queries and real-time sync.
* **[PowerSync](https://github.com/powersync-ja/powersync-service)** [![Stars](https://img.shields.io/github/stars/powersync-ja/powersync-service?style=social&color=white)](https://github.com/powersync-ja/powersync-service/stargazers) - Sync engine keeping local SQLite databases in mobile/web apps automatically synchronized with backend PostgreSQL/MongoDB.

---

### 🛠️ Low-Code Internal Tool & App Builders

* **[ToolJet](https://github.com/ToolJet/ToolJet)** [![Stars](https://img.shields.io/github/stars/ToolJet/ToolJet?style=social&color=white)](https://github.com/ToolJet/ToolJet/stargazers) - Open-source low-code framework to build & deploy custom internal tools, connecting to PostgreSQL, MongoDB, REST APIs, and more.
* **[Medusa](https://github.com/medusajs/medusa)** [![Stars](https://img.shields.io/github/stars/medusajs/medusa?style=social&color=white)](https://github.com/medusajs/medusa/stargazers) - Modular open-source backend engine and headless digital commerce platform with workflows, API routes, and pluggable databases.
* **[Refine](https://github.com/refinedev/refine)** [![Stars](https://img.shields.io/github/stars/refinedev/refine?style=social&color=white)](https://github.com/refinedev/refine/stargazers) - Open-source React-based framework for rapid development of data-heavy applications, admin panels, dashboards, and internal tools.
* **[Budibase](https://github.com/Budibase/budibase)** [![Stars](https://img.shields.io/github/stars/Budibase/budibase?style=social&color=white)](https://github.com/Budibase/budibase/stargazers) - Low-code platform for creating internal tools, workflows, and admin portals on top of SQL, CouchDB, Google Sheets, and REST APIs.
* **[Formbricks](https://github.com/formbricks/formbricks)** [![Stars](https://img.shields.io/github/stars/formbricks/formbricks?style=social&color=white)](https://github.com/formbricks/formbricks/stargazers) - Open-source survey and experience management suite built with Next.js, TypeScript, and PostgreSQL.
* **[ILLA Cloud](https://github.com/illacloud/illa-builder)** [![Stars](https://img.shields.io/github/stars/illacloud/illa-builder?style=social&color=white)](https://github.com/illacloud/illa-builder/stargazers) - Open-source low-code internal tool builder with AI agent capabilities and pre-built UI components.
* **[Lowdefy](https://github.com/lowdefy/lowdefy)** [![Stars](https://img.shields.io/github/stars/lowdefy/lowdefy?style=social&color=white)](https://github.com/lowdefy/lowdefy/stargazers) - Open-source config-driven low-code framework to build web apps, dashboards, and internal tools using YAML or JSON.

---

## 🤝 Contributing

Contributions are warmly welcomed! 💖 Feel free to open a Pull Request to add more open-source Backend-as-a-Service platforms, low-code databases, instant API generators, or sync engines.

1. 🍴 Fork the repository.
2. 📝 Add your project under the appropriate category in sorted order (by stars) with a concise description and Stars_Badge.
3. 🚀 Submit a Pull Request.

---

##  Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Low-Code-Database-Backend-As-A-Service&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Low-Code-Database-Backend-As-A-Service&type=date&legend=top-left)

---

## ☕ Support & Sponsorship

Thank you so much for exploring this curated collection! If you find this repository helpful for your projects, research, or development stack, please consider supporting the project:

- ⭐ **Star this repository** to help others discover it!
- 🍴 **Fork and share** it with your developer community.
- 💬 **Join our discussions** and contribute your favorite BaaS tools.
- ☕ **Buy me a coffee / Sponsor**: If you'd like to support ongoing maintenance and curation of open-source resources, please check out the **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)**. Every bit of support is deeply appreciated! 💖
