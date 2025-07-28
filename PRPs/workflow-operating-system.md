name: "Workflow Operating System PRP - Comprehensive SaaS Platform"
description: |

## Purpose
Complete implementation guide for a comprehensive workflow operating system that centralizes task, calendar, file, note, and communication management into a unified, agent-enhanced SaaS experience with modular architecture.

## Core Principles
1. **Context is King**: Include ALL necessary documentation, examples, and caveats
2. **Validation Loops**: Provide executable tests/lints the AI can run and fix
3. **Information Dense**: Use keywords and patterns from the codebase
4. **Progressive Success**: Start simple, validate, then enhance
5. **Global rules**: Be sure to follow all rules in CLAUDE.md

---

## Goal
Build a comprehensive workflow operating system for professionals and teams as a modular SaaS platform. Features include file management, project/task management, calendar sync, AI-enhanced notes, email automation, employee training, and custom agent workflows.

## Why
- **Business value**: Unified workflow platform eliminates context switching and increases productivity
- **Integration**: All features work together with shared data and agent automation
- **Problems solved**: Fragmented tools, manual workflows, lack of intelligent automation
- **Users**: Knowledge workers, teams, enterprises needing integrated workflow solutions

## What
A Next.js-based modular SaaS platform with independent but interconnected features. Each module supports agent automation via Flowise/n8n integration, with comprehensive observability through Langfuse.

### Success Criteria
- [ ] Users can manage files, tasks, calendar, notes, and email from unified interface
- [ ] Each feature module can be deployed independently but works seamlessly together
- [ ] Agent workflows can automate tasks across all modules with proper permissions
- [ ] Employee training converts videos to structured learning paths with tracking
- [ ] Multi-tenant architecture supports teams and organizations
- [ ] Self-hosted deployment works with Ollama and Open WebUI environments
- [ ] Comprehensive observability and tracing for all AI/agent operations

## All Needed Context

### Documentation & References (list all context needed to implement the feature)
```yaml
# MUST READ - Include these in your context window
- url: https://huzaifa-saleem.medium.com/building-a-multi-tenant-organization-platform-with-next-js-the-complete-guide-89e5e620aa00
  why: Multi-tenant Next.js SaaS architecture patterns with subdomain routing
  
- url: https://docs.flowiseai.com/using-flowise/agentflowv2
  why: AgentFlow V2 architecture for building custom agent workflows
  
- url: https://langfuse.com/docs/integrations/vercel-ai-sdk
  section: Next.js integration patterns and OpenTelemetry tracing
  critical: Essential for observability in agent workflows and LLM operations

- file: /root/context-engineering-intro/examples/cal.com/packages/
  why: Modular monorepo architecture with shared packages and feature modules
  
- file: /root/context-engineering-intro/examples/sb_notebooklm/src/components/
  why: Component structure for knowledge management and learning interfaces

- file: /root/context-engineering-intro/examples/inbox-zero/ARCHITECTURE.md
  why: Email automation architecture patterns and AI integration
  
- file: /root/context-engineering-intro/examples/spacedrive/core/src/api/
  why: File management API patterns and metadata handling

- url: https://docs.n8n.io/
  why: Workflow automation platform integration patterns
  
- url: https://neon.tech/docs
  why: Serverless PostgreSQL for multi-tenant data architecture
  
- url: https://qdrant.tech/documentation/
  why: Vector database for AI-enhanced search and embeddings
  
- url: https://supabase.com/docs/guides/storage
  why: File storage and real-time features for collaborative editing
```

### Current Codebase tree (run `tree` in the root of the project) to get an overview of the codebase
```bash
context-engineering-intro/
├── CLAUDE.md                    # Updated project rules for modular SaaS
├── INITIAL.md                   # Comprehensive workflow OS specification  
├── PRPs/
│   └── templates/
│       └── prp_base.md         # PRP template structure
├── examples/                    # Reference implementations
│   ├── cal.com/                # Calendar/scheduling SaaS patterns
│   │   └── packages/           # Modular package architecture
│   ├── spacedrive/             # File management and metadata systems
│   ├── sb_notebooklm/          # Knowledge management and learning
│   ├── inbox-zero/             # Email automation and AI workflows
│   └── AppFlowy/               # Workspace and document collaboration
└── use-cases/                  # Template generators and patterns
```

