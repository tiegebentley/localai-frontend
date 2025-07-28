# Component Examples

## 🎨 UI Component Patterns

### Button Component (button.tsx)
- **Variants**: default, destructive, outline, secondary, ghost, link
- **Sizes**: default, sm, lg, icon
- **Features**: Focus states, disabled states, icon support
- **Usage**: Import from `@/components/ui/button` and use with variants

### Key Patterns to Follow:
1. **Use class-variance-authority (cva)** for variant management
2. **Support Radix UI Slot** for polymorphic components  
3. **Include proper TypeScript interfaces** with VariantProps
4. **Use cn() utility** for conditional styling
5. **Support dark mode** with appropriate classes
6. **Include focus-visible styles** for accessibility

### Component Structure Pattern:
```tsx
import { cva, type VariantProps } from "class-variance-authority"
import { cn } from "@/lib/utils"

const componentVariants = cva(
  "base-classes",
  {
    variants: {
      variant: { /* variants */ },
      size: { /* sizes */ }
    },
    defaultVariants: { /* defaults */ }
  }
)

interface ComponentProps extends VariantProps<typeof componentVariants> {
  // Additional props
}

export const Component = ({ variant, size, className, ...props }: ComponentProps) => {
  return (
    <element 
      className={cn(componentVariants({ variant, size }), className)}
      {...props}
    />
  )
}
```