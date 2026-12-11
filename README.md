# JoSpace — Real Estate Operations Platform

**One thread from the first customer question to the signed deal.** JoSpace connects real estate offices, brokers and property developers in Jordan with a customer-facing app, so a single request moves through every step without anyone re-entering it:

**Request → Matching → Viewing → Offer & negotiation → Deal**

> 🔒 Source code is private. This repository shows the product, its design and its architecture. Happy to walk through the code in an interview.

![Office manager's day](screenshots/02-office-today.png)

---

## The problem
Real estate work in Jordan is spread across WhatsApp chats, phone calls and spreadsheets. An office receives a request, shares listings with partner brokers, books a viewing with a developer's sales team, then negotiates by phone. Context gets lost at every handoff, and the customer never knows where their request stands.

## What JoSpace does
- **One shared thread per request.** Every viewing, offer and counter-offer hangs off the original request, and the customer sees its progress in the app.
- **"What's waiting for you"**: each user's day starts with a ranked to-do list: new requests to answer within the first hour, late follow-ups, owner counter-offers, referrals from partners.
- **A network between businesses.** Offices share properties with partner brokers, brokers access developer projects, and booking requests flow to the developer's sales manager for approval.
- **Role-scoped access.** Seven roles, each seeing only what its job needs: office manager, office employee, broker, developer sales manager, developer sales employee, platform owner and customer.
- **Platform governance.** The owner verifies businesses, reviews listings, handles reports and manages featured ads, with an audit log.

## Screenshots

| Request thread: offer and counter-offer | Requests pipeline |
|---|---|
| ![Request thread](screenshots/04-request-thread.png) | ![Requests board](screenshots/03-requests-board.png) |

| Developer project and unit availability | Partner network and referrals |
|---|---|
| ![Developer project](screenshots/05-developer-project.png) | ![Network](screenshots/06-network-referrals.png) |

| Customer app | Platform owner |
|---|---|
| <img src="screenshots/07-customer-app.png" width="300" alt="Customer app"> | ![Platform admin](screenshots/08-platform-admin.png) |

## Architecture

```
src/
  store/core.js      shared data store and persistence
  store/actions.js   every write operation: this is the API contract for the backend
  store/select.js    permissions, matching, "what's waiting for you", today's schedule
  store/seed.js      demo data with dates relative to today
  lib/               formatting, permissions, shared vocabulary
  ui/kit.jsx         UI kit, the request "thread" component, property illustrations
  components/        app shell, shared forms, map location picker (Leaflet)
  pages/             one page per workspace
```

All write operations go through a single actions layer, so the frontend already defines the API contract the backend implements. Permission rules and matching logic live in one selector module instead of being scattered across pages.

## Tech stack
- **Frontend:** React 19, React Router 7, Vite 7, Leaflet maps, IBM Plex Sans Arabic, fully right-to-left Arabic UI
- **Backend (in progress):** ASP.NET Core (.NET 10) API with policy-based authorization, PostgreSQL
- **Mobile (in progress):** React Native (Expo) customer app
- **Planned AI:** natural-language property search, bilingual (Arabic/English) listing descriptions, request matching with pgvector

## My role
Product design, UX and full-stack development. I designed the workflow and interfaces and built the frontend, and I'm building the backend and mobile app as the sole developer.

---
**Mohannad Qasem** · [LinkedIn](https://linkedin.com/in/mohannad-qasem-a8627b285) · mohannadqasem1@gmail.com
