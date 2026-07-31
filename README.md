# PulseWatch — Automated Web Scraping & Market Intelligence Pipeline

> A no-code visual web monitoring and automated alert pipeline. Point-and-click to track price drops, stock updates, and DOM changes on any website with real-time notifications via Telegram, Discord, and Webhooks.

---

## 1. Overview & Problem Statement

In dynamic e-commerce and digital markets, data changes rapidly—including price drops, stock replenishments, policy updates, and competitor adjustments. However, most websites do not expose public APIs for data ingestion.

**PulseWatch** bridges this gap by providing an event-driven automation pipeline:
* Users open any target webpage via a Chrome Extension.
* Users select any DOM element (price, status badge, text block) via an interactive CSS selector picker.
* Users define automated evaluation rules (e.g., numeric threshold triggers or text mutations).
* The backend pipeline monitors, diff-checks, and dispatches real-time alerts across multiple messaging channels.

---

## 2. System Architecture

PulseWatch is structured as a decoupled, scalable data pipeline capable of handling dynamic Single-Page Applications (SPAs) and client-side rendered content:

[Chrome Extension - Manifest V3] ──(Select Element & Rules)──┐
▼
[Target Webpages / E-commerce] ◄───(Scrape)─── [Headless Workers (Playwright)]
│
▼
[Alert Channels: Telegram/Discord] ◄──(Notify)── [Rule Engine & Diff Checker]

---

## 3. Key Features

### MVP (Core Platform)
* **Visual DOM Picker (Chrome Extension - Manifest V3):** Generates optimized CSS Selectors/XPaths by clicking on target webpage elements.
* **Headless Browser Execution:** Powered by Playwright/Puppeteer inside isolated Docker containers to accurately render JavaScript-heavy applications.
* **Smart Diff Engine:** Compares DOM snapshots over time to detect numerical threshold breaches, text modifications, or structural changes.
* **Multi-Channel Dispatcher:** Native integrations for Telegram Bot API, Discord Webhooks, and generic HTTP Webhooks.

### Roadmap (SaaS & Scale)
* **Proxy Rotation & Anti-Bot Bypass:** Integration with rotating residential proxies and browser fingerprint randomization.
* **AI-Powered Selector Healing:** Automated fallback using LLMs to repair broken CSS selectors when target websites update their UI layouts.
* **Data-as-a-Service (DaaS) API:** Export historical tracking logs as CSV/JSON or consume aggregated market data via REST endpoints.

---

## 4. Tech Stack

| Component | Technology | Responsibility |
| :--- | :--- | :--- |
| **Frontend / Extension** | React, Vite, Tailwind CSS, Manifest V3 | User Dashboard and visual DOM element selector |
| **Core API Service** | Node.js (NestJS / Express) | API Gateway, rule management, and authentication |
| **Scraper Workers** | Playwright, Docker | Dynamic headless browser execution |
| **Task Queue & Cache** | Redis, BullMQ | Distributed job scheduling, retries, and rate limiting |
| **Database** | PostgreSQL, Prisma ORM | Storing user profiles, scraping rules, and diff history |

---

## 5. System Design & Engineering Highlights

* **Decoupled Worker Architecture:** Scraper workers run independently from the core API engine, allowing horizontal auto-scaling based on the job queue length.
* **Resilience & Retry Strategy:** Built-in exponential backoff mechanisms to handle transient network timeouts or CAPTCHA challenges.
* **Zero-Config UX:** Designed to reduce time-to-value so users can configure and deploy a monitoring pipeline within minutes without writing scripts.

---

## 6. Use Cases

1. **E-commerce Price Tracking:** Monitor product prices and stock availability across multiple retail platforms.
2. **Competitor Benchmarking:** Track competitors' pricing strategies, promotional banners, or inventory changes automatically.
3. **Content & Compliance Monitoring:** Detect unauthorized content modifications, terms-of-service updates, or system status changes.

---

## 7. License

This project is licensed under the [MIT License](LICENSE).
