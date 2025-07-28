name: "Cross-Platform File Management Utility PRP"
description: |

## Purpose
Comprehensive implementation guide for a cross-platform file management utility that supports local and cloud storage, rich metadata, previews, tagging, search, and agent workflow integration.

## Core Principles
1. **Context is King**: Include ALL necessary documentation, examples, and caveats
2. **Validation Loops**: Provide executable tests/lints the AI can run and fix
3. **Information Dense**: Use keywords and patterns from the codebase
4. **Progressive Success**: Start simple, validate, then enhance
5. **Global rules**: Be sure to follow all rules in CLAUDE.md

---

## Goal
Build a cross-platform file management utility as part of a broader workflow operating system. The component allows users to browse, tag, search, and sync files across local and cloud storage, and integrate files into notes, tasks, and agents.

## Why
- **Business value**: Central file management reduces workflow friction and increases productivity
- **Integration**: Files become first-class citizens in knowledge workflows and agent processes  
- **Problems solved**: Fragmented file storage, lack of metadata/search, no agent integration
- **Users**: Knowledge workers, researchers, content creators, development teams

## What
A React-based file management interface with drag-drop, virtualized grids, rich previews, tagging, and intelligent search. Backend supports multiple storage adapters with unified metadata layer and queue-based processing.

### Success Criteria
- [ ] Users can browse files across local/cloud storage with rich previews
- [ ] Tagging and metadata search works across all file types  
- [ ] Files can be embedded/referenced in notes and agent workflows
- [ ] Preview generation works for images, videos, documents, code
- [ ] Permissions and sharing controls protect sensitive files
- [ ] Agent workflows can access scoped file data with proper security

## All Needed Context

### Documentation & References (list all context needed to implement the feature)
```yaml
# MUST READ - Include these in your context window
- url: https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes
  why: File API routing patterns for handling file operations and uploads
  
- url: https://www.prisma.io/docs/orm/prisma-schema/data-model/indexes  
  why: PostgreSQL indexing strategies for file metadata and search optimization
  
- url: https://supabase.com/docs/guides/storage/uploads/standard-uploads
  section: Standard uploads and preview generation patterns
  critical: Built-in image optimization and CDN serving for file previews

- file: /root/context-engineering-intro/examples/spacedrive/core/src/api/files.rs
  why: File metadata API patterns and database integration from production file manager
  
- file: /root/context-engineering-intro/examples/Files/src/Files.App/Services  
  why: Windows file manager service patterns for adapters and metadata handling

- file: /root/context-engineering-intro/examples/sb_notebooklm/src/hooks/useFileUpload.tsx
  why: React file upload hook patterns with Supabase integration
  
- file: /root/context-engineering-intro/examples/inbox-zero/apps/web/utils/actions
  why: Next.js server action patterns for file operations and processing queues

- url: https://min.io/docs/minio
  why: S3-compatible storage adapter implementation
  
- url: https://docs.coolify.io/
  why: Self-hosted infrastructure patterns for file processing services
```

### Current Codebase tree (run `tree` in the root of the project) to get an overview of the codebase
```bash
context-engineering-intro/
├── CLAUDE.md                    # Project rules and conventions
├── INITIAL.md                   # Feature specification  
├── PRPs/
│   └── templates/
│       └── prp_base.md         # PRP template structure
├── examples/                    # Reference implementations
│   ├── Files/                  # Windows file manager (C#/.NET)
│   ├── spacedrive/             # Rust/React file management platform
│   ├── sb_notebooklm/          # React file upload/processing
│   ├── inbox-zero/             # Next.js file attachment handling
│   └── cal.com/                # File management in scheduling context
└── use-cases/                  # Template generators and patterns
```