### Desired Codebase tree with files to be added and responsibility of file
```bash
apps/
├── web/                        # Main Next.js application
│   ├── app/                    # Next.js App Router structure
│   │   ├── (auth)/             # Authentication pages
│   │   │   ├── login/page.tsx
│   │   │   ├── register/page.tsx
│   │   │   └── layout.tsx
│   │   ├── (site)/             # Marketing/landing pages
│   │   │   ├── page.tsx        # Landing page
│   │   │   ├── pricing/page.tsx
│   │   │   └── layout.tsx
│   │   ├── dashboard/          # Main application dashboard
│   │   │   ├── page.tsx        # Unified dashboard view
│   │   │   ├── files/          # File management module
│   │   │   ├── tasks/          # Project & task management
│   │   │   ├── calendar/       # Calendar integration
│   │   │   ├── notes/          # AI-enhanced notes
│   │   │   ├── inbox/          # Email management
│   │   │   ├── training/       # Employee training
│   │   │   ├── agents/         # Agent management
│   │   │   └── layout.tsx      # Dashboard layout
│   │   └── api/                # API routes
│   │       ├── auth/           # Authentication endpoints
│   │       ├── files/          # File operations
│   │       ├── tasks/          # Task CRUD operations
│   │       ├── calendar/       # Calendar sync endpoints
│   │       ├── notes/          # Note operations with AI
│   │       ├── inbox/          # Email processing
│   │       ├── training/       # Training content processing
│   │       ├── agents/         # Agent workflow triggers
│   │       └── webhooks/       # External service webhooks
│   ├── components/             # React components
│   │   ├── ui/                 # Shared UI components (shadcn/ui)
│   │   ├── layout/             # Layout components
│   │   ├── shared/             # Cross-module shared components
│   │   ├── files/              # File management components
│   │   ├── tasks/              # Task management components
│   │   ├── calendar/           # Calendar components
│   │   ├── notes/              # Note editing components
│   │   ├── inbox/              # Email interface components
│   │   ├── training/           # Training interface components
│   │   └── agents/             # Agent configuration components
│   ├── hooks/                  # Custom React hooks
│   │   ├── use-auth.ts         # Authentication state
│   │   ├── use-files.ts        # File operations
│   │   ├── use-tasks.ts        # Task management
│   │   ├── use-calendar.ts     # Calendar integration
│   │   ├── use-notes.ts        # Note operations
│   │   ├── use-inbox.ts        # Email operations
│   │   ├── use-training.ts     # Training content
│   │   └── use-agents.ts       # Agent workflow management
│   ├── lib/                    # Utility functions and services
│   │   ├── auth/               # Authentication logic
│   │   ├── files/              # File management services
│   │   ├── tasks/              # Task business logic
│   │   ├── calendar/           # Calendar integration services
│   │   ├── notes/              # Note processing and AI
│   │   ├── inbox/              # Email processing logic
│   │   ├── training/           # Training content processing
│   │   ├── agents/             # Agent workflow integration
│   │   ├── ai/                 # AI service integrations
│   │   ├── storage/            # File storage adapters
│   │   ├── db/                 # Database utilities
│   │   └── utils/              # Shared utilities
│   └── middleware.ts           # Multi-tenant routing and auth
├── agent/                      # Optional agent service (if needed)
│   ├── workflows/              # Flowise/n8n workflow definitions
│   ├── integrations/           # External service connectors
│   └── observability/          # Langfuse tracing setup
packages/                       # Shared packages (monorepo)
├── ui/                         # Shared UI components
├── types/                      # TypeScript type definitions
├── config/                     # Shared configurations
├── db/                         # Database schemas and utilities
├── auth/                       # Authentication utilities
├── ai/                         # AI service integrations
└── observability/              # Langfuse and telemetry
prisma/
├── schema.prisma               # Multi-tenant database schema
└── migrations/                 # Database migration files
public/                         # Static assets
├── images/                     # Application images
└── icons/                      # Feature module icons
```

