# SaaS Feature Request Template

## FEATURE:
[Describe the feature you want to build for your SaaS application. Be specific about functionality, user experience, and business requirements.]

**Example:**
"Build a user analytics dashboard that shows subscription metrics, user engagement data, and revenue trends. Include interactive charts, export functionality, and real-time updates. The dashboard should integrate with our existing Stripe billing and Clerk authentication systems."

## EXAMPLES:
[Reference specific files in the examples/ folder and explain how they should be used as patterns]

**Examples to reference:**
- `examples/components/button.tsx` - For consistent UI component patterns
- `examples/dashboard/page.tsx` - For dashboard layout and responsive design
- `examples/api/route.ts` - For API endpoint patterns with error handling
- `src/components/ui/` - For existing shadcn/ui component library
- `src/app/dashboard/` - For existing dashboard page structures

## DOCUMENTATION:
[Include links to relevant documentation, APIs, or external resources]

**Key documentation to include:**
- [Shadcn/ui Components](https://ui.shadcn.com/docs/components) - For UI component patterns
- [Clerk Documentation](https://clerk.com/docs/nextjs) - For authentication integration
- [Prisma Documentation](https://www.prisma.io/docs) - For database operations
- [Stripe Documentation](https://stripe.com/docs) - For payment/subscription features
- [Next.js App Router](https://nextjs.org/docs/app) - For routing and server components
- [Tailwind CSS](https://tailwindcss.com/docs) - For styling patterns

## OTHER CONSIDERATIONS:
[Mention any gotchas, specific requirements, or things AI assistants commonly miss]

**Common considerations:**
- **Subscription tiers**: Should this feature be gated by subscription level?
- **Mobile responsiveness**: Ensure the feature works well on mobile devices
- **Dark mode support**: Follow the existing theme system
- **Loading states**: Include proper loading indicators and skeleton screens
- **Error handling**: Graceful error messages and fallback states
- **SEO requirements**: If the feature includes public pages
- **Performance**: Consider server-side vs client-side rendering
- **Analytics**: Should user interactions be tracked?
- **Accessibility**: WCAG compliance and keyboard navigation
- **Database performance**: Consider indexing and query optimization
- **Rate limiting**: For API endpoints that might be abused
- **Caching**: Strategy for data that doesn't change frequently

## ACCEPTANCE CRITERIA:
[List specific criteria that must be met for the feature to be considered complete]

**Example criteria:**
- [ ] Feature integrates with existing dashboard navigation
- [ ] Uses established component patterns from examples/
- [ ] Follows responsive design principles
- [ ] Includes proper loading and error states
- [ ] Authenticates users through Clerk
- [ ] Stores data using Prisma/PostgreSQL
- [ ] Passes TypeScript compilation
- [ ] Follows ESLint rules
- [ ] Works in both light and dark themes
- [ ] Accessible via keyboard navigation
- [ ] Mobile responsive design tested
- [ ] API endpoints include proper error handling

---

## How to Use This Template

1. **Fill out each section** with specific details about your desired feature
2. **Reference existing patterns** from the examples/ folder
3. **Include relevant documentation** links for any external APIs or libraries
4. **List specific considerations** that are unique to your feature
5. **Generate a PRP** using `/generate-prp INITIAL.md`
6. **Execute the PRP** using `/execute-prp PRPs/your-feature-name.md`

The more specific and detailed your INITIAL.md file, the better the generated PRP will be!