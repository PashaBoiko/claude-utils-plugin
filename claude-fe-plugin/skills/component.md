
# /component - React Component Generator

Generate a React component with TypeScript and best practices.

## Usage

```
/component <ComponentName> [options]
```

## Instructions

When the user invokes this skill:

1. **Parse the request** to determine:
   - Component name (PascalCase)
   - Component type: page, layout, ui, or feature
   - Whether it needs state management
   - Styling approach (CSS Modules, Tailwind, styled-components)

2. **Create the component structure**:
   ```
   ComponentName/
   ├── ComponentName.tsx       # Main component
   ├── ComponentName.types.ts  # TypeScript interfaces
   ├── ComponentName.test.tsx  # Unit tests
   ├── ComponentName.module.css # Styles (if CSS Modules)
   └── index.ts                # Barrel export
   ```

3. **Follow these conventions**:
   - Use functional components with hooks
   - Define Props interface with explicit types
   - Use `React.FC` or explicit return type
   - Include JSDoc comments for complex props
   - Add displayName for debugging
   - Implement proper accessibility (aria labels, roles)

4. **Component template**:
   ```tsx
   import type { FC } from 'react';
   import styles from './ComponentName.module.css';
   import type { ComponentNameProps } from './ComponentName.types';

   export const ComponentName: FC<ComponentNameProps> = ({
     children,
     className,
     ...props
   }) => {
     return (
       <div className={styles.root} {...props}>
         {children}
       </div>
     );
   };

   ComponentName.displayName = 'ComponentName';
   ```

5. **Ask clarifying questions** if needed:
   - What styling approach does the project use?
   - Does it need to fetch data?
   - Should it have local state?
   - Are there existing similar components to match?

## Examples

- `/component Button` - Creates a simple Button component
- `/component UserProfile` - Creates a UserProfile component
- `/component DataTable with sorting and pagination` - Creates a feature-rich table
