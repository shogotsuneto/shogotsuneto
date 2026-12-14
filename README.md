# Hi there 👋

I'm **Shogo Tsuneto**, a generalist full-stack engineer interested in **modern microservices architecture** and building clean, minimal, and extensible tools across the stack — from frontend to infrastructure.

I hold the **AWS Certified DevOps Engineer – Professional** certification, and I've passed Japan's IPA **Network Specialist** and **Database Specialist** exams — backing a breadth that spans application development, networking, databases, and operations.

## 🐙 Heptapedal — an app, and the platform that runs it

A personal knowledge base of prepared answers to frequently-asked questions, built for **job-interview preparation** and **spoken language-test practice** (IELTS, TOEFL, CELPIP). MCP-first: an LLM client searches your prompts and stories by topic or semantic similarity, then uses them to coach, drill, or grade you — the browser UI is a viewer over the same data. Running at **[heptapedal.com](https://heptapedal.com)**.

### [heptapedal-infra](https://github.com/shogotsuneto/heptapedal-infra)
The infrastructure and delivery behind it. Managed Kubernetes on DigitalOcean, described in OpenTofu (plain Terraform HCL) and delivered by Argo CD app-of-apps GitOps: Gateway API ingress, cert-manager DNS-01 wildcard TLS, Sealed Secrets, managed Postgres with pgvector, and Grafana Cloud telemetry with an external probe. Sized to run for well under $100/month, with every trade-off written down as an ADR rather than implied.

### heptapedal *(private)*
The application itself, in Rust. One `axum` process serves both surfaces — an MCP server and a Leptos full-stack web UI — layered over a shared core and split across workspace crates so a surface can be pulled out later along a seam that already exists. Postgres + pgvector holds per-entity embeddings for similarity search; Supabase backs web login, and personal access tokens authenticate MCP clients.

## 🤖 AI-Assisted Development Workflows

Two monorepos that try out different ways of working with coding agents side by side: each gathers otherwise unrelated projects under one dependency policy, and pairs a build system with a spec-driven agent workflow.

### [monorepo-public](https://github.com/shogotsuneto/monorepo-public)
**[Bazel](https://bazel.build/)** across languages with a repository-wide one-version rule, and spec-driven development with **[Spec Kit](https://github.com/github/spec-kit)** — every change has a spec, plan and tasks under `specs/`. Claude Code and Codex CLI run in isolated devcontainers, one per worktree, behind a network allowlist, and deliver their work through pull requests.

### monorepo-private *(private)*
The same idea on a lighter toolchain: **[mise monorepo tasks](https://mise.jdx.dev/)** (with `--affected` checks) over native Cargo, pnpm and uv workspaces, and the **[superpowers](https://github.com/obra/superpowers)** workflow for Claude Code.

## 🦀 Rust & WebAssembly

Exploring modern frontend development with Rust:

### [repeat-sentence](https://github.com/shogotsuneto/repeat-sentence)
A browser app for practising the **Repeat Sentence** task of PTE Core, built with [Leptos](https://leptos.dev/) (CSR) and WebAssembly. Mirrors the exam flow — a sentence is read aloud, a beep, then recording that stops on a time limit or silence — with random voice and speaking-rate presets across English accents. Optional **on-device neural TTS** (Kokoro-82M via WebGPU, with a CPU fallback) for browsers whose built-in voices are poor. Attempts and recordings stay on the device in IndexedDB; nothing is uploaded. Browser tests run in headless Chromium with Playwright, with speech synthesis and the microphone replaced by deterministic fakes. **[Live app →](https://shogotsuneto.github.io/repeat-sentence/)**

### [pomodoro-leptos-csr](https://github.com/shogotsuneto/pomodoro-leptos-csr)
A Pomodoro timer that runs entirely in the browser, built with the Leptos framework (client-side rendering) and compiled to WebAssembly. Features work/break cycles with auto-start, configurable durations, task attribution, session history, and in-flight session persistence via IndexedDB. Built and deployed to GitHub Pages with Trunk. **[Live app →](https://shogotsuneto.github.io/pomodoro-leptos-csr/)**

## 🔐 Authentication & API Tooling

Tools for modern API development, testing, and identity:

### [jwks-mock-api](https://github.com/shogotsuneto/jwks-mock-api)
A lightweight mock JSON Web Key Set (JWKS) service for backend API development and testing. Single binary (~10MB) with dynamic JWT claims, multiple keys support, and OAuth 2.0 token introspection — useful for exercising JWKS and OAuth 2.0 flows without a full identity provider.

### [simple-query-server](https://github.com/shogotsuneto/simple-query-server)
A lightweight server with YAML-based configuration for database connections and query definitions. Create read-only database APIs without writing custom code for each query.

## 🎯 Event Sourcing & CQRS

Building blocks for event-driven architecture with clean Go interfaces:

### [go-simple-eventstore](https://github.com/shogotsuneto/go-simple-eventstore)
A lightweight Go library providing a unified interface for event stores across various databases. Features append-only storage, cursor-based consumption, and multiple backend adapters (PostgreSQL, In-Memory, DynamoDB in progress).

### [go-eventsourced](https://github.com/shogotsuneto/go-eventsourced)
Minimal in-memory event-sourced state management for Go with clean State interface constraint design. Type-safe event handling with generic constraints and thread-safe operations.

### [go-simple-es-projector](https://github.com/shogotsuneto/go-simple-es-projector)
A minimal event worker that repeatedly pulls events from an event source and invokes user-provided projection logic. Users control checkpoint storage and transactional atomicity.

## 🎭 Dapr Actor Model

Schema-first tooling for distributed actor systems:

- **[dapr-actor-gen](https://github.com/shogotsuneto/dapr-actor-gen)** — Code generator producing Go interfaces and types from OpenAPI 3.0 specs for Dapr actors.
- **[dapr-actor-experiment](https://github.com/shogotsuneto/dapr-actor-experiment)** — Demo of Dapr actors covering state management, method invocation, and CQRS.
