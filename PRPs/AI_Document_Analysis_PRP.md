name: "AI-Powered Document Analysis & Report Generation System for SaaS Starterkit"
description: |

## Purpose
Build a sophisticated multi-agent AI system that enables SaaS users to upload documents, get comprehensive analysis, and automatically generate professional reports with insights, summaries, and actionable recommendations. This feature will demonstrate advanced multi-agent patterns while providing significant business value to the existing SaaS platform.

## Core Principles
1. **Context is King**: Include ALL necessary documentation, examples, and caveats
2. **Validation Loops**: Provide executable tests/lints the AI can run and fix
3. **Information Dense**: Use keywords and patterns from the SaaS codebase
4. **Progressive Success**: Start simple, validate, then enhance
5. **SaaS Integration**: Follow established patterns from the existing codebase

---

## Goal
Create a production-ready multi-agent document analysis system where users can upload documents (PDF, DOCX, TXT), receive AI-powered analysis through multiple specialized agents (Content Analyzer, Insight Generator, Report Writer), and download professional reports. The system should integrate seamlessly with the existing Next.js 15 + Clerk + Stripe + Prisma architecture.

## Why
- **Business value**: Transforms document analysis into a premium SaaS feature
- **Integration**: Demonstrates advanced multi-agent patterns within existing SaaS architecture
- **Problems solved**: Automates time-consuming document analysis and report generation workflows
- **Revenue potential**: Creates a compelling premium feature for subscription upgrades

## What
A comprehensive document analysis platform where:
- Users upload documents through the dashboard
- Document Processor Agent extracts and preprocesses content
- Content Analyzer Agent performs semantic analysis and entity extraction
- Insight Generator Agent identifies patterns, trends, and recommendations
- Report Writer Agent creates professional, branded reports
- Users can download, share, and manage their analysis history

### Success Criteria
- [ ] Document upload system with file validation and storage
- [ ] Multi-agent pipeline processes documents end-to-end
- [ ] Professional PDF reports generated with branding and insights
- [ ] Integration with existing subscription system (premium feature)
- [ ] Real-time progress tracking and notifications
- [ ] Document history and analysis management
- [ ] All tests pass and code meets SaaS quality standards
- [ ] Proper error handling and user feedback

## All Needed Context

### Documentation & References
```yaml
# MUST READ - Include these in your context window
- file: /root/saas-starterkit-sb/CLAUDE.md
  why: Core SaaS development guidelines and architectural patterns
  
- file: /root/saas-starterkit-sb/src/app/dashboard/page.tsx
  why: Dashboard component patterns and layout structure
  
- file: /root/saas-starterkit-sb/src/components/ui/
  why: Established UI component patterns (shadcn/ui)
  
- file: /root/saas-starterkit-sb/prisma/schema.prisma
  why: Database schema patterns for new models
  
- file: /root/saas-starterkit-sb/src/app/api/webhooks/stripe/route.ts
  why: API route patterns and error handling
  
- file: /root/saas-starterkit-sb/src/lib/subscription.ts
  why: Subscription checking patterns for premium features
  
- url: https://ai.pydantic.dev/multi-agent-applications/
  why: Multi-agent system patterns for document processing
  
- url: https://docs.uploadthing.com/getting-started/appdir
  why: File upload handling in Next.js App Router
  
- url: https://pdfkit.org/docs/guide.pdf
  why: PDF generation patterns for report creation
  
- url: https://docs.anthropic.com/claude/docs/tool-use
  why: Claude AI integration patterns for analysis agents
```

### Current SaaS Codebase Overview
```bash
# Key existing patterns to follow:
src/
├── app/
│   ├── (auth)/              # Clerk authentication routes
│   ├── (site)/             # Public marketing pages  
│   ├── api/                # API routes (follow stripe webhook pattern)
│   └── dashboard/          # Protected dashboard pages
├── components/
│   ├── ui/                 # shadcn/ui components (use these!)
│   ├── layout/global/      # Marketing components
│   └── layout/private/     # Dashboard components
├── lib/
│   ├── prisma.ts          # Database client pattern
│   ├── subscription.ts    # Subscription logic (use for premium gating)
│   └── utils.ts           # Utilities (cn function, etc.)
└── middleware.ts          # Clerk auth middleware
```

