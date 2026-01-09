# Design System - Claude Code Instructions

This document provides comprehensive guidelines for working with this React + TypeScript design system and integrating Figma designs using the Model Context Protocol (MCP).

## Project Configuration

- **Framework**: React 18+
- **Language**: TypeScript 5.3+ (strict mode)
- **Build Tool**: Vite 5.0+
- **Styling**: CSS Modules
- **Path Alias**: `@/` → `src/`
- **Module System**: ESNext with bundler resolution

## Figma Integration Workflow

### 1. Extracting Design Context

When the user provides a Figma URL or requests a design implementation:

```typescript
// Use the Figma MCP tool to fetch component design
mcp__figma__get_design_context({
  nodeId: "extracted-node-id",
  fileKey: "extracted-file-key",
  clientFrameworks: "react",
  clientLanguages: "typescript"
})
```

**Steps**:
1. Extract `fileKey` and `nodeId` from the Figma URL
   - URL format: `https://figma.com/design/:fileKey/:fileName?node-id=1-2`
   - `fileKey` is the segment after `/design/`
   - `nodeId` is from the query parameter (convert `1-2` to `1:2`)
2. Call the tool with React + TypeScript parameters
3. Review the returned code structure and design tokens

### 2. Getting Visual Reference

Use screenshots for visual verification:

```typescript
mcp__figma__get_screenshot({
  nodeId: "1:2",
  fileKey: "extracted-file-key",
  clientFrameworks: "react",
  clientLanguages: "typescript"
})
```

### 3. Syncing Design Tokens

Extract Figma variables and sync to token files:

```typescript
mcp__figma__get_variable_defs({
  nodeId: "1:2",
  fileKey: "extracted-file-key",
  clientFrameworks: "react",
  clientLanguages: "typescript"
})
```

**Token Mapping**:
- `color/primary/500` → `src/tokens/colors.ts` → `colors.primary[500]`
- `spacing/base` → `src/tokens/spacing.ts` → `spacing.base`
- `typography/heading/h1` → `src/tokens/typography.ts` → `typography.heading.h1`

### 4. Component Code Connect

Link Figma components to codebase components:

```typescript
mcp__figma__add_code_connect_map({
  nodeId: "1:2",
  fileKey: "extracted-file-key",
  source: "src/components/atoms/Button/Button.tsx",
  componentName: "Button",
  label: "React",
  clientFrameworks: "react",
  clientLanguages: "typescript"
})
```

## Component Architecture

### Directory Structure

```
src/
├── components/
│   ├── atoms/              # Basic UI elements
│   │   ├── Button/
│   │   │   ├── Button.tsx
│   │   │   ├── Button.types.ts
│   │   │   ├── Button.module.css
│   │   │   └── index.ts
│   │   └── index.ts
│   ├── molecules/          # Composite components
│   ├── organisms/          # Complex components
│   └── templates/          # Page layouts
├── tokens/                 # Design tokens
│   ├── colors.ts
│   ├── typography.ts
│   ├── spacing.ts
│   ├── shadows.ts
│   └── index.ts
├── hooks/                  # Custom React hooks
├── utils/                  # Utility functions
├── styles/                 # Global styles
│   ├── global.css
│   ├── variables.css
│   └── reset.css
└── index.ts               # Main export
```

### Component Pattern

**Always follow this structure** when creating components:

```typescript
// Button.types.ts
export interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'outline';
  size?: 'sm' | 'md' | 'lg';
  disabled?: boolean;
  children: React.ReactNode;
  onClick?: () => void;
  className?: string;
}

// Button.tsx
import React from 'react';
import { ButtonProps } from './Button.types';
import styles from './Button.module.css';

export const Button: React.FC<ButtonProps> = ({
  variant = 'primary',
  size = 'md',
  disabled = false,
  children,
  onClick,
  className,
}) => {
  const classNames = [
    styles.button,
    styles[variant],
    styles[size],
    className,
  ].filter(Boolean).join(' ');

  return (
    <button
      className={classNames}
      disabled={disabled}
      onClick={onClick}
    >
      {children}
    </button>
  );
};

// index.ts
export { Button } from './Button';
export type { ButtonProps } from './Button.types';
```

### CSS Module Pattern

