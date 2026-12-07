# AdRewards (AdLaunch): rewarded video-ad platform for mobile operators

**AdRewards is a rewarded video advertising platform for telecom operators. Marketers run video campaigns. Subscribers get an SMS link, watch the ad on a zero-rated page and earn a reward. Admins control budgets, fraud and payouts.**

This repo is the web front end: the landing page, the marketer portal, the admin portal and the subscriber watch page. The API is [adplus-backend](https://github.com/bereket-09/adplus-backend) (Express + MongoDB).

![AdRewards landing page](docs/screenshots/landing.png)

## Features

**Marketer portal** (`/marketer`)
- A campaign dashboard and analytics: views, completion rate and engagement.
- Create campaigns and upload video ads.
- Campaign detail with a viewer list (CSV/PDF export), and a per-subscriber (MSISDN) view.
- Reports, settings and password update.

**Admin portal** (`/admin`)
- A platform dashboard: views, active marketers and campaigns, revenue, engagement and system health.
- Manage marketers and campaigns.
- Analytics, fraud monitor and budget controls.
- Customer lookup by MSISDN.
- **SMS trigger simulator**: send a test SMS to a mobile number and preview it on a simulated phone.

**Subscriber watch page** (`/watch`)
- A mobile-first, zero-rated page that plays the ad from the SMS link, tracks start and completion, and confirms the reward.

| Admin dashboard | SMS trigger simulator |
|---|---|
| ![Admin dashboard with KPI cards, view trends and top campaigns](docs/screenshots/admin.png) | ![Handset simulator: enter a mobile number and preview the SMS on a phone](docs/screenshots/simulator.png) |

> The screenshots come from a local run with no backend connected, so the dashboards show zeros and empty charts. No real campaign or subscriber data is shown.

## Tech stack

React 18, TypeScript, Vite, Tailwind CSS and shadcn/ui (Radix UI), TanStack Query, Recharts, and jsPDF for report export.

## Run it locally

```bash
npm install
npm run dev        # http://localhost:8080
npm run build      # production build in dist/
```

Set the backend URL in [`src/config/api.ts`](src/config/api.ts) (`API_CONFIG.BASE_URL`). To run the full stack, start [adplus-backend](https://github.com/bereket-09/adplus-backend) locally and point `BASE_URL` at it.

## Project layout

```
src/pages/Index.tsx             landing page
src/pages/SubscriberPortal.tsx  subscriber watch page (/watch)
src/pages/marketer/             marketer portal pages
src/pages/admin/                admin portal pages (incl. fraud, budget, simulator)
src/components/analytics/       KPI cards, funnel chart, filters, export
src/config/api.ts               API base URL and endpoints
src/services/api.ts             API client
```