### Desired Architecture Extension
```bash
# New files to be added following SaaS patterns:
src/
├── app/
│   ├── api/
│   │   ├── documents/
│   │   │   ├── upload/route.ts         # File upload API
│   │   │   ├── analyze/route.ts        # Document analysis trigger
│   │   │   ├── [id]/route.ts          # Document CRUD operations
│   │   │   └── [id]/download/route.ts  # Report download
│   │   └── agents/
│   │       ├── content-analyzer/route.ts
│   │       ├── insight-generator/route.ts
│   │       └── report-writer/route.ts
│   └── dashboard/
│       ├── documents/
│       │   ├── page.tsx               # Document management dashboard
│       │   ├── upload/page.tsx        # Upload interface
│       │   ├── [id]/page.tsx         # Document detail view
│       │   └── [id]/analysis/page.tsx # Analysis results
│       └── reports/
│           ├── page.tsx               # Report history
│           └── [id]/page.tsx         # Report viewer
├── components/
│   ├── documents/
│   │   ├── DocumentUpload.tsx         # File upload component
│   │   ├── DocumentList.tsx           # Document grid/list
│   │   ├── AnalysisProgress.tsx       # Real-time progress
│   │   └── ReportViewer.tsx          # PDF report display
│   └── agents/
│       ├── AgentStatus.tsx            # Multi-agent progress tracker
│       └── AnalysisResults.tsx        # Results visualization
├── lib/
│   ├── agents/
│   │   ├── document-processor.ts      # File processing agent
│   │   ├── content-analyzer.ts        # Text analysis agent
│   │   ├── insight-generator.ts       # Pattern detection agent
│   │   └── report-writer.ts          # Report generation agent
│   ├── document-storage.ts           # File storage utilities
│   ├── pdf-generator.ts              # Report PDF creation
│   └── analysis-queue.ts             # Background job processing
└── prisma/
    └── schema.prisma                  # Extended with Document models
```

### Known Gotchas & SaaS-Specific Patterns
```typescript
// CRITICAL: Follow existing SaaS patterns exactly
// CRITICAL: Use Clerk auth middleware for all protected routes
// CRITICAL: Check subscription status before premium features
// CRITICAL: Follow shadcn/ui component patterns
// CRITICAL: Use Prisma client from @/lib/prisma
// CRITICAL: Handle errors with proper user feedback
// CRITICAL: Use Next.js App Router patterns (no Pages Router)
// CRITICAL: Implement proper loading states and error boundaries
// CRITICAL: Follow established API route patterns from stripe webhook
// CRITICAL: Use TypeScript strictly - no any types
// CRITICAL: File uploads need proper validation and security
// CRITICAL: Multi-agent processing should be asynchronous with progress tracking
```

## Implementation Blueprint

### Data Models and Schema Extension

```typescript
// Extend prisma/schema.prisma following existing patterns
model Document {
  id          String   @id @default(uuid())
  userId      String
  fileName    String
  fileSize    Int
  fileType    String
  uploadPath  String
  status      DocumentStatus @default(UPLOADED)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  
  // Analysis results
  analyses    Analysis[]
  reports     Report[]
  
  // Relations
  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  @@index([userId])
  @@index([status])
}

model Analysis {
  id            String   @id @default(uuid())
  documentId    String
  agentType     AgentType
  status        AnalysisStatus @default(PENDING)
  input         Json?
  output        Json?
  processingTime Int?
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt
  
  document      Document @relation(fields: [documentId], references: [id], onDelete: Cascade)
  
  @@index([documentId])
}

model Report {
  id          String   @id @default(uuid())
  documentId  String
  title       String
  summary     String
  insights    Json
  pdfPath     String?
  status      ReportStatus @default(GENERATING)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  
  document    Document @relation(fields: [documentId], references: [id], onDelete: Cascade)
  
  @@index([documentId])
}

enum DocumentStatus {
  UPLOADED
  PROCESSING
  ANALYZED
  COMPLETED
  ERROR
}

enum AgentType {
  CONTENT_ANALYZER
  INSIGHT_GENERATOR
  REPORT_WRITER
}

enum AnalysisStatus {
  PENDING
  PROCESSING
  COMPLETED
  ERROR
}

enum ReportStatus {
  GENERATING
  COMPLETED
  ERROR
}

// Add to existing User model:
// documents   Document[]
```

