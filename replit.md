# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. It offers an integrated suite of tools including an executive dashboard, advanced workspace features (Notion-style), and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, biometric authentication, Google Calendar synchronization, banking integration (Pluggy for Brazilian banks), PWA support with push notifications, and a professional Canva-style label designer with thermal printer support. The platform is built with a multi-tenant architecture, ensuring secure and efficient operation for multiple organizations.

## Quick Start After GitHub Import
After importing from GitHub, follow these steps:
1. Dependencies are already installed via `npm install`
2. Add required secrets to Replit Secrets:
   - `JWT_SECRET` - Any random 32+ character string for authentication
   - `DATABASE_URL` - Supabase PostgreSQL connection string (from Supabase Dashboard → Settings → Database → Connection string URI)
   - `SUPABASE_URL` - Supabase project URL (from Supabase Dashboard → Settings → API → Project URL)
   - `SUPABASE_ANON_KEY` - Supabase anon/public key (from Supabase Dashboard → Settings → API → anon/public key)
3. Run database migrations: `npm run db:push`
4. Start the application: `npm run dev`
5. See `SETUP_AFTER_IMPORT.md` for detailed instructions

## IMPORTANT: Supabase-Only Architecture
This application uses **Supabase PostgreSQL** as its database - NOT local PostgreSQL. The required secrets are:
- `DATABASE_URL` - The Supabase PostgreSQL connection string
- `SUPABASE_URL` - The Supabase API URL
- `SUPABASE_ANON_KEY` - The Supabase public anon key
These must be configured in Replit Secrets for the application to function properly.

