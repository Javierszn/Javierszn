# Javier Eduardo García Rivera

Intelligent Systems Engineer (UASLP, Dec 2026) and Full-Stack Software Engineer based in San Luis Potosí, Mexico. I build production web platforms, distributed & multi-tenant backends (.NET 8 and Python/FastAPI), applied AI workflows, and defensive security controls.

## Tech Stack

- **Backend & Distributed Systems:** C# (.NET 8 / ASP.NET Core, EF Core, SignalR), Python (FastAPI, Pydantic, SQLAlchemy), Node.js / Express, RabbitMQ, Redis, OpenTelemetry, Clean Architecture
- **AI & Data:** Gemini API (Vision, Embeddings, OCR), Qdrant (Hybrid RAG), PostgreSQL, Microsoft SQL Server, SQLite, MongoDB
- **Frontend & Mobile:** Angular, Next.js / React, TypeScript, Tailwind CSS, Flutter
- **Testing, Cloud & DevOps:** xUnit, pytest, Vitest, ruff, mypy, Docker, GitHub Actions, AWS, Windows IIS, Linux

## Projects

- **[WebhookRelay](https://github.com/Javierszn/WebhookRelay)** — Distributed multi-tenant webhook delivery platform built with .NET 8 (API + Worker), PostgreSQL Transactional Outbox, RabbitMQ (DLQ), Redis (rate limits, circuit breakers, locks), dual HMAC-SHA256 signatures, SSRF guard, OpenTelemetry, Angular 22, and 3-job CI (including live Postgres/RabbitMQ/Redis integration tests).
- **[DocuMind](https://github.com/Javierszn/DocuMind)** — Hybrid RAG knowledge assistant (BM25 + Qdrant + Gemini) built with Python/FastAPI and Next.js 16, featuring workspace-scoped JWT RBAC, automatic OCR for scanned PDFs, verifiable citations, and CI (`pytest`, `ruff`, `mypy`, Next.js build).
- **[ReciboAI](https://github.com/Javierszn/ReciboAI)** — Automated extractor and validator for CFDI 4.0 XML invoices, SPEI transfers, tickets, and PDFs in Python/FastAPI with Gemini Vision, SHA-256 deduplication, Telegram bot integration, persistent webhook retries, strict `mypy`, and 44 `pytest` tests.
- **[CitaMed](https://github.com/Javierszn/CitaMed)** — Multi-tenant clinic management SaaS built with ASP.NET Core (.NET 8, Clean Architecture), SQL Server, Angular 22, real-time SignalR waiting room, PDF prescriptions, cash register exports, Docker Compose, and CI.
- **[RentaFlow](https://github.com/Javierszn/RentaFlow)** — Multi-tenant commercial lease and MXN billing SaaS built with ASP.NET Core (.NET 8, Clean Architecture), SQL Server, Angular 22, JWT refresh-token rotation, QuestPDF receipts, simulated CFDI 4.0 workflows, Docker Compose, and CI.
- **[PaginaCitas_back](https://github.com/Javierszn/PaginaCitas_back)** & **[PaginaCitas_front](https://github.com/Javierszn/PaginaCitas_front)** — Two live state government systems running in production over HTTPS ([Appointments Portal](https://registrocivil-citas.slp.gob.mx/) and [CEVAR System](https://registrocivil-cevar.slp.gob.mx/)) for Registro Civil SLP using ASP.NET Core, SQL Server, and Angular, with DB-backed JWT session validation, lockout protection, rate limiting, PDF/QR receipts, and IIS/Docker deployment.
- **[labmanager-backend](https://github.com/Javierszn/labmanager-backend)** & **[labmanager-front](https://github.com/Javierszn/labmanager-front)** — Lab equipment inventory, loan tracking, and sanction management app using Node.js, Express, MongoDB, and Angular 21 ([demo](https://labmanager-front.vercel.app)).
- **[LiftLog-Pro-Movil](https://github.com/Javierszn/LiftLog-Pro-Movil)** — Flutter and SQLite mobile app for planning strength workouts, logging sessions, and tracking physical progress.
- **[Portafolio](https://github.com/Javierszn/Portafolio)** — Bilingual (`ES/EN`) developer portfolio built with Next.js 16, TypeScript, and Tailwind CSS ([live site](https://portafolio-javier-garcia.vercel.app)).

## Certifications & Awards

- Ethical Hacking Essentials (EHE) v1 — EC-Council (94.7/100 · 1st place in UASLP cohort)
- CCNA: Switching, Routing, and Wireless Essentials — Cisco Networking Academy
- AWS Cloud Practitioner Essentials & AWS AI Fundamentals
- 2nd Place — CTF INGEHACK 2025 (UASLP & Municipal Cyber Police SSPC SLP)

## Contact

- Portfolio: [portafolio-javier-garcia.vercel.app](https://portafolio-javier-garcia.vercel.app)
- LinkedIn: [Javier Eduardo García Rivera](https://www.linkedin.com/in/javier-eduardo-garcia-rivera-991139352)
- Email: Javier.gariv@hotmail.com