### Task Implementation Breakdown

```yaml
Task 1: Database Schema Extension
CREATE prisma migration:
  - PATTERN: Follow existing schema.prisma patterns
  - Add Document, Analysis, Report models
  - Update User model with documents relation
  - Generate Prisma client

Task 2: File Upload Infrastructure
CREATE src/app/api/documents/upload/route.ts:
  - PATTERN: Follow existing API route patterns from stripe webhook
  - Use UploadThing or similar for secure file handling
  - Validate file types and sizes
  - Create Document record in database
  - Return upload status and document ID

Task 3: Document Dashboard Pages
CREATE src/app/dashboard/documents/:
  - PATTERN: Follow existing dashboard page structure
  - Use established layout patterns from dashboard/page.tsx
  - Implement shadcn/ui components consistently
  - Add subscription checks for premium features

Task 4: Multi-Agent Processing System
CREATE src/lib/agents/:
  - PATTERN: Follow Pydantic AI multi-agent patterns
  - Implement async processing pipeline
  - Handle agent dependencies and data flow
  - Store intermediate results in Analysis model

Task 5: Document Upload Component
CREATE src/components/documents/DocumentUpload.tsx:
  - PATTERN: Follow established component patterns
  - Use shadcn/ui Button, Input, Progress components
  - Implement drag-and-drop functionality
  - Real-time upload progress and validation

Task 6: Analysis Progress Tracking
CREATE src/components/documents/AnalysisProgress.tsx:
  - PATTERN: Use existing loading state patterns
  - Implement real-time WebSocket or polling updates
  - Visual progress indicator for multi-agent pipeline
  - Error handling and retry mechanisms

Task 7: PDF Report Generation
CREATE src/lib/pdf-generator.ts:
  - PATTERN: Server-side PDF generation
  - Include SaaS branding and professional styling
  - Structured report with insights and recommendations
  - Download endpoint following API patterns

Task 8: Premium Feature Gating
INTEGRATE src/lib/subscription.ts:
  - PATTERN: Follow existing subscription checking patterns
  - Gate document analysis behind premium subscription
  - Clear upgrade prompts for free tier users
  - Usage limits and quota tracking

Task 9: API Routes for CRUD Operations
CREATE src/app/api/documents/:
  - PATTERN: Follow RESTful patterns from existing APIs
  - Implement proper error handling and validation
  - Add pagination for document lists
  - Include proper TypeScript types

Task 10: Testing & Quality Assurance
CREATE tests/:
  - PATTERN: Mirror existing code structure
  - Test API routes, components, and agent integration
  - Mock external dependencies (file storage, AI services)
  - Ensure 80%+ test coverage
```

### Per Task Pseudocode & Implementation Patterns