```css
/* Button.module.css */
.button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: var(--spacing-2) var(--spacing-4);
  border-radius: var(--border-radius-md);
  font-family: var(--font-family-base);
  font-weight: 500;
  transition: all 0.2s ease;
  cursor: pointer;
  border: none;
  outline: none;
}

.button:focus-visible {
  outline: 2px solid var(--color-primary-500);
  outline-offset: 2px;
}

.primary {
  background-color: var(--color-primary-500);
  color: white;
}

.primary:hover:not(:disabled) {
  background-color: var(--color-primary-600);
}

.secondary {
  background-color: var(--color-neutral-200);
  color: var(--color-neutral-900);
}

.sm {
  font-size: var(--font-size-sm);
  padding: var(--spacing-1) var(--spacing-3);
}

.md {
  font-size: var(--font-size-base);
}

.lg {
  font-size: var(--font-size-lg);
  padding: var(--spacing-3) var(--spacing-6);
}

.button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
```

## Design Tokens

### Token Structure

All design tokens must be defined with TypeScript const assertions:

```typescript
// src/tokens/colors.ts
export const colors = {
  primary: {
    50: '#f0f9ff',
    100: '#e0f2fe',
    200: '#bae6fd',
    300: '#7dd3fc',
    400: '#38bdf8',
    500: '#0ea5e9',
    600: '#0284c7',
    700: '#0369a1',
    800: '#075985',
    900: '#0c4a6e',
  },
  neutral: {
    50: '#fafafa',
    100: '#f5f5f5',
    200: '#e5e5e5',
    300: '#d4d4d4',
    400: '#a3a3a3',
    500: '#737373',
    600: '#525252',
    700: '#404040',
    800: '#262626',
    900: '#171717',
  },
  semantic: {
    success: '#10b981',
    error: '#ef4444',
    warning: '#f59e0b',
    info: '#3b82f6',
  },
} as const;

export type ColorToken = typeof colors;
```

### CSS Variables

Generate CSS variables from tokens:

```css
/* src/styles/variables.css */
:root {
  /* Colors */
  --color-primary-50: #f0f9ff;
  --color-primary-500: #0ea5e9;
  --color-primary-600: #0284c7;

  /* Spacing (4px base unit) */
  --spacing-0: 0;
  --spacing-1: 0.25rem;  /* 4px */
  --spacing-2: 0.5rem;   /* 8px */
  --spacing-3: 0.75rem;  /* 12px */
  --spacing-4: 1rem;     /* 16px */
  --spacing-6: 1.5rem;   /* 24px */
  --spacing-8: 2rem;     /* 32px */

  /* Typography */
  --font-family-base: 'Inter', system-ui, -apple-system, sans-serif;
  --font-size-xs: 0.75rem;    /* 12px */
  --font-size-sm: 0.875rem;   /* 14px */
  --font-size-base: 1rem;     /* 16px */
  --font-size-lg: 1.125rem;   /* 18px */
  --font-size-xl: 1.25rem;    /* 20px */
  --font-size-2xl: 1.5rem;    /* 24px */

  /* Border Radius */
  --border-radius-sm: 0.25rem;  /* 4px */
  --border-radius-md: 0.375rem; /* 6px */
  --border-radius-lg: 0.5rem;   /* 8px */
  --border-radius-xl: 0.75rem;  /* 12px */

  /* Shadows */
  --shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1);
}
```

## TypeScript Guidelines

### Strict Type Safety

- **Always** use TypeScript strict mode
- **Define explicit types** for all component props
- **Export types** alongside components
- **Use generics** for reusable components
- **Avoid `any`** - use `unknown` if necessary

### Example: Generic Component

```typescript
// Select.types.ts
export interface SelectOption<T = string> {
  label: string;
  value: T;
  disabled?: boolean;
}

export interface SelectProps<T = string> {
  options: SelectOption<T>[];
  value?: T;
  onChange?: (value: T) => void;
  placeholder?: string;
  disabled?: boolean;
}

// Select.tsx
export function Select<T = string>({
  options,
  value,
  onChange,
  placeholder,
  disabled,
}: SelectProps<T>) {
  // Implementation
}
```

## Styling Guidelines

### Mobile-First Responsive Design