### Desired Codebase tree with files to be added and responsibility of file
```bash
src/
├── components/                  # React components
│   ├── FileManager/
│   │   ├── FileGrid.tsx        # Virtualized file grid with drag-drop
│   │   ├── FilePreview.tsx     # Rich preview component for all file types
│   │   ├── FileUpload.tsx      # Drag-drop upload with progress
│   │   ├── TagManager.tsx      # File tagging and organization
│   │   └── SearchBar.tsx       # Intelligent file search with filters
│   └── FileManager.tsx         # Main file manager component
├── lib/
│   ├── storage/                # Storage adapter layer
│   │   ├── types.ts           # Storage interface definitions
│   │   ├── local.ts           # Local filesystem adapter
│   │   ├── supabase.ts        # Supabase storage adapter
│   │   ├── s3.ts              # S3-compatible adapter (MinIO)
│   │   └── index.ts           # Adapter factory and manager
│   ├── metadata/              # File metadata processing
│   │   ├── extractor.ts       # Extract metadata from files
│   │   ├── indexer.ts         # Search indexing
│   │   └── embeddings.ts      # Vector embeddings for content search
│   ├── preview/               # Preview generation
│   │   ├── image.ts           # Image thumbnails and optimization
│   │   ├── video.ts           # Video thumbnails and metadata
│   │   ├── document.ts        # PDF/document preview generation
│   │   └── code.ts            # Code file syntax highlighting
│   ├── queue/                 # Background processing
│   │   ├── preview-queue.ts   # Preview generation queue
│   │   ├── metadata-queue.ts  # Metadata extraction queue
│   │   └── sync-queue.ts      # File sync operations
│   └── permissions/           # File access control
│       ├── acl.ts             # Access control lists
│       └── sharing.ts         # File sharing and permissions
├── pages/api/                 # Next.js API routes
│   └── files/
│       ├── upload.ts          # File upload endpoint
│       ├── [id]/
│       │   ├── metadata.ts    # File metadata operations
│       │   ├── preview.ts     # Preview generation
│       │   └── download.ts    # Secure file download
│       └── search.ts          # File search API
├── prisma/
│   └── schema.prisma          # Database schema with file metadata
├── workers/                   # Web workers for heavy processing
│   ├── preview-generator.ts   # Thumbnail/preview generation
│   ├── metadata-extractor.ts  # File analysis and metadata
│   └── search-indexer.ts      # Search index updates
└── types/
    ├── file.ts                # File type definitions
    ├── storage.ts             # Storage type definitions
    └── metadata.ts            # Metadata type definitions
```

### Known Gotchas of our codebase & Library Quirks
```typescript
// CRITICAL: Supabase storage requires signed URLs for private files
// Example: Use createSignedUrl() for secure file access, expires in 1 hour by default

// CRITICAL: Next.js API routes have 4MB body limit by default
// Example: Use streaming uploads for large files, configure bodyParser: false

// CRITICAL: Prisma requires unique identifiers for all models
// Example: Files need either @id, @@id, @unique, or @@unique attributes

// CRITICAL: HeadlessUI requires explicit accessibility props
// Example: Always provide aria-label, role, and keyboard navigation

// CRITICAL: Web workers cannot access DOM or React context
// Example: Pass data via postMessage, use dedicated worker threads for heavy processing

// CRITICAL: We use Next.js App Router (not Pages Router)
// Example: API routes are in app/api/ not pages/api/, use Route Handlers pattern
```

## Implementation Blueprint

### Data models and structure

Create the core data models to ensure type safety and consistency:

```typescript
// Prisma schema for file metadata
model File {
  id          String   @id @default(cuid())
  filename    String
  originalName String
  path        String   @unique
  mimeType    String
  fileSize    BigInt
  checksum    String   @unique  // SHA-256 hash for deduplication
  storageType String   // 'local' | 'supabase' | 's3'
  storageUrl  String?  // Storage-specific URL/path
  
  // Metadata
  metadata    Json?    // File-specific metadata (EXIF, etc.)
  preview     Json?    // Preview URLs and metadata
  tags        String[] // User-defined tags
  
  // Timestamps
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  
  // Relations
  permissions FilePermission[]
  
  // Indexes for performance
  @@index([mimeType, fileSize])
  @@index([tags], type: Gin)
  @@index([metadata], type: Gin)
  @@index([createdAt(sort: Desc)])
  @@index([filename, mimeType])
}

model FilePermission {
  id       String @id @default(cuid())
  fileId   String
  userId   String
  role     String // 'owner' | 'editor' | 'viewer'
  
  file     File   @relation(fields: [fileId], references: [id], onDelete: Cascade)
  
  @@unique([fileId, userId])
}
```

### List of tasks to be completed to fulfill the PRP in the order they should be completed