```typescript
// Task 2: Document Upload API Route
// src/app/api/documents/upload/route.ts
export async function POST(request: Request) {
  try {
    // PATTERN: Follow stripe webhook authentication pattern
    const { user } = await auth();
    if (!user) {
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
    }

    // PATTERN: Check subscription like stripe webhook
    const subscription = await getUserSubscription(user.id);
    if (!subscription.isActive) {
      return NextResponse.json({ error: 'Premium subscription required' }, { status: 403 });
    }

    // PATTERN: File validation following security best practices
    const formData = await request.formData();
    const file = formData.get('file') as File;
    
    if (!file || !isValidFileType(file.type)) {
      return NextResponse.json({ error: 'Invalid file type' }, { status: 400 });
    }

    // PATTERN: Database operation using existing prisma client
    const document = await prisma.document.create({
      data: {
        userId: user.id,
        fileName: file.name,
        fileSize: file.size,
        fileType: file.type,
        uploadPath: uploadPath,
        status: 'UPLOADED'
      }
    });

    // PATTERN: Return structured response
    return NextResponse.json({ 
      success: true, 
      documentId: document.id 
    });
  } catch (error) {
    console.error('Document upload error:', error);
    return NextResponse.json(
      { error: 'Upload failed' },
      { status: 500 }
    );
  }
}

// Task 4: Multi-Agent Document Processing
// src/lib/agents/document-processor.ts
class DocumentProcessingPipeline {
  async processDocument(documentId: string): Promise<ProcessingResult> {
    // PATTERN: Update status tracking throughout pipeline
    await this.updateDocumentStatus(documentId, 'PROCESSING');
    
    try {
      // Agent 1: Content Extraction and Preprocessing
      const contentResult = await this.contentAnalyzer.analyze(documentId);
      await this.saveAnalysisResult(documentId, 'CONTENT_ANALYZER', contentResult);
      
      // Agent 2: Insight Generation (depends on content analysis)
      const insightResult = await this.insightGenerator.generate(contentResult);
      await this.saveAnalysisResult(documentId, 'INSIGHT_GENERATOR', insightResult);
      
      // Agent 3: Report Writing (depends on insights)
      const reportResult = await this.reportWriter.writeReport(insightResult);
      await this.saveAnalysisResult(documentId, 'REPORT_WRITER', reportResult);
      
      // Generate final PDF report
      const pdfPath = await this.generatePDFReport(documentId, reportResult);
      
      await this.updateDocumentStatus(documentId, 'COMPLETED');
      return { success: true, pdfPath };
    } catch (error) {
      await this.updateDocumentStatus(documentId, 'ERROR');
      throw error;
    }
  }
}

// Task 3: Document Dashboard Page
// src/app/dashboard/documents/page.tsx
export default function DocumentsPage() {
  // PATTERN: Follow existing dashboard page structure exactly
  return (
    <div className="max-w-6xl mx-auto w-full">
      {/* Header - PATTERN: Copy from existing dashboard pages */}
      <div className="flex flex-col md:flex-row md:items-center md:justify-between gap-2 mb-8">
        <h1 className="text-3xl font-bold text-foreground">Documents</h1>
        <Button className="flex items-center gap-2">
          <Upload className="h-5 w-5" />
          Upload Document
        </Button>
      </div>

      {/* Content Grid - PATTERN: Follow quick actions grid from dashboard */}
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        {documents.map((doc) => (
          <DocumentCard key={doc.id} document={doc} />
        ))}
      </div>
    </div>
  );
}
```

### Integration Points & SaaS Patterns

```yaml
AUTHENTICATION:
  - Use Clerk middleware patterns from existing codebase
  - Protect all dashboard routes with auth checks
  - Follow UserButton patterns for user management

SUBSCRIPTION_INTEGRATION:
  - Gate document analysis behind premium subscriptions
  - Use existing subscription.ts patterns
  - Clear upgrade CTAs for free tier users
  - Track usage against subscription limits

DATABASE_PATTERNS:
  - Follow existing Prisma schema patterns
  - Use proper indexes and relations
  - Implement soft deletes where appropriate
  - Follow existing error handling patterns

UI_CONSISTENCY:
  - Use established shadcn/ui component patterns
  - Follow existing button variants and styling
  - Maintain consistent color schemes and spacing
  - Use Lucide React icons throughout

API_PATTERNS:
  - Follow existing route.ts patterns from stripe webhook
  - Implement proper error handling and validation
  - Use NextResponse consistently
  - Add proper TypeScript types for all endpoints

DEPLOYMENT:
  - Follow existing Vercel deployment patterns
  - Environment variable management
  - Database migration handling
  - File storage configuration
```

## Validation Loop