```css
/* Mobile base styles */
.container {
  width: 100%;
  padding: 1rem;
}

/* Tablet and up */
@media (min-width: 768px) {
  .container {
    max-width: 768px;
    margin: 0 auto;
  }
}

/* Desktop and up */
@media (min-width: 1024px) {
  .container {
    max-width: 1024px;
  }
}

/* Large desktop */
@media (min-width: 1280px) {
  .container {
    max-width: 1280px;
  }
}
```

### Breakpoints

```typescript
// src/tokens/breakpoints.ts
export const breakpoints = {
  sm: '640px',
  md: '768px',
  lg: '1024px',
  xl: '1280px',
  '2xl': '1536px',
} as const;
```

## Implementation Workflow

### When User Provides a Figma Design

1. **Extract Design Context**
   - Use `mcp__figma__get_design_context` with the Figma URL
   - Review the generated code structure

2. **Get Visual Reference**
   - Use `mcp__figma__get_screenshot` to see the design
   - Verify colors, spacing, typography

3. **Sync Design Tokens**
   - Use `mcp__figma__get_variable_defs` to extract variables
   - Update token files in `src/tokens/`
   - Update CSS variables in `src/styles/variables.css`

4. **Create Component**
   - Determine atomic level (atom/molecule/organism/template)
   - Create component directory with required files
   - Implement component following the pattern above
   - Export from appropriate index files

5. **Map to Figma**
   - Use `mcp__figma__add_code_connect_map` to link component
   - Maintain bi-directional sync

### Adding a New Component (Step-by-Step)

```bash
# 1. Create component directory
mkdir -p src/components/atoms/Button

# 2. Create files
touch src/components/atoms/Button/Button.tsx
touch src/components/atoms/Button/Button.types.ts
touch src/components/atoms/Button/Button.module.css
touch src/components/atoms/Button/index.ts

# 3. Implement component (see patterns above)

# 4. Export from level index
# Edit src/components/atoms/index.ts
# Add: export * from './Button';

# 5. Export from main index
# Edit src/index.ts (if not already exporting all atoms)
```

## Accessibility Requirements

### WCAG 2.1 AA Compliance

- **Color Contrast**: 4.5:1 for normal text, 3:1 for large text
- **Keyboard Navigation**: All interactive elements must be keyboard accessible
- **Focus Indicators**: Clear focus states for all interactive elements
- **ARIA Labels**: Use semantic HTML and ARIA attributes where needed
- **Alt Text**: All images must have descriptive alt text

### Example: Accessible Button

```typescript
export const Button: React.FC<ButtonProps> = ({
  children,
  onClick,
  disabled,
  ariaLabel,
  ...props
}) => {
  return (
    <button
      className={styles.button}
      onClick={onClick}
      disabled={disabled}
      aria-label={ariaLabel}
      aria-disabled={disabled}
      type="button"
    >
      {children}
    </button>
  );
};
```

## Asset Management

### Images

```typescript
// Import from assets
import logoUrl from '@/assets/images/logo.svg';
import heroImage from '@/assets/images/hero.jpg';

// Use in component
<img src={logoUrl} alt="Company Logo" />
```

### Icons

**Recommended**: Use `lucide-react` for icons

```bash
npm install lucide-react
```

```typescript
import { Home, User, Settings, ChevronRight } from 'lucide-react';

// Usage
<Home size={24} color="currentColor" strokeWidth={2} />
```

### Fonts

```css
/* src/styles/fonts.css */
@font-face {
  font-family: 'Inter';
  src: url('@/assets/fonts/inter/Inter-Regular.woff2') format('woff2');
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: 'Inter';
  src: url('@/assets/fonts/inter/Inter-Bold.woff2') format('woff2');
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}
```

## Best Practices

### Code Quality

- ✅ Use meaningful component and prop names
- ✅ Keep components focused and single-purpose
- ✅ Avoid deep nesting (max 3-4 levels)
- ✅ Extract repeated logic into custom hooks
- ✅ Use composition over inheritance
- ❌ Don't create god components
- ❌ Don't duplicate code - create reusable utilities

### Performance

- Use `React.memo` for expensive components
- Lazy load components with `React.lazy`
- Optimize images (WebP, responsive sizes)
- Code-split at route boundaries
- Monitor bundle size with Vite's build analyzer