## Recent Changes
- **2025-11-27**: Fresh GitHub import setup completed successfully
  - ✅ Installed all npm dependencies (989 packages)
  - ✅ PostgreSQL database connected (using Replit's built-in Helium database)
  - ✅ Database migrations run successfully (all tables created via Drizzle ORM)
  - ✅ 7 default WhatsApp labels seeded automatically
  - ✅ Configured workflow "Start application" for integrated Express + Vite server on port 5000
  - ✅ Created .gitignore for Node.js/TypeScript project
  - ✅ Vite config verified with host 0.0.0.0 and allowedHosts: ['all'] for Replit proxy
  - ✅ JWT_SECRET configured in secrets
  - ✅ Deployment configuration set (VM with npm build and npm start)
  - ✅ Application running successfully on port 5000 with login page accessible
  - 📝 Default admin login: admin@example.com (password generated on first startup, check workflow logs)
  - 📝 Supabase is OPTIONAL - can be configured later via UI at `/configuracoes`
  - 📝 Application works fully with local PostgreSQL database

- **2025-11-26**: Complete DataCorp Integration with 3 Parallel API Queries
  - ✅ Extended `bigdatacorpClient.ts` with `consultarCandidatoCompleto()` function executing all 3 DataCorp queries in parallel:
    - Basic registration data (Dados Cadastrais) - R$ 0.030
    - Collections/debt presence (Presença em Cobrança) - R$ 0.070
    - Judicial processes (Processos Judiciais) - R$ 0.070
    - Total cost per consultation: R$ 0.170
  - ✅ Updated `datacorpCompliance.ts` to integrate the complete consultation workflow, storing all 3 datasets in payload
  - ✅ Enhanced `process-details-modal.tsx` with new tabbed sections displaying:
    - Dados Cadastrais: CPF status, name, date of birth, mother's name, father's name
    - Presença em Cobrança: Active collections, total occurrences, historical data, consecutive months
    - Processos Judiciais: Judicial process details
    - Complete consultation metadata with API success indicators
  - ✅ Updated `history-table.tsx` with indicators showing CPF validation status and debt presence for quick overview
  - ✅ Created comprehensive SQL schema documentation (`docs/supabase-master-schema.sql`) for Supabase Master tables setup
  - 📝 Intelligent global caching: When any tenant queries a CPF, other tenants can reuse the result at zero cost

- **2025-11-26**: Fixed Evolution API and Multi-Tenant Lead Creation
  - ✅ Fixed Evolution API credentials lookup - now correctly uses `evolution_api_config` table instead of deprecated `configurations_whatsapp`
  - ✅ Added `getEvolutionConfig()` helper function in `formularios-complete.ts` using `credentialsDb.ts`
  - ✅ Updated all 8 Evolution API routes to properly extract tenantId from session
  - ✅ Fixed lead creation to include tenantId for proper multi-tenant isolation
  - ✅ Evolution API now returns 200 with successful chat/contact retrieval
  - ✅ Leads are created correctly with tenantId instead of null constraint violations

- **2025-11-26**: Fixed Workspace Supabase date format issue
  - ✅ Fixed "invalid input syntax for type bigint" error when saving workspace data
  - ✅ Added `toTimestamp()` conversion in frontend (`src/lib/workspaceStorage.ts`)
  - ✅ Added `toTimestamp()` conversion in backend (`server/routes/workspace.ts`)
  - ✅ Supabase tables use `bigint` for `created_at`/`updated_at`, now correctly receives numeric timestamps
  - ✅ Workspace pages, boards, and databases now save correctly to Supabase
  
- **2025-11-26**: GitHub import setup completed successfully
  - ✅ Installed all npm dependencies (989 packages)
  - ✅ PostgreSQL database connected
  - ✅ Database migrations run (all tables created via Drizzle ORM)
  - ✅ 7 default WhatsApp labels seeded
  - ✅ Configured workflow "Start application" for integrated Express + Vite server on port 5000
  - ✅ Updated .gitignore for Node.js/TypeScript project
  - ✅ Vite config properly configured with host 0.0.0.0 and allowedHosts: ['all'] for Replit proxy
  - ✅ JWT_SECRET configured in secrets
  - ✅ Deployment configuration set (VM with npm build and npm start)
  - ✅ Application running successfully on port 5000
  - 📝 Default admin login: admin@example.com (password generated on first startup, check logs)
  - 📝 Configure Supabase credentials via UI at `/configuracoes` after login

## User Preferences
- Language preference: Portuguese (Brazilian) for UI messages and console logs

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend, built for multi-tenancy and high isolation.

### UI/UX Decisions
- **Frontend Frameworks:** React 18 with TypeScript and Vite.
- **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern, responsive, and professional user interface.
- **User Experience:** Supports PWA installation, push notifications, and biometric authentication. UI adapts for mobile and desktop.
- **Label Designer:** A Canva-style interface using Fabric.js for creating labels with text, images, barcodes, and QR codes. Supports multiple label sizes, templates, PDF generation, and ZPL conversion for thermal printers.

### Technical Implementations
- **Backend Framework:** Express.js with TypeScript.
- **Database:** Supabase PostgreSQL, managed with Drizzle ORM. The application uses Supabase as the primary database (NOT local PostgreSQL). All data is stored in Supabase including users, forms, workspace data, and configurations.
- **Authentication:** JWT and session-based, designed for multi-tenant isolation. Includes a development mode authentication middleware for unauthenticated requests.
- **Multi-Tenant Isolation:** Complete data and configuration separation between tenants with explicit `tenantId` filtering and hard-fails for missing tenant credentials.
- **Form System:** Implements a multi-page wizard for public forms with page-level validation (react-hook-form + zod), progress tracking, and customizable welcome/completion pages.
- **Standard Form Fields:** Canonical service for 11 standard registration fields (e.g., CPF/CNPJ, name, email, address) with validation and multi-tenant template management.
- **CPF Compliance Consultant System:** Utilizes a dual Supabase setup ("Supabase Cliente" for workspace data and "Supabase Master" for a global, multi-tenant CPF compliance cache). Features intelligent cache reuse for BigDataCorp API, LGPD-compliant encryption (SHA-256 hash + AES-256), and automatic cost tracking. Includes PDF download functionality for individual and bulk compliance reports, with secure tenant isolation.
- **Core Features:** Includes robust authentication, database connectivity, background job queues, rate limiting, and file upload support.

### System Design Choices
- **Deployment Environment:** Node.js 20 on Replit with Supabase PostgreSQL (external database).
- **Development Workflow:** `npm run dev` for development, `npm run build` for production, `npm start` to run the production server.
- **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).
- **State Management & Routing:** React Query (TanStack) for data fetching, React Router DOM for primary routes, and Wouter for sub-application routing.

## External Dependencies
The project integrates with several key third-party services and APIs:

-   **Supabase Cliente:** For synchronizing and storing form data, workspace pages, and boards.
-   **Supabase Master:** A dedicated instance for multi-tenant CPF compliance cache.
-   **BigDataCorp API:** For Brazilian CPF compliance and judicial process queries.
-   **Evolution API:** For WhatsApp Business integration.
-   **Google Calendar API:** For synchronizing calendar events.
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks.
-   **Redis (e.g., Upstash):** Recommended for caching.
-   **Sentry:** For error monitoring and reporting.
-   **Resend:** For email delivery services.