### Known Gotchas of our codebase & Library Quirks
```typescript
// CRITICAL: Multi-tenant architecture requires proper tenant isolation
// Example: Always include tenantId in database queries and middleware checks

// CRITICAL: Flowise AgentFlow V2 uses explicit workflow orchestration
// Example: Design workflows with granular, standalone nodes, not external frameworks

// CRITICAL: Langfuse requires OpenTelemetry instrumentation for Next.js
// Example: Configure @vercel/otel and LangfuseExporter in instrumentation.ts

// CRITICAL: Next.js App Router middleware runs on every request
// Example: Optimize tenant detection for performance, use edge runtime

// CRITICAL: Modular architecture must maintain clear boundaries
// Example: Each module exports standardized interfaces, no direct cross-imports

// CRITICAL: Agent workflows need proper permission scoping
// Example: Pass tenant context and user permissions to all agent operations

// CRITICAL: Use Zod for all API and agent data validation
// Example: Define schemas for inter-module communication and external APIs
```

## Implementation Blueprint

### Data models and structure

Create the core data models to ensure type safety and multi-tenant consistency:

```typescript
// Prisma schema for multi-tenant workflow OS
model Tenant {
  id          String   @id @default(cuid())
  name        String
  subdomain   String   @unique
  plan        String   // 'free' | 'pro' | 'enterprise'
  settings    Json?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  
  // Relations
  users       User[]
  files       File[]
  projects    Project[]
  tasks       Task[]
  calendars   Calendar[]
  notes       Note[]
  emails      Email[]
  trainings   Training[]
  agents      Agent[]
  
  @@index([subdomain])
}

model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String?
  role      String   // 'owner' | 'admin' | 'member' | 'viewer'
  tenantId  String
  
  tenant    Tenant   @relation(fields: [tenantId], references: [id], onDelete: Cascade)
  
  // Feature relations
  tasks     Task[]
  notes     Note[]
  trainings UserTraining[]
  
  @@index([tenantId, email])
}

model File {
  id          String   @id @default(cuid())
  filename    String
  path        String
  mimeType    String
  fileSize    BigInt
  checksum    String
  metadata    Json?
  tags        String[]
  tenantId    String
  
  tenant      Tenant   @relation(fields: [tenantId], references: [id], onDelete: Cascade)
  
  // Cross-module relations
  taskFiles   TaskFile[]
  noteFiles   NoteFile[]
  
  @@index([tenantId, mimeType])
  @@index([tags], type: Gin)
}

model Project {
  id          String   @id @default(cuid())
  name        String
  description String?
  status      String   // 'active' | 'completed' | 'archived'
  tenantId    String
  
  tenant      Tenant   @relation(fields: [tenantId], references: [id], onDelete: Cascade)
  tasks       Task[]
  
  @@index([tenantId, status])
}

model Task {
  id          String   @id @default(cuid())
  title       String
  description String?
  status      String   // 'todo' | 'progress' | 'done'
  priority    String   // 'low' | 'medium' | 'high'
  dueDate     DateTime?
  projectId   String?
  assigneeId  String?
  tenantId    String
  
  tenant      Tenant     @relation(fields: [tenantId], references: [id], onDelete: Cascade)
  project     Project?   @relation(fields: [projectId], references: [id])
  assignee    User?      @relation(fields: [assigneeId], references: [id])
  files       TaskFile[]
  
  @@index([tenantId, status, dueDate])
}

model Note {
  id          String     @id @default(cuid())
  title       String
  content     String     // Markdown content
  embedding   Unsupported("vector")?  // Vector embeddings for AI search
  userId      String
  tenantId    String
  
  tenant      Tenant     @relation(fields: [tenantId], references: [id], onDelete: Cascade)
  user        User       @relation(fields: [userId], references: [id])
  files       NoteFile[]
  
  @@index([tenantId, userId])
  @@index([embedding], type: Gin)
}

model Agent {
  id          String   @id @default(cuid())
  name        String
  description String?
  flowiseId   String?  // Flowise workflow ID
  n8nId       String?  // n8n workflow ID
  config      Json     // Agent configuration
  isActive    Boolean  @default(true)
  tenantId    String
  
  tenant      Tenant   @relation(fields: [tenantId], references: [id], onDelete: Cascade)
  
  @@index([tenantId, isActive])
}
```

### List of tasks to be completed to fulfill the PRP in the order they should be completed