```yaml
Task 1: Setup Database Schema and Storage Types
  CREATE prisma/schema.prisma:
    - MIRROR pattern from: examples/spacedrive/core/prisma/schema.prisma
    - ADD File and FilePermission models with proper indexing
    - INCLUDE GIN indexes for JSON and array fields
    - PRESERVE Prisma v5 syntax and PostgreSQL compatibility

Task 2: Create Storage Adapter Interface
  CREATE src/lib/storage/types.ts:
    - DEFINE IStorageAdapter interface with upload/download/delete methods
    - INCLUDE progress tracking and error handling
    - MIRROR pattern from: examples/Files/src/Files.Core.Storage/
    - ADD support for streaming uploads and signed URLs

Task 3: Implement Supabase Storage Adapter  
  CREATE src/lib/storage/supabase.ts:
    - MIRROR pattern from: examples/sb_notebooklm/src/hooks/useFileUpload.tsx
    - IMPLEMENT IStorageAdapter interface
    - ADD signed URL generation for secure access
    - INCLUDE built-in image optimization integration

Task 4: Create File Upload API Endpoint
  CREATE app/api/files/upload/route.ts:
    - MIRROR pattern from: examples/inbox-zero/apps/web/app/api/
    - USE Next.js App Router Route Handler pattern  
    - IMPLEMENT streaming upload for large files
    - ADD file type validation and size limits
    - TRIGGER metadata extraction queue

Task 5: Build File Preview Generation System
  CREATE src/lib/preview/:
    - MIRROR pattern from: examples/spacedrive/crates/images/
    - CREATE web worker for thumbnail generation
    - SUPPORT image/video/document/code previews
    - USE Supabase built-in image optimization
    - IMPLEMENT progressive loading

Task 6: Implement File Metadata Extraction
  CREATE src/lib/metadata/extractor.ts:
    - EXTRACT EXIF from images, duration from videos
    - GENERATE vector embeddings for content search
    - STORE structured metadata in PostgreSQL JSON fields
    - USE web worker for CPU-intensive operations

Task 7: Create File Grid Component
  CREATE src/components/FileManager/FileGrid.tsx:
    - MIRROR pattern from: examples/Files/src/Files.App.Controls/AdaptiveGridView/
    - IMPLEMENT virtualized grid for performance
    - ADD drag-drop file upload and organization
    - INCLUDE rich file previews and hover states
    - USE HeadlessUI for accessibility

Task 8: Build File Search and Filtering
  CREATE src/components/FileManager/SearchBar.tsx:
    - IMPLEMENT full-text search on filenames and metadata
    - ADD filter by file type, size, date range
    - INCLUDE tag-based filtering
    - USE PostgreSQL GIN indexes for performance

Task 9: Create File Tagging System
  CREATE src/components/FileManager/TagManager.tsx:
    - ALLOW bulk tagging operations
    - IMPLEMENT tag suggestions based on file content
    - ADD tag hierarchy and organization
    - STORE tags as PostgreSQL arrays with GIN indexing

Task 10: Implement File Permissions and Sharing
  CREATE src/lib/permissions/:
    - DEFINE role-based access control (owner/editor/viewer)
    - IMPLEMENT file sharing with expiring links
    - ADD permission inheritance for folders
    - SECURE API endpoints with permission checks

Task 11: Create Agent Workflow Integration
  CREATE src/lib/agents/:
    - DEFINE scoped file access for agent workflows
    - IMPLEMENT secure file reference system
    - ADD metadata extraction for agent context
    - RESPECT permission boundaries in agent access

Task 12: Build Main File Manager Interface
  CREATE src/components/FileManager.tsx:
    - COMBINE all sub-components into cohesive interface
    - IMPLEMENT responsive layout with sidebar and main area
    - ADD keyboard shortcuts and accessibility
    - INCLUDE bulk operations and context menus
```

### Per task pseudocode as needed added to each task

```typescript
// Task 4: File Upload API
export async function POST(request: Request) {
  // PATTERN: Always validate input first (see CLAUDE.md)
  const formData = await request.formData()
  const file = formData.get('file') as File
  
  // GOTCHA: Next.js has 4MB body limit, use streaming for large files
  if (file.size > 4 * 1024 * 1024) {
    return new Response('File too large', { status: 413 })
  }
  
  // PATTERN: Use storage adapter pattern
  const adapter = StorageAdapterFactory.create(STORAGE_TYPE)
  
  // CRITICAL: Generate unique file path to prevent conflicts
  const fileHash = await generateFileHash(file)
  const storagePath = `files/${fileHash}/${file.name}`
  
  // PATTERN: Database transaction for consistency
  const result = await db.$transaction(async (tx) => {
    // Check for duplicate files using hash
    const existing = await tx.file.findUnique({
      where: { checksum: fileHash }
    })
    
    if (existing) {
      return { file: existing, duplicate: true }
    }
    
    // Upload to storage
    const uploadResult = await adapter.upload(storagePath, file)
    
    // Create database record
    const fileRecord = await tx.file.create({
      data: {
        filename: file.name,
        originalName: file.name,
        path: storagePath,
        mimeType: file.type,
        fileSize: file.size,
        checksum: fileHash,
        storageType: STORAGE_TYPE,
        storageUrl: uploadResult.url
      }
    })
    
    // PATTERN: Queue background processing
    await metadataQueue.add('extract', { fileId: fileRecord.id })
    await previewQueue.add('generate', { fileId: fileRecord.id })
    
    return { file: fileRecord, duplicate: false }
  })
  
  return Response.json(result)
}

// Task 7: File Grid Component
function FileGrid({ files, onFileSelect, onFileUpload }) {
  // PATTERN: Virtualized rendering for performance (see Files example)
  const virtualizer = useVirtualizer({
    count: files.length,
    getScrollElement: () => containerRef.current,
    estimateSize: () => ITEM_SIZE,
    overscan: 5
  })
  
  // GOTCHA: HeadlessUI requires explicit accessibility
  return (
    <div
      ref={containerRef}
      className="grid grid-cols-auto gap-4 p-4"
      role="grid"
      aria-label="File grid"
    >
      {virtualizer.getVirtualItems().map((virtualItem) => {
        const file = files[virtualItem.index]
        
        return (
          <FileGridItem
            key={file.id}
            file={file}
            onClick={() => onFileSelect(file)}
            onDrop={onFileUpload}
            // CRITICAL: Proper keyboard navigation
            tabIndex={0}
            role="gridcell"
            aria-label={`File: ${file.filename}`}
          />
        )
      })}
    </div>
  )
}
```