### Level 1: SaaS Integration Validation
```bash
# Verify integration with existing SaaS patterns
npm run lint                    # ESLint compliance
npm run build                   # TypeScript compilation
npx prisma migrate dev          # Database schema validation
npx prisma generate             # Client generation

# Expected: No errors, follows existing patterns
```

### Level 2: Feature-Specific Testing
```typescript
// Test document upload integration
describe('Document Upload System', () => {
  it('should require authentication', async () => {
    const response = await fetch('/api/documents/upload', {
      method: 'POST',
      body: formData
    });
    expect(response.status).toBe(401);
  });

  it('should require premium subscription', async () => {
    // Mock free tier user
    const response = await uploadDocument(freeUser, validFile);
    expect(response.status).toBe(403);
    expect(response.body.error).toContain('Premium subscription required');
  });

  it('should process document through multi-agent pipeline', async () => {
    const document = await uploadDocument(premiumUser, validFile);
    const analysis = await waitForProcessing(document.id);
    
    expect(analysis.contentAnalysis).toBeDefined();
    expect(analysis.insights).toBeDefined();
    expect(analysis.report).toBeDefined();
  });
});

// Test subscription integration
describe('Premium Feature Gating', () => {
  it('should show upgrade prompt for free users', async () => {
    render(<DocumentsPage user={freeUser} />);
    expect(screen.getByText(/upgrade to premium/i)).toBeInTheDocument();
  });

  it('should allow document analysis for premium users', async () => {
    render(<DocumentsPage user={premiumUser} />);
    expect(screen.getByText(/upload document/i)).toBeInTheDocument();
  });
});
```

### Level 3: End-to-End Integration Test
```bash
# Test complete user workflow
1. Sign up new user → Free tier
2. Try to upload document → Should show upgrade prompt
3. Upgrade to premium → Stripe checkout flow
4. Upload valid document → Should process successfully
5. View analysis results → Should show all agent outputs
6. Download PDF report → Should generate branded report
7. Manage document history → Should show previous analyses

# Expected: Seamless integration with existing SaaS flow
```

## Final Validation Checklist
- [ ] All tests pass: `npm test`
- [ ] No linting errors: `npm run lint` 
- [ ] TypeScript compiles: `npm run build`
- [ ] Database migrations apply: `npx prisma migrate dev`
- [ ] File upload works with authentication
- [ ] Multi-agent pipeline processes documents
- [ ] Premium subscription gating works
- [ ] PDF reports generate with SaaS branding
- [ ] Dashboard integrates seamlessly with existing UI
- [ ] Real-time progress tracking works
- [ ] Error handling provides user feedback
- [ ] All components follow established patterns
- [ ] Mobile responsiveness maintained
- [ ] Dark mode support preserved

---

## SaaS-Specific Anti-Patterns to Avoid
- ❌ Don't bypass existing authentication patterns
- ❌ Don't ignore subscription checking for premium features
- ❌ Don't create inconsistent UI patterns
- ❌ Don't hardcode file paths or API endpoints
- ❌ Don't skip error handling and loading states
- ❌ Don't break existing dashboard navigation
- ❌ Don't ignore mobile responsiveness
- ❌ Don't create security vulnerabilities in file uploads
- ❌ Don't skip proper data validation
- ❌ Don't ignore existing TypeScript patterns

## Business Value Proposition
This feature transforms the SaaS platform by:
1. **Premium Feature Creation**: Compelling reason for subscription upgrades
2. **User Engagement**: Interactive document analysis increases platform stickiness  
3. **Market Differentiation**: AI-powered analysis sets apart from competitors
4. **Revenue Growth**: Clear premium feature with measurable value
5. **Platform Enhancement**: Demonstrates technical sophistication to users

## Confidence Score: 9/10

High confidence due to:
- Clear existing SaaS patterns to follow
- Well-established Next.js + Clerk + Prisma architecture
- Comprehensive component library (shadcn/ui) already in place
- Existing subscription system ready for feature gating
- Strong validation pipeline ensures quality integration

Minor uncertainty on optimal file storage solution choice, but multiple viable options available (UploadThing, AWS S3, etc.).