```yaml
Task 1: Setup Multi-Tenant Database Schema and Authentication
  CREATE prisma/schema.prisma:
    - MIRROR pattern from: examples/cal.com/packages/prisma/schema.prisma
    - ADD multi-tenant models with proper cascading and indexing
    - INCLUDE GIN indexes for JSON and vector fields
    - PRESERVE Prisma v5 syntax and PostgreSQL compatibility
  
  CREATE lib/auth/:
    - IMPLEMENT tenant-aware authentication
    - ADD middleware for tenant detection via subdomain
    - INCLUDE role-based access control

Task 2: Create Modular Package Architecture
  CREATE packages/:
    - MIRROR pattern from: examples/cal.com/packages/
    - CREATE shared UI, types, config, auth packages
    - IMPLEMENT standardized module interfaces
    - ADD cross-module communication patterns

Task 3: Implement File Management Module
  CREATE app/dashboard/files/:
    - MIRROR pattern from: examples/spacedrive/interface/
    - IMPLEMENT file upload, preview, and organization
    - ADD multi-storage adapter support (Supabase, MinIO)
    - INCLUDE tagging and metadata extraction

Task 4: Build Project & Task Management
  CREATE app/dashboard/tasks/:
    - IMPLEMENT project hierarchy and task assignment
    - ADD file attachment and note linking
    - INCLUDE Kanban and list views
    - INTEGRATE with calendar for deadline tracking

Task 5: Create Calendar Integration Module
  CREATE app/dashboard/calendar/:
    - IMPLEMENT multi-calendar sync (Google, Outlook, CalDAV)
    - ADD meeting and task deadline visualization
    - INCLUDE availability management
    - INTEGRATE with task due dates and project timelines

Task 6: Build AI-Enhanced Notes System
  CREATE app/dashboard/notes/:
    - MIRROR pattern from: examples/sb_notebooklm/src/components/notebook/
    - IMPLEMENT rich text editor with AI assistance
    - ADD vector embeddings for intelligent search
    - INCLUDE file and task linking capabilities

Task 7: Implement Email Inbox Management
  CREATE app/dashboard/inbox/:
    - MIRROR pattern from: examples/inbox-zero/apps/web/app/(app)/
    - IMPLEMENT email automation and AI categorization
    - ADD attachment processing and filing
    - INCLUDE task creation from emails

Task 8: Create Employee Training Module
  CREATE app/dashboard/training/:
    - IMPLEMENT YouTube video processing and conversion
    - ADD structured learning paths with progress tracking
    - INCLUDE embedded quizzes and note-taking
    - INTEGRATE with file system for training materials

Task 9: Build Agent Management System
  CREATE app/dashboard/agents/:
    - IMPLEMENT Flowise AgentFlow V2 integration
    - ADD n8n workflow automation triggers
    - INCLUDE agent permission scoping and security
    - CREATE agent workflow builder interface

Task 10: Implement Langfuse Observability
  CREATE lib/observability/:
    - IMPLEMENT OpenTelemetry instrumentation
    - ADD LangfuseExporter configuration
    - INCLUDE agent workflow tracing
    - CREATE observability dashboard

Task 11: Create Unified Dashboard
  CREATE app/dashboard/page.tsx:
    - IMPLEMENT cross-module activity feed
    - ADD performance metrics and insights
    - INCLUDE agent automation status
    - CREATE customizable widget layout

Task 12: Build Multi-Tenant Infrastructure
  CREATE middleware.ts:
    - IMPLEMENT subdomain-based tenant routing
    - ADD tenant context injection
    - INCLUDE performance optimization
    - CREATE tenant isolation security
```

### Per task pseudocode as needed added to each task

