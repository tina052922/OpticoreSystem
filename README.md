# OptiCore

OptiCore is a campus intelligence web application for academic scheduling, faculty-load management, and campus room navigation. It is built for Cebu Technological University – Argao Campus and supports role-based scheduling workflows from instructor registration through schedule approval and publication.

This repository contains the Next.js web application and the Smart-Campus Navigation app. The secured API is provided by a separate Express backend; authentication and persistence use Supabase.

## Features

- Role-scoped workspaces for instructors, program chairmen, college administrators, GEC chairmen, DOI/VPAA, CAS administrators, and students.
- Day and Evening academic program scheduling, with faculty, room, and section conflict checks.
- Schedule review, approval, publication, and lock workflows, including GEC allocation and policy justifications.
- Faculty-load summaries and printable INS forms.
- Campus dashboard, notifications, and a searchable campus navigation experience.

## Technology

- Next.js 15, React 18, and TypeScript
- Tailwind CSS 4
- Supabase authentication and data services
- Vitest and ESLint
- Vite-powered Smart-Campus Navigation app, built into the Next.js public assets

## Requirements

- Node.js compatible with the project dependencies (Node.js 20 LTS or newer recommended)
- npm
- Access to the OptiCore Express API and its configured Supabase project for authenticated application workflows

## Local development

1. Install the root dependencies:

   ```sh
   npm install
   ```

2. Create `.env.local` in the repository root and configure the backend connection. For a local Express API listening on port 4000, the defaults work for `API_PROXY_URL` and `NEXT_PUBLIC_API_BASE_URL`; set them if your backend uses a different address:

   ```dotenv
   API_PROXY_URL=http://localhost:4000
   NEXT_PUBLIC_API_BASE_URL=http://localhost:4000
   ```

   Add Supabase server credentials when required by your local backend/deployment setup:

   ```dotenv
   SUPABASE_URL=https://your-project.supabase.co
   SUPABASE_ANON_KEY=your-supabase-anon-key
   SUPABASE_SERVICE_ROLE_KEY=your-server-only-service-role-key
   ```

   Keep secrets out of source control. Never expose `SUPABASE_SERVICE_ROLE_KEY` in a `NEXT_PUBLIC_` variable or in browser code. The Express backend must be configured separately with its own environment and database migrations.

3. Start the web app:

   ```sh
   npm run dev
   ```

   Visit [http://localhost:3000](http://localhost:3000). API requests are proxied to `API_PROXY_URL` (default `http://localhost:4000`). Server-side API calls use `NEXT_PUBLIC_API_BASE_URL` (default `http://localhost:4000`). `NEXT_PUBLIC_REALTIME_URL` can be set if realtime events are served from a different URL.

## Useful commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Next.js development server on port 3000 |
| `npm run build` | Prepare campus photos and build the production Next.js app |
| `npm run build:campus-nav` | Build and sync the standalone campus navigation app |
| `npm start` | Start the production Next.js server on port 3000 |
| `npm test` | Run the Vitest suite once |
| `npm run test:watch` | Run Vitest in watch mode |
| `npm run lint` | Run ESLint |

The standalone navigation app can also be run directly from `Smart-Campus Navigation System` with `npm install` followed by `npm run dev`.

## Project layout

- `app/` — Next.js routes and application shell
- `components/`, `contexts/`, `hooks/`, `lib/`, `types/` — UI, shared state, and application logic
- `Smart-Campus Navigation System/` — standalone Vite campus navigation application
- `scripts/sync-campus-navigation.mjs` — builds the navigation app and copies its output into `public/`
- `public/` — static assets served by Next.js
- `docs/` — workflow, testing, bug, and project reports

## Documentation

- [System workflow](docs/SYSTEM_FLOW.md)
- [Accomplishment report](docs/ACCOMPLISHMENT_REPORT.md)
- [UAT test cases](docs/UAT_TEST_CASES.md)
- [Bug report](docs/BUG_REPORT.md)

The workflow documentation describes the role boundaries and approval sequence. Some functionality requires the separately maintained Express API and its Supabase schema/migrations.