name: "[FEATURE_NAME]: [Brief Description]"
description: |

## Purpose
Build a [FEATURE_TYPE] for the SaaS application that [MAIN_FUNCTIONALITY]. This feature should integrate seamlessly with the existing dashboard, authentication, and subscription systems.

## Core Principles
1. **Context is King**: Include ALL necessary documentation, examples, and caveats
2. **Validation Loops**: Provide executable tests/lints the AI can run and fix
3. **Information Dense**: Use keywords and patterns from the SaaS codebase
4. **Progressive Success**: Start simple, validate, then enhance

---

## Goal
Create a production-ready [FEATURE_TYPE] that [DETAILED_GOAL]. The feature should follow established SaaS patterns and integrate with existing authentication, database, and UI systems.

## Why
- **Business value**: [BUSINESS_JUSTIFICATION]
- **User experience**: [UX_IMPROVEMENT]
- **Problems solved**: [SPECIFIC_PROBLEMS_ADDRESSED]

## What
A [FEATURE_DESCRIPTION] that includes:
- [FEATURE_COMPONENT_1]
- [FEATURE_COMPONENT_2]
- [FEATURE_COMPONENT_3]

### Success Criteria
- [ ] Component follows established UI patterns from examples/components/
- [ ] Integrates with Clerk authentication system
- [ ] Uses Prisma database patterns correctly
- [ ] Includes proper loading and error states
- [ ] Responsive design works on mobile and desktop
- [ ] Follows subscription/billing access controls (if applicable)
- [ ] All tests pass and code meets quality standards

## All Needed Context

### Documentation & References
```yaml
# MUST READ - Include these in your context window
- file: CLAUDE.md
  why: SaaS development guidelines and patterns

- file: examples/components/button.tsx
  why: UI component pattern with variants and styling

- file: examples/dashboard/page.tsx  
  why: Dashboard layout and responsive design patterns

- file: examples/api/route.ts
  why: API route patterns with error handling

- file: src/lib/utils.ts
  why: Utility functions like cn() for styling

- file: prisma/schema.prisma
  why: Database models and relationships

- url: https://ui.shadcn.com/docs/components/[COMPONENT]
  why: Component documentation for UI elements

- url: https://clerk.com/docs/nextjs/overview
  why: Authentication patterns and integration

- url: https://www.prisma.io/docs/orm/prisma-client
  why: Database operations and best practices
```

### Current SaaS Architecture
```bash
src/
├── app/
│   ├── (auth)/              # Authentication pages
│   ├── (site)/              # Marketing pages  
│   ├── api/                 # API routes
│   ├── dashboard/           # Protected dashboard
│   └── globals.css
├── components/
│   ├── ui/                  # shadcn/ui components
│   ├── layout/              # Layout components
│   └── shared/              # Shared components
├── hooks/                   # Custom React hooks
├── lib/                     # Utilities and business logic
└── middleware.ts            # Clerk auth middleware
```

### Implementation Requirements

#### UI Component Requirements:
- **Use shadcn/ui patterns** - Follow button.tsx variant patterns
- **Support dark mode** - Use semantic color classes
- **Responsive design** - Mobile-first approach with breakpoints
- **Accessibility** - Include proper ARIA labels and focus states
- **Loading states** - Show appropriate loading indicators
- **Error states** - Handle and display errors gracefully

#### Database Integration:
- **Use Prisma Client** - Import from `@/lib/prisma`
- **Follow schema patterns** - Check existing models in schema.prisma
- **Handle transactions** - Use Prisma transactions for complex operations
- **Error handling** - Wrap database calls in try/catch blocks

#### Authentication Integration:
- **Use Clerk hooks** - `useUser()`, `useAuth()` for user data
- **Protect routes** - Use middleware.ts patterns for protection
- **Handle user states** - Loading, signed in, signed out states

#### API Route Patterns:
```tsx
export async function POST(request: Request) {
  try {
    // 1. Validate authentication
    const { userId } = auth()
    if (!userId) {
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
    }

    // 2. Parse and validate input
    const data = await request.json()
    
    // 3. Database operations
    const result = await prisma.[model].create({ data })
    
    // 4. Return success response
    return NextResponse.json({ success: true, data: result })
    
  } catch (error) {
    console.error('API Error:', error)
    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    )
  }
}
```

## Implementation Steps

### Phase 1: Core Implementation
1. **Create database models** (if needed)
   - Add to prisma/schema.prisma
   - Run `npm run prisma:generate`
   - Create migration if needed

2. **Build UI components**
   - Follow examples/components/ patterns
   - Use shadcn/ui base components
   - Implement variants and responsive design

3. **Create API routes** (if needed)
   - Follow examples/api/ patterns
   - Include authentication checks
   - Add proper error handling

4. **Build dashboard integration**
   - Follow examples/dashboard/ layout patterns
   - Add to navigation if needed
   - Implement responsive design

### Phase 2: Enhancement & Polish
5. **Add loading states**
   - Skeleton components for loading
   - Error boundary components
   - Optimistic updates where appropriate

6. **Implement subscriptions** (if premium feature)
   - Check subscription status
   - Graceful upgrade prompts
   - Feature gating logic

7. **Testing & validation**
   - Test all user flows
   - Check mobile responsiveness  
   - Validate accessibility

### Validation Gates (Must be Executable)
```bash
# Type checking
npm run build

# Linting
npm run lint

# Database schema validation
npm run prisma:generate

# Component accessibility (if tests exist)
npm test

# Manual testing checklist:
# - Feature works in dashboard
# - Mobile responsive design
# - Dark mode support
# - Loading states display
# - Error handling works
# - Authentication integration
```

## Success Metrics
- [ ] Feature integrates seamlessly with existing dashboard
- [ ] All UI components follow established patterns
- [ ] Database operations are efficient and error-free
- [ ] Authentication and authorization work correctly
- [ ] Responsive design works on all screen sizes
- [ ] Loading and error states provide good UX
- [ ] Code follows TypeScript and ESLint standards

## Additional Considerations
- **Performance**: Consider server-side rendering vs client-side for data fetching
- **SEO**: Use proper meta tags if feature includes public pages
- **Analytics**: Consider adding tracking events for user interactions
- **Monitoring**: Add error logging for production debugging
- **Subscription Gating**: Implement feature limits based on subscription tiers