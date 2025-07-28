# SaaS Starterkit Development Guidelines

## 🎯 Project Overview
This is a modern SaaS starterkit built with Next.js 15, TypeScript, Tailwind CSS, Prisma, Clerk Auth, and Stripe payments. Follow these guidelines to maintain consistency and quality.

### 🧠 Project Awareness & Context
- **Always check the current git branch** - we work on feature branches to protect main/production
- **Read existing component patterns** before creating new ones - check `/src/components/ui/` for established patterns
- **Follow the established file structure** - see organization patterns below
- **Check Prisma schema** before adding database changes - `/prisma/schema.prisma`
- **Review existing API routes** in `/src/app/api/` for patterns to follow

### 🏗️ Architecture & File Structure
This SaaS follows a modular Next.js App Router structure:

```
src/
├── app/                          # Next.js App Router
│   ├── (auth)/                  # Auth route group (sign-in, sign-up)
│   ├── (site)/                  # Public marketing pages
│   ├── api/                     # API routes (Stripe, webhooks, user)
│   ├── dashboard/               # Protected dashboard pages
│   └── globals.css              # Global styles
├── components/
│   ├── ui/                      # Reusable UI components (shadcn/ui)
│   ├── layout/
│   │   ├── global/             # Marketing site components
│   │   └── private/            # Dashboard layout components
│   └── shared/                  # Shared components (theme toggle, etc.)
├── hooks/                       # Custom React hooks
├── lib/                         # Utilities and business logic
│   ├── prisma.ts               # Database client
│   ├── subscription.ts         # Stripe/subscription logic
│   └── utils.ts                # Common utilities (cn function, etc.)
└── middleware.ts               # Clerk auth middleware
```

### 🎨 UI/UX Patterns & Standards

**Component Standards:**
- **Use shadcn/ui components** as the foundation - see `/src/components/ui/`
- **Follow the established button variants** - check `button.tsx` for size/variant patterns
- **Use Lucide React icons** consistently (already imported in components)
- **Apply the `cn()` utility** from `@/lib/utils` for conditional classes
- **Use Tailwind CSS classes** - no custom CSS unless absolutely necessary

**Color & Theming:**
- **Use semantic color classes** - `primary`, `secondary`, `muted`, `destructive`, etc.
- **Support dark mode** - components should work in both light/dark themes
- **Use consistent spacing** - follow Tailwind's spacing scale (p-4, mb-8, gap-2, etc.)

**Layout Patterns:**
```tsx
// Dashboard pages should follow this pattern:
<div className="max-w-6xl mx-auto w-full">
  <div className="flex flex-col md:flex-row md:items-center md:justify-between gap-2 mb-8">
    <h1 className="text-3xl font-bold text-foreground">Page Title</h1>
    <Button>Action Button</Button>
  </div>
  {/* Page content */}
</div>
```

### 🔐 Authentication & Data Patterns

**Clerk Authentication:**
- **Use Clerk components** for auth UI (`<SignIn />`, `<SignUp />`, etc.)
- **Protect routes with middleware** - see `/src/middleware.ts`
- **Access user data with `useUser()`** from `@clerk/nextjs`

**Database Patterns:**
- **Use Prisma Client** - import from `@/lib/prisma`
- **Follow existing schema patterns** - check user/subscription models
- **Handle database errors gracefully** - wrap in try/catch blocks

**API Route Patterns:**
```tsx
// Follow this pattern for API routes:
export async function POST(request: Request) {
  try {
    const data = await request.json()
    // Process data
    return NextResponse.json({ success: true })
  } catch (error) {
    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    )
  }
}
```

### 💳 Stripe Integration Patterns
- **Use existing Stripe utilities** - check `/src/lib/subscription.ts`
- **Follow webhook patterns** - see `/src/app/api/webhooks/stripe/route.ts`
- **Handle subscription states properly** - active, canceled, past_due, etc.

### 🧪 Testing & Quality Standards
- **Create components that are testable** - avoid tight coupling
- **Use TypeScript strictly** - no `any` types without good reason
- **Handle loading and error states** - UX should never leave users hanging
- **Validate form inputs** - use proper validation patterns

### 📱 Responsive Design Standards
- **Mobile-first approach** - use `md:`, `lg:` breakpoints appropriately
- **Test on mobile** - dashboard should work well on all screen sizes
- **Use responsive utilities** - `flex-col md:flex-row`, `text-sm md:text-base`, etc.

### 🎯 SaaS-Specific Patterns

**Dashboard Components:**
- **Quick actions pattern** - see existing dashboard page for button grid layout
- **Recent activity lists** - consistent styling for activity feeds
- **Metric cards** - follow established card patterns for displaying stats

**Subscription Flows:**
- **Protect premium features** - check subscription status before rendering
- **Graceful upgrades** - clear CTAs for subscription upgrades
- **Billing management** - use Stripe Customer Portal for billing changes

### 🚀 Performance & Best Practices
- **Use Next.js Image component** for all images
- **Implement proper loading states** - skeleton components where appropriate
- **Optimize bundle size** - only import what you need from libraries
- **Use React Server Components** when possible (default in App Router)

### 📋 Code Style & Conventions
- **Use TypeScript interfaces** for prop types and data structures
- **Prefer functional components** with hooks over class components
- **Use consistent import order** - React, Next.js, external libs, internal modules
- **Write descriptive component names** - `DashboardMetricsCard` not `Card`
- **Export components as default** from their files

### 🔍 Common Patterns to Follow

**Error Handling:**
```tsx
const [isLoading, setIsLoading] = useState(false)
const [error, setError] = useState<string | null>(null)

const handleAction = async () => {
  setIsLoading(true)
  setError(null)
  try {
    // Action logic
  } catch (err) {
    setError('Something went wrong. Please try again.')
  } finally {
    setIsLoading(false)
  }
}
```

**Form Patterns:**
- **Use controlled inputs** with useState
- **Implement proper validation** before submission
- **Show loading states** during form submission
- **Display error messages** clearly to users

### 📚 Key Dependencies to Know
- **@clerk/nextjs** - Authentication
- **@prisma/client** - Database ORM
- **stripe** - Payment processing
- **@radix-ui/react-*** - UI primitive components
- **class-variance-authority** - Component variant styling
- **lucide-react** - Icon library
- **next-themes** - Dark mode support

Remember: This is a production SaaS application. Prioritize user experience, security, and maintainability in all code decisions.