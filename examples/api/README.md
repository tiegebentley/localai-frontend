# API Route Examples

## 🔌 API Patterns

### Stripe Webhook (route.ts)
Example of handling webhook events with proper validation and error handling.

### Key API Patterns:

#### Standard API Route Structure:
```tsx
import { NextRequest, NextResponse } from 'next/server'

export async function POST(request: NextRequest) {
  try {
    // 1. Validate request
    const data = await request.json()
    
    // 2. Process business logic
    const result = await processData(data)
    
    // 3. Return success response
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

#### Error Handling Pattern:
```tsx
// Specific error responses
if (!validInput) {
  return NextResponse.json(
    { error: 'Invalid input provided' },
    { status: 400 }
  )
}

if (!authorized) {
  return NextResponse.json(
    { error: 'Unauthorized' },
    { status: 401 }
  )
}
```

#### Database Operations:
```tsx
import { prisma } from '@/lib/prisma'

try {
  const user = await prisma.user.findUnique({
    where: { id: userId }
  })
  
  if (!user) {
    return NextResponse.json({ error: 'User not found' }, { status: 404 })
  }
  
} catch (error) {
  // Handle database errors
}
```

### API Guidelines:
1. **Always use try/catch** for error handling
2. **Return proper HTTP status codes** - 200, 400, 401, 404, 500
3. **Validate input data** before processing
4. **Log errors** for debugging
5. **Use consistent response format** - `{ success, data, error }`
6. **Handle authentication** where required
7. **Close database connections** properly