```typescript
// Task 1: Multi-Tenant Authentication
export async function middleware(request: NextRequest) {
  // PATTERN: Extract tenant from subdomain (see multi-tenant guide)
  const url = request.nextUrl.clone()
  const hostname = request.headers.get('host') || ''
  const subdomain = hostname.split('.')[0]
  
  // GOTCHA: Handle localhost development environment
  if (hostname.includes('localhost')) {
    // Use path-based tenant detection for development
    const tenant = url.pathname.split('/')[1]
    if (tenant && tenant !== 'api') {
      url.pathname = `/dashboard${url.pathname}`
      return NextResponse.rewrite(url)
    }
  }
  
  // CRITICAL: Validate tenant exists and is active
  const tenant = await db.tenant.findUnique({
    where: { subdomain },
    select: { id: true, plan: true }
  })
  
  if (!tenant) {
    return NextResponse.redirect(new URL('/not-found', request.url))
  }
  
  // PATTERN: Inject tenant context into headers
  const response = NextResponse.next()
  response.headers.set('x-tenant-id', tenant.id)
  return response
}

// Task 9: Agent Management
async function createAgentWorkflow(agentConfig: AgentConfig, tenantId: string) {
  // PATTERN: Validate agent permissions (see CLAUDE.md)
  const permissions = await validateAgentPermissions(agentConfig, tenantId)
  
  // GOTCHA: Flowise V2 requires explicit workflow orchestration
  const flowiseWorkflow = {
    nodes: [
      {
        type: 'trigger',
        data: { 
          permissions: permissions.scoped,
          tenantId: tenantId
        }
      },
      {
        type: 'processor',
        data: {
          // CRITICAL: Use granular, standalone nodes
          modules: agentConfig.enabledModules,
          actions: agentConfig.allowedActions
        }
      }
    ],
    connections: agentConfig.workflow
  }
  
  // PATTERN: Create workflow in Flowise with proper error handling
  try {
    const workflow = await flowiseAPI.createWorkflow(flowiseWorkflow)
    
    // CRITICAL: Store agent with tenant isolation
    const agent = await db.agent.create({
      data: {
        name: agentConfig.name,
        flowiseId: workflow.id,
        config: agentConfig,
        tenantId: tenantId
      }
    })
    
    // PATTERN: Setup Langfuse tracing for agent
    await setupAgentTracing(agent.id, workflow.id)
    
    return agent
  } catch (error) {
    // PATTERN: Proper error handling and cleanup
    await cleanupFailedAgent(agentConfig)
    throw new AgentCreationError('Failed to create agent workflow', error)
  }
}

// Task 10: Langfuse Observability
export function registerLangfuse() {
  // PATTERN: Configure OpenTelemetry for Next.js (see Langfuse docs)
  const sdk = new NodeSDK({
    resource: new Resource({
      [SemanticResourceAttributes.SERVICE_NAME]: 'workflow-os',
      [SemanticResourceAttributes.SERVICE_VERSION]: '1.0.0',
    }),
    instrumentations: [
      new getNodeAutoInstrumentations({
        '@opentelemetry/instrumentation-fs': { enabled: false }
      })
    ],
    traceExporter: new LangfuseExporter({
      secretKey: process.env.LANGFUSE_SECRET_KEY,
      publicKey: process.env.LANGFUSE_PUBLIC_KEY,
      baseUrl: process.env.LANGFUSE_BASE_URL
    })
  })
  
  // CRITICAL: Initialize SDK before importing other modules
  sdk.start()
  
  // GOTCHA: Force flush for serverless environments
  process.on('SIGTERM', async () => {
    await sdk.shutdown()
  })
}
```

### Integration Points
```yaml
DATABASE:
  - migration: "Create multi-tenant schema with proper indexes and constraints"
  - indexes: "CREATE INDEX CONCURRENTLY idx_tenant_isolation ON files(tenant_id, created_at DESC)"
  
CONFIG:
  - add to: .env.local
  - pattern: "FLOWISE_API_URL=http://flowise:3000"
  - pattern: "N8N_WEBHOOK_URL=https://n8n.domain.com/webhook"
  - pattern: "LANGFUSE_SECRET_KEY=sk_..."
  
ROUTES:
  - add to: app/api/
  - pattern: "Tenant-aware API routes with proper isolation"
  
MIDDLEWARE:
  - create: middleware.ts
  - pattern: "Multi-tenant routing and authentication"
  
AGENTS:
  - create: app/agents/
  - pattern: "Flowise and n8n workflow integration"
```

## Validation Loop

### Level 1: Syntax & Style
```bash
# Run these FIRST - fix any errors before proceeding
npm run lint                     # ESLint checking with updated rules
npm run type-check              # TypeScript checking for modular architecture
npm run format                  # Prettier formatting
npm run test:unit               # Unit tests for each module

# Expected: No errors. If errors, READ the error and fix.
```

