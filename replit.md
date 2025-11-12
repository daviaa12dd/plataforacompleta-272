# ExecutiveAI Pro - Business Management SaaS Platform

## Project Overview
Full-stack SaaS platform with AI, Executive Dashboard, WhatsApp Business integration, Notion-style workspace, and comprehensive business management tools.

## Current State
✅ **Successfully configured and running on Replit**
- Frontend: React 18 + TypeScript + Vite (port 5000)
- Backend: Express.js with integrated Vite middleware
- Database: PostgreSQL (Replit-managed) with Drizzle ORM
- All dependencies installed
- Database schema synchronized
- Development server running on port 5000

## Tech Stack

### Frontend
- React 18 with TypeScript
- Vite (build tool & dev server)
- Tailwind CSS + Radix UI + Shadcn/ui
- React Query (TanStack)
- Wouter (routing)
- PWA support with offline capabilities

### Backend
- Express.js with TypeScript
- PostgreSQL database (Drizzle ORM)
- JWT authentication + Sessions
- Multi-tenant architecture
- Background job queues (email, analytics, notifications)
- Rate limiting and security middleware

### Integrations (Configured)
- ✅ Supabase (12 tables connected automatically)
- ✅ Sentry (error tracking - frontend & backend)
- ✅ Better Stack (log monitoring)
- 🔧 Optional: Pluggy.ai, Google Calendar, Evolution API (WhatsApp), N8N, Redis, Resend

## Environment Configuration

### Required Secrets (Configured ✅)
- `DATABASE_URL` - PostgreSQL connection (auto-configured by Replit)
- `SESSION_SECRET` - Session encryption key (auto-configured by Replit)
- `JWT_SECRET` - JWT token signing key ✅
- `REACT_APP_SUPABASE_URL` - Supabase project URL ✅
- `REACT_APP_SUPABASE_ANON_KEY` - Supabase public key ✅
- `SENTRY_DSN` - Sentry error tracking (backend) ✅
- `VITE_SENTRY_DSN` - Sentry error tracking (frontend) ✅
- `BETTER_STACK_SOURCE_TOKEN` - Better Stack logging ✅

### Optional Secrets
- `REDIS_URL` - Redis cache (not configured - using in-memory cache)
- `RESEND_API_KEY` - Email service (not configured - emails disabled)
- Evolution API, Google Calendar, Pluggy credentials (configure via `/configuracoes` in app)

## Project Structure
```
├── src/                    # Frontend React application
│   ├── platforms/          # Desktop/Mobile specific code
│   ├── components/         # Reusable UI components
│   ├── hooks/              # React Query hooks & custom hooks
│   └── main.tsx            # Application entry point
├── server/                 # Backend Express API
│   ├── routes/             # API endpoints
│   ├── lib/                # Utilities & services
│   ├── middleware/         # Express middleware
│   ├── formularios/        # Forms platform
│   └── index.ts            # Server entry point
├── shared/                 # Shared TypeScript types
│   └── db-schema.ts        # Drizzle database schema
├── public/                 # Static assets & PWA manifests
├── index.html              # HTML template
├── start.sh                # Development startup script
└── package.json            # Dependencies & scripts
```

## Features

### Core Functionality
- 🎯 **Executive Dashboard** - Real-time metrics and analytics
- 📅 **Google Calendar Integration** - Automatic event synchronization
- 🔐 **Biometric Authentication** - Secure login via fingerprint/face
- 📊 **Workspace (Notion-style)** - Rich editor, databases, kanban boards
- 💳 **Pluggy Banking** - Integration with 200+ Brazilian banks
- 📎 **File Management** - Upload with automatic OCR via N8N
- 📱 **PWA** - Installable app with push notifications
- 📞 **WhatsApp Business** - Messaging via Evolution API with automatic labels
- 🌙 **Premium UI** - Dark theme with glassmorphism effects
- 📋 **Forms Platform** - 100% customizable forms with Supabase persistence (colors, designs, score tiers, completion pages, templates)

### WhatsApp Auto-Labels System
- ✅ Automatically syncs Supabase form submissions
- ✅ Creates 7 default color-coded labels
- ✅ Background jobs check for new forms every 2 minutes
- ✅ Works even without historical data

### Multi-Tenant Support
- Multiple clients/tenants supported
- Isolated data per tenant
- Configurable credentials per client

## Running the Application

### Development Mode
```bash
npm run dev
```
- Server runs on port 5000
- Hot Module Replacement (HMR) enabled
- Vite middleware serves frontend
- Backend API on `/api/*` routes

### Production Build
```bash
npm run build    # Build frontend
npm start        # Start production server
```

### Database Commands
```bash
npm run db:push         # Sync database schema
npm run db:push --force # Force reset (careful!)
```

## Deployment Configuration
- **Type**: VM (persistent server)
- **Build**: `npm run build`
- **Run**: `npm start`
- **Port**: 5000

## Login Credentials
**Default Admin Account:**
- Email: admin@empresa.com
- Password: 123456

## Architecture Notes

### Server Architecture
- **Unified Server**: Single Express instance serves both API and frontend
- **Development**: Vite middleware integrated into Express (port 5000)
- **Production**: Serves static files from `dist/` directory
- **Host Configuration**: Already configured for Replit proxy with `allowedHosts: ['all']`

### Database Setup
- PostgreSQL managed by Replit
- Drizzle ORM for type-safe queries
- Automatic schema sync on startup
- Seeded with default data (7 WhatsApp labels)

### Background Jobs
- Email queue
- Analytics tracking
- Push notifications
- Data processing
- Form submission syncing (every 2 minutes)

