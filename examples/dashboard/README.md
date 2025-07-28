# Dashboard Examples

## 📊 Dashboard Page Patterns

### Dashboard Layout (page.tsx)
- **Container**: `max-w-6xl mx-auto w-full` for consistent page width
- **Header**: Flex layout with title and action buttons
- **Responsive**: Mobile-first with `md:` breakpoints
- **Icons**: Lucide React icons for consistency

### Key Layout Patterns:

#### Page Header Structure:
```tsx
<div className="flex flex-col md:flex-row md:items-center md:justify-between gap-2 mb-8">
  <div>
    <h1 className="text-3xl font-bold text-foreground mb-1">Page Title</h1>
    <div className="text-muted-foreground text-sm">Subtitle or date</div>
  </div>
  <Button>Action Button</Button>
</div>
```

#### Quick Actions Grid:
```tsx
const quickActions = [
  { label: 'Action', icon: <Icon className="h-5 w-5" />, color: 'bg-primary/90 text-white' }
]

<div className="grid grid-cols-2 md:grid-cols-4 gap-4">
  {quickActions.map((action) => (
    <Button key={action.label} className={cn("h-20 flex-col", action.color)}>
      {action.icon}
      {action.label}
    </Button>
  ))}
</div>
```

#### Content Cards:
```tsx
<div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
  <Card className="p-6">
    <h3 className="font-semibold mb-4">Card Title</h3>
    {/* Card content */}
  </Card>
</div>
```

### Dashboard Component Guidelines:
1. **Use consistent spacing** - `mb-8` for sections, `gap-4` for grids
2. **Support responsive design** - Test on mobile and desktop
3. **Include loading states** - Show skeletons while data loads
4. **Handle empty states** - Provide helpful messages when no data
5. **Use semantic colors** - `text-foreground`, `text-muted-foreground`, etc.