### Integration Points
```yaml
DATABASE:
  - migration: "Create files and file_permissions tables with GIN indexes"
  - indexes: "CREATE INDEX CONCURRENTLY idx_files_metadata_gin ON files USING gin(metadata)"
  
CONFIG:
  - add to: .env.local
  - pattern: "SUPABASE_STORAGE_URL=https://your-project.supabase.co/storage/v1"
  - pattern: "MAX_FILE_SIZE_MB=100"
  
ROUTES:
  - add to: app/api/files/
  - pattern: "Route handlers for upload, download, metadata, search"
  
WORKERS:
  - create: public/workers/
  - pattern: "Web workers for preview generation and metadata extraction"
```

## Validation Loop

### Level 1: Syntax & Style
```bash
# Run these FIRST - fix any errors before proceeding
npm run lint                     # ESLint checking
npm run type-check              # TypeScript checking  
npm run format                  # Prettier formatting

# Expected: No errors. If errors, READ the error and fix.
```

### Level 2: Unit Tests each new feature/file/function use existing test patterns
```typescript
// CREATE __tests__/file-manager.test.tsx with these test cases:
describe('FileManager', () => {
  test('uploads file successfully', async () => {
    const file = new File(['content'], 'test.txt', { type: 'text/plain' })
    const result = await uploadFile(file)
    expect(result.success).toBe(true)
    expect(result.file.filename).toBe('test.txt')
  })
  
  test('handles duplicate files', async () => {
    const file = new File(['content'], 'test.txt', { type: 'text/plain' })
    await uploadFile(file) // First upload
    const result = await uploadFile(file) // Duplicate
    expect(result.duplicate).toBe(true)
  })
  
  test('generates preview for images', async () => {
    const imageFile = new File(['image-data'], 'test.jpg', { type: 'image/jpeg' })
    const result = await uploadFile(imageFile)
    
    // Wait for background processing
    await waitFor(() => {
      expect(result.file.preview).toBeDefined()
      expect(result.file.preview.thumbnail).toBeTruthy()
    })
  })
  
  test('enforces file permissions', async () => {
    const file = await createFileWithPermissions('viewer')
    await expect(deleteFile(file.id)).rejects.toThrow('Insufficient permissions')
  })
})
```

```bash
# Run and iterate until passing:
npm test -- --testPathPattern=file-manager
# If failing: Read error, understand root cause, fix code, re-run
```

### Level 3: Integration Test
```bash
# Start the development server
npm run dev

# Test file upload
curl -X POST http://localhost:3000/api/files/upload \
  -F "file=@test-image.jpg" \
  -H "Authorization: Bearer $AUTH_TOKEN"

# Expected: {"success": true, "file": {...}, "duplicate": false}

# Test file search
curl "http://localhost:3000/api/files/search?q=test&type=image" \
  -H "Authorization: Bearer $AUTH_TOKEN"

# Expected: {"files": [...], "total": 1, "page": 1}

# If error: Check logs in console and /var/log/app.log for stack trace
```

## Final validation Checklist
- [ ] All tests pass: `npm test`
- [ ] No linting errors: `npm run lint`
- [ ] No type errors: `npm run type-check`
- [ ] File upload works: Upload various file types successfully
- [ ] Preview generation works: Images, videos, documents show previews
- [ ] Search functionality works: Find files by name, content, tags
- [ ] Permission system works: Files respect access controls
- [ ] Agent integration works: Workflows can access scoped file data
- [ ] Performance acceptable: Grid renders smoothly with 1000+ files
- [ ] Error cases handled gracefully: Large files, invalid types, network errors

---

## Anti-Patterns to Avoid
- ❌ Don't store file content in database - use storage adapters
- ❌ Don't generate previews synchronously - use background queues  
- ❌ Don't skip file validation - check type, size, permissions
- ❌ Don't hardcode storage paths - use adapter abstraction
- ❌ Don't ignore accessibility - provide proper ARIA labels and keyboard navigation
- ❌ Don't block UI for large uploads - use progress indicators and streaming