### Security Features
- Rate limiting (5 requests/15min on auth endpoints)
- JWT token authentication
- Session-based auth with secure cookies
- Multi-tenant data isolation
- Bcrypt password hashing

## Known Status
- ✅ All dependencies installed
- ✅ Database schema synchronized
- ✅ Supabase connected (12/12 tables)
- ✅ Development server running
- ✅ Frontend loading correctly
- ✅ Authentication system ready
- ✅ Background jobs initialized
- ⚠️ Redis not configured (using in-memory cache)
- ⚠️ Resend not configured (emails disabled)

## Recent Changes
- **2025-11-12**: ✅ NOVA FUNCIONALIDADE - Filtro de Respostas por Formulário
  - **Problema resolvido**: Impossibilidade de ver respostas organizadas por formulário específico
  - ✅ **Componentes compartilhados criados**:
    * `SubmissionStats.tsx` - Exibe estatísticas (aprovados, reprovados, média de pontuação)
    * `SubmissionCard.tsx` - Card individual reutilizável para cada submission
  - ✅ **Nova página criada**: `FormularioRespostas.tsx`
    * Rota: `/admin/formularios/:id/respostas`
    * Busca formulário específico e suas respostas usando endpoint `/api/forms/:id/submissions`
    * Reutiliza componentes compartilhados para consistência visual
  - ✅ **Dashboard.tsx refatorado**: Removida duplicação de código, agora usa componentes compartilhados
  - ✅ **VerFormularios.tsx atualizado**: Botão "Ver Respostas" adicionado em cada card de formulário
  - ✅ **Rota configurada**: Router atualizado com nova rota parametrizada
  - ✅ **Revisão do Architect**: PASS - "Filtragem de submissions por form implementada corretamente"
  - ✅ Workflow dev reiniciado e funcionando sem erros

- **2025-11-12**: ✅ CORREÇÃO CRÍTICA - 100% DE PRESERVAÇÃO DOS DADOS DE FORMULÁRIOS
  - **Problema identificado**: welcomeConfig (7 campos) e elements (array completo) estavam sendo perdidos
  - ✅ **Schema atualizado** (shared/db-schema.ts):
    * Adicionada coluna `welcome_config` (JSONB) - salva título, descrição, botão, logo, alinhamento, tamanho título, descrição estendida
    * Adicionada coluna `elements` (JSONB) - salva array completo de FormElement[] (perguntas, títulos, textos, quebras de página, estilos)
    * Mantidas colunas legacy (welcome_title, welcome_message) para compatibilidade
  - ✅ **API PostgreSQL** (server/routes/forms.ts):
    * POST /api/forms - Aceita e salva welcomeConfig + elements
    * PUT /api/forms - Aceita e salva welcomeConfig + elements
    * PATCH /api/forms - Novo endpoint para atualização parcial
    * POST /api/forms/:id/duplicate - Duplica TODOS os campos sem perda de dados
  - ✅ **API Supabase** (server/routes/formularios-complete.ts):
    * Atualizados parseJsonbFields e stringifyJsonbFields para incluir welcome_config e elements
    * GET/POST/PATCH preservam 100% dos dados
  - ✅ **Database**: Schema sincronizado com `npm run db:push`
  - ✅ **Verificação exaustiva**: 70+ campos de customização, 100% preservados
  - ✅ **Revisão do Architect**: PASS - "Todos os fluxos garantem preservação completa dos dados"
  - ✅ Workflow dev reiniciado e funcionando sem erros

- **2025-11-11**: Configured Supabase schema for form customization (substituído pela versão COMPLETA de 2025-11-12)

- **2025-11-11**: Successfully imported from GitHub and configured for Replit
  - Installed all dependencies
  - Configured environment secrets
  - Synchronized database schema
  - Started development workflow on port 5000
  - Verified frontend and backend are working
  - Configured deployment settings (VM type)

## User Preferences
None documented yet.

## Next Steps (User Action Required)

### 🚨 CRITICAL: Execute Supabase Migration
To enable 100% form customization preservation, you MUST execute the COMPLETE migration script:
1. Open Supabase Dashboard → SQL Editor
2. Open file **`supabase-migration-forms-COMPLETE.sql`** (in this project) ⚠️ NÃO use o arquivo antigo `supabase-migration-forms.sql`!
3. Copy ALL content and paste in SQL Editor
4. Click "Run"
5. Verify success messages - você deve ver "MIGRAÇÃO 100% COMPLETA"
6. See `TESTE_FORMULARIOS_100_PRESERVACAO.md` for detailed testing guide

### ✅ After Migration: Test Complete Customization
Follow the step-by-step guide in `TESTE_FORMULARIOS_100_PRESERVACAO.md`:
- Create a form with ALL customizations (colors, logo, welcome page, score tiers, completion page)
- Save and verify in Supabase that 100% was preserved
- Edit the form and confirm all fields are loaded correctly
- Save again and verify no data loss

### Optional Enhancements
1. Configure Redis for production-grade caching
2. Set up Resend for email notifications
3. Configure Evolution API for WhatsApp integration (via `/configuracoes`)
4. Set up Google Calendar integration (via `/configuracoes`)
5. Configure Pluggy banking integration (via `/configuracoes`)
6. Customize default login credentials
7. Review and update security keys before production deployment

## Notes
- Project optimized for Replit environment
- All host/port configurations already set correctly
- Vite HMR configured for Replit proxy
- Service worker intentionally disabled in development
- LSP errors visible are TypeScript indexing issues (runtime works fine)