### Testing (Future)

```typescript
// Button.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { Button } from './Button';

describe('Button', () => {
  it('renders children correctly', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });

  it('calls onClick when clicked', () => {
    const handleClick = jest.fn();
    render(<Button onClick={handleClick}>Click me</Button>);
    fireEvent.click(screen.getByText('Click me'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });

  it('is disabled when disabled prop is true', () => {
    render(<Button disabled>Click me</Button>);
    expect(screen.getByText('Click me')).toBeDisabled();
  });
});
```

## Figma-Specific Guidelines

### Variable Naming Convention

Map Figma variables to code tokens:

| Figma Variable | Code Token | CSS Variable |
|---|---|---|
| `color/primary/500` | `colors.primary[500]` | `--color-primary-500` |
| `spacing/4` | `spacing[4]` | `--spacing-4` |
| `typography/heading/h1/size` | `typography.heading.h1.size` | `--font-size-h1` |
| `shadow/elevation/medium` | `shadows.elevation.medium` | `--shadow-md` |

### Component Mapping

Maintain clear mapping between Figma and code:

| Figma Component | Code Component | Path |
|---|---|---|
| `Button/Primary` | `<Button variant="primary">` | `src/components/atoms/Button` |
| `Input/Text` | `<Input type="text">` | `src/components/atoms/Input` |
| `Card/Default` | `<Card>` | `src/components/organisms/Card` |
| `Header/Main` | `<Header>` | `src/components/organisms/Header` |

### Auto-Layout to Flexbox

When converting Figma Auto Layout:

- **Horizontal** → `flex-direction: row`
- **Vertical** → `flex-direction: column`
- **Space between** → `justify-content: space-between`
- **Packed** → `justify-content: flex-start`
- **Gap** → `gap: var(--spacing-X)`

## Common Patterns

### Conditional Styling

```typescript
import clsx from 'clsx';

const classNames = clsx(
  styles.button,
  {
    [styles.primary]: variant === 'primary',
    [styles.secondary]: variant === 'secondary',
    [styles.disabled]: disabled,
  },
  className
);
```

### Custom Hook Example

```typescript
// src/hooks/useMediaQuery.ts
import { useState, useEffect } from 'react';

export function useMediaQuery(query: string): boolean {
  const [matches, setMatches] = useState(false);

  useEffect(() => {
    const media = window.matchMedia(query);
    if (media.matches !== matches) {
      setMatches(media.matches);
    }

    const listener = () => setMatches(media.matches);
    media.addEventListener('change', listener);
    return () => media.removeEventListener('change', listener);
  }, [matches, query]);

  return matches;
}

// Usage
const isMobile = useMediaQuery('(max-width: 768px)');
```

## Documentation Standards

### Component Documentation

Every component should have:

1. **JSDoc comment** describing purpose
2. **Props documentation** with descriptions
3. **Usage examples** in comments or Storybook

```typescript
/**
 * A versatile button component with multiple variants and sizes.
 *
 * @example
 * ```tsx
 * <Button variant="primary" size="md" onClick={handleClick}>
 *   Click me
 * </Button>
 * ```
 */
export const Button: React.FC<ButtonProps> = ({ ... }) => { ... };
```

---

## Quick Reference

### Figma MCP Tools

| Tool | Purpose |
|---|---|
| `mcp__figma__get_design_context` | Extract component code from Figma |
| `mcp__figma__get_screenshot` | Get visual reference |
| `mcp__figma__get_variable_defs` | Sync design tokens |
| `mcp__figma__get_metadata` | Get component structure |
| `mcp__figma__add_code_connect_map` | Link Figma to code |
| `mcp__figma__get_code_connect_map` | View existing mappings |

### Common Commands

```bash
# Development
npm run dev           # Start dev server
npm run build        # Build for production
npm run preview      # Preview production build
npm run type-check   # Type check without build

# Future additions
npm run test         # Run tests
npm run lint         # Lint code
npm run format       # Format with Prettier
npm run storybook    # Start Storybook
```

---

**Version**: 1.0.0
**Last Updated**: 2026-01-09
**Framework**: React 18 + TypeScript 5.3 + Vite 5
