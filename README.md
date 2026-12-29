# TechConsult | Product management & AI-assisted delivery

**João Victor Ribeiro · Founder and product lead**

[Visit the TechConsult website](https://techconsult.app)

> A product case study in process operations, systems integration, continuous improvement and AI-assisted software delivery.

## Overview

TechConsult is a modular business management platform designed to help small businesses connect their day-to-day operations, product catalogue, inventory, orders and financial information. The objective is to make operational data useful for decision-making without requiring users to understand complex technical or accounting concepts.

I conceived the business and lead its product development. I define the problems, translate business needs into requirements, prioritise the roadmap, coordinate AI-assisted implementation and validate the user experience. AI coding assistants contribute to engineering work; I do not claim sole authorship of the source code.

**Project status (December 2026):** working product in controlled production, with iterative releases and validation using test scenarios. This portfolio does not claim commercial adoption, revenue or measured customer outcomes.

## My contribution

| Capability | What I do in TechConsult |
| --- | --- |
| Product strategy & discovery | Identify operational problems, define journeys and prioritise features based on business value and feasibility. |
| Process operations & improvement | Map workflows, distinguish operational events and remove unnecessary steps, using continuous improvement principles. |
| Cross-functional systems integration | Coordinate dependencies between business registration, catalogue, inventory, orders and finance; define how changes should affect connected areas. |
| AI automation & delivery | Define specialist AI-agent responsibilities, provide context and acceptance criteria, coordinate work, review outputs and resolve scope conflicts. |
| Product design & validation | Use interactive prototypes to refine accessible language, responsive interfaces and customer journeys; personally validate the resulting experience. |
| Release governance | Distinguish implementation, technical tests, release approval, production deployment and acceptance. Require evidence before closing a release. |

## Selected case studies

### 1. Sales planning that reflects the real business

**Problem:** A sales calculator assigned the organisation's fixed expenses to one product, even when the business sold many products or services. Financial terminology and inconsistent visual hierarchy made the results unnecessarily difficult to understand.

**My decision:** Provide three levels of analysis: an individual product or service, an existing commercial category, and the whole business. Each item contributes its own sales value minus variable costs. Shared expenses are deducted once, at business level. A single-item business can use the full calculation. Make the arithmetic visible and explain it in plain language.

**Delivery:** Iterated with interactive HTML prototypes, validated real catalogue integration, preserved the existing production-cost calculator and finance consultation route, and approved the release after technical checks.

[Read the sales-planning case study](case-studies/sales-planning.md)

### 2. Reliable operational workflows and AI-assisted release management

**Problem:** A disposal operation could successfully update inventory while the interface failed to confirm it. Repeating the operation would put inventory integrity at risk. Related views needed to reflect the same confirmed event.

**My decision:** Treat the issue as an end-to-end operational problem, not simply a visual bug. Require confirmation and history consistency across relevant modules, reusable controls across business types, and safeguards against duplicate actions.

**Delivery:** Coordinated the investigation and targeted testing, then approved a bounded release. The product uses documented scope, versioned changes, automated checks and separate human acceptance.

[Read the operations and delivery case study](case-studies/operations-and-ai-delivery.md)

## Delivery approach

```mermaid
flowchart LR
  A[Business problem] --> B[Requirements & acceptance criteria]
  B --> C[Prototype & product validation]
  C --> D[AI-assisted implementation]
  D --> E[Targeted tests & CI]
  E --> F[Release approval]
  F --> G[Production verification]
  G --> H[User acceptance & feedback]
  H --> A
```

The engineering environment uses React, TypeScript, PostgreSQL/Supabase, GitHub Actions and Vercel. My responsibility is to understand how these systems support the product, make the right trade-offs and ensure that the delivered experience solves the business problem.

**Evidence snapshot:** In a December 2026 release cycle, the full automated suite reported **1,162 passing tests and zero failures**, with a successful production build. This is a technical quality indicator from that release, not a measure of customer adoption or commercial performance.

## What this portfolio demonstrates

- Translating operational complexity into clear product requirements.
- Coordinating work across functional domains without relying on direct-report authority.
- Using AI to accelerate implementation while retaining human judgement, validation and release control.
- Managing risks and dependencies, including data integrity and cross-module consistency.
- Turning user feedback into prioritised, testable improvements.

This repository contains sanitised product documentation and illustrative examples only. The proprietary implementation, private repository history, confidential configuration and business records are not included.
