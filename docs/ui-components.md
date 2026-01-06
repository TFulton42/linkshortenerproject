# UI Components - shadcn/ui

## Overview

This project uses **shadcn/ui** exclusively for all UI components. shadcn/ui provides beautifully designed, accessible, and customizable components built with Radix UI and Tailwind CSS.

## Core Principles

### Always Use shadcn Components

- **DO NOT** create custom UI components from scratch
- **ALWAYS** use shadcn/ui components for buttons, inputs, dialogs, cards, etc.
- Components are located in the `/components/ui` directory (after installation)

### Component Installation

When a shadcn component is needed but not yet installed:

```bash
npx shadcn@latest add [component-name]
```

Example:
```bash
npx shadcn@latest add button
npx shadcn@latest add input
npx shadcn@latest add card
```

## Available Components

shadcn/ui provides components including but not limited to:

- **Form Elements**: Button, Input, Textarea, Select, Checkbox, Radio Group, Switch, Slider
- **Layout**: Card, Separator, Aspect Ratio, Scroll Area
- **Overlays**: Dialog, Sheet, Popover, Dropdown Menu, Tooltip, Alert Dialog
- **Feedback**: Toast, Alert, Progress, Skeleton
- **Data Display**: Table, Badge, Avatar, Calendar
- **Navigation**: Tabs, Accordion, Command, Navigation Menu

Full list: [shadcn/ui components](https://ui.shadcn.com/docs/components)

## Usage Guidelines

### Import Components

```tsx
import { Button } from "@/components/ui/button"
import { Input } from "@/components/ui/input"
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card"
```

### Component Variants

Use built-in variants rather than custom styling:

```tsx
// Good
<Button variant="destructive" size="lg">Delete</Button>
<Button variant="outline">Cancel</Button>

// Avoid custom buttons
<button className="custom-btn">Don't do this</button>
```

### Composition Over Custom Components

Compose shadcn components together for complex UI:

```tsx
// Good - Composing shadcn components
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card"
import { Button } from "@/components/ui/button"

export function UserProfile() {
  return (
    <Card>
      <CardHeader>
        <CardTitle>User Profile</CardTitle>
      </CardHeader>
      <CardContent>
        <Button>Edit Profile</Button>
      </CardContent>
    </Card>
  )
}
```

### Customization

If styling adjustments are needed:

1. **First choice**: Use component variants and props
2. **Second choice**: Use Tailwind classes via `className` prop
3. **Last resort**: Modify the component file in `/components/ui` (rarely needed)

```tsx
// Use className for minor adjustments
<Button className="w-full mt-4">Submit</Button>
```

## Form Handling

For forms, use shadcn's Form components with React Hook Form:

```bash
npx shadcn@latest add form
```

```tsx
import { useForm } from "react-hook-form"
import { Form, FormControl, FormField, FormItem, FormLabel } from "@/components/ui/form"
import { Input } from "@/components/ui/input"
import { Button } from "@/components/ui/button"
```

## Accessibility

shadcn/ui components are built on Radix UI primitives, ensuring:
- Keyboard navigation
- Screen reader support
- ARIA attributes
- Focus management

Do not bypass or override accessibility features.

## Best Practices

1. **Install only what you need** - Add components as required
2. **Use semantic variants** - Choose appropriate variants (`default`, `destructive`, `outline`, `ghost`)
3. **Maintain consistency** - Stick to shadcn patterns throughout the app
4. **Check documentation** - Reference [shadcn/ui docs](https://ui.shadcn.com) for component APIs
5. **Leverage composition** - Build complex UIs by combining simple components

## Common Patterns

### Action Buttons
```tsx
<Button>Primary Action</Button>
<Button variant="outline">Secondary Action</Button>
<Button variant="destructive">Delete</Button>
<Button variant="ghost">Cancel</Button>
```

### Form Inputs
```tsx
<Input type="text" placeholder="Enter text..." />
<Textarea placeholder="Enter description..." />
```

### Cards
```tsx
<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
    <CardDescription>Description</CardDescription>
  </CardHeader>
  <CardContent>Content here</CardContent>
  <CardFooter>Footer actions</CardFooter>
</Card>
```

## Troubleshooting

### Component Not Found
If a component import fails, install it:
```bash
npx shadcn@latest add [component-name]
```

### TypeScript Errors
Ensure all shadcn dependencies are installed:
- `@radix-ui/*` packages
- `class-variance-authority`
- `clsx` or `tailwind-merge`

---

**Key Takeaway**: Never build custom UI components. Always use shadcn/ui for consistent, accessible, and maintainable UI.