### Level 2: Integration Tests for each module
```typescript
// CREATE __tests__/modules/ with integration tests:
describe('Workflow OS Integration', () => {
  test('multi-tenant isolation works', async () => {
    const tenant1 = await createTestTenant('tenant1')
    const tenant2 = await createTestTenant('tenant2')
    
    const file1 = await uploadFile(tenant1.id, 'test.txt')
    const files2 = await getFiles(tenant2.id)
    
    expect(files2).not.toContainEqual(expect.objectContaining({ id: file1.id }))
  })
  
  test('cross-module integration works', async () => {
    const project = await createProject('Test Project')
    const task = await createTask({ projectId: project.id, title: 'Test Task' })
    const file = await uploadFile('document.pdf')
    
    await attachFileToTask(task.id, file.id)
    const linkedNote = await createNoteFromTask(task.id)
    
    expect(linkedNote.content).toContain(task.title)
    expect(linkedNote.files).toContainEqual(file)
  })
  
  test('agent workflow executes with proper permissions', async () => {
    const agent = await createAgent({
      name: 'File Organizer',
      modules: ['files', 'tasks'],
      actions: ['read', 'organize']
    })
    
    const result = await triggerAgentWorkflow(agent.id, {
      trigger: 'file_uploaded',
      fileId: 'test-file'
    })
    
    expect(result.success).toBe(true)
    expect(result.actions).toContain('file_organized')
  })
  
  test('observability captures all operations', async () => {
    const traceId = await startTrace('test-operation')
    
    await uploadFile('test.txt')
    await createTask('Test from file')
    await triggerAgent('auto-organizer')
    
    await endTrace(traceId)
    
    const traces = await getLangfuseTraces(traceId)
    expect(traces.spans).toHaveLength(3)
    expect(traces.spans.map(s => s.name)).toEqual([
      'file_upload', 'task_creation', 'agent_execution'
    ])
  })
})
```

```bash
# Run and iterate until passing:
npm run test:integration
# If failing: Read error, understand root cause, fix code, re-run
```

### Level 3: End-to-End Test
```bash
# Start all services
docker-compose up -d postgres redis flowise n8n langfuse
npm run dev

# Test multi-tenant access
curl -H "Host: tenant1.localhost:3000" http://localhost:3000/api/health
# Expected: {"status": "ok", "tenant": "tenant1"}

# Test file upload and cross-module integration
curl -X POST -H "Host: tenant1.localhost:3000" \
  -F "file=@test.pdf" \
  http://localhost:3000/api/files/upload
# Expected: {"success": true, "file": {...}, "integrations": {...}}

# Test agent workflow trigger
curl -X POST -H "Host: tenant1.localhost:3000" \
  -H "Content-Type: application/json" \
  -d '{"workflowId": "auto-organizer", "trigger": "manual"}' \
  http://localhost:3000/api/agents/trigger
# Expected: {"success": true, "executionId": "...", "traceId": "..."}

# If error: Check logs in Langfuse dashboard and application logs
```

## Final validation Checklist
- [ ] All tests pass: `npm run test`
- [ ] No linting errors: `npm run lint`
- [ ] No type errors: `npm run type-check`
- [ ] Multi-tenant isolation works: Users cannot access other tenants' data
- [ ] All modules integrate properly: Files link to tasks, tasks to calendar, etc.
- [ ] Agent workflows execute with proper permissions and tracing
- [ ] Employee training converts videos and tracks progress
- [ ] Email automation processes and files attachments correctly
- [ ] Calendar sync works with external providers
- [ ] AI-enhanced notes provide intelligent search and linking
- [ ] Observability captures all operations in Langfuse
- [ ] Self-hosted deployment works with all external services
- [ ] Performance acceptable: Dashboard loads in <2s with 1000+ items per module

---

## Anti-Patterns to Avoid
- ❌ Don't create tight coupling between modules - use standardized interfaces
- ❌ Don't skip tenant isolation - always include tenantId in queries
- ❌ Don't ignore agent permissions - scope all workflows to tenant/user context
- ❌ Don't hardcode service URLs - use environment configuration
- ❌ Don't skip observability - instrument all AI and agent operations
- ❌ Don't create monolithic components - keep modules independently deployable
- ❌ Don't ignore multi-tenant security - validate tenant access on every operation