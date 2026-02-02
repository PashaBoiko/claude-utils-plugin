# /hook - Custom React Hook Generator

Generate a custom React hook with TypeScript and best practices.

## Usage

```
/hook <useHookName> [description]
```

## Instructions

When the user invokes this skill:

1. **Parse the request** to determine:
   - Hook name (must start with `use`)
   - Purpose and functionality
   - Dependencies on other hooks
   - Return type (value, tuple, or object)

2. **Create the hook structure**:
   ```
   hooks/
   └── useHookName/
       ├── useHookName.ts       # Hook implementation
       ├── useHookName.test.ts  # Unit tests
       └── index.ts             # Barrel export
   ```

3. **Follow these conventions**:
   - Name MUST start with `use` (Rules of Hooks)
   - Use explicit TypeScript generics where applicable
   - Document parameters and return values with JSDoc
   - Handle cleanup in useEffect
   - Memoize callbacks and values appropriately
   - Consider SSR compatibility (check for window/document)

4. **Hook template**:
   ```tsx
   import { useState, useEffect, useCallback } from 'react';

   interface UseHookNameOptions {
     /** Option description */
     option?: string;
   }

   interface UseHookNameReturn {
     /** Return value description */
     value: string;
     /** Action description */
     action: () => void;
   }

   /**
    * Hook description
    * @param options - Configuration options
    * @returns Hook return values and actions
    * @example
    * const { value, action } = useHookName({ option: 'value' });
    */
   export const useHookName = (
     options: UseHookNameOptions = {}
   ): UseHookNameReturn => {
     const [value, setValue] = useState<string>('');

     const action = useCallback(() => {
       // Implementation
     }, []);

     useEffect(() => {
       // Side effects
       return () => {
         // Cleanup
       };
     }, []);

     return { value, action };
   };
   ```

5. **Common hook patterns to offer**:
   - `useLocalStorage` - Persist state to localStorage
   - `useDebounce` - Debounce a value
   - `useFetch` - Data fetching with loading/error states
   - `useMediaQuery` - Responsive breakpoint detection
   - `useClickOutside` - Detect clicks outside element
   - `useToggle` - Boolean toggle state
   - `usePrevious` - Track previous value

## Examples

- `/hook useToggle` - Creates a boolean toggle hook
- `/hook useDebounce for search input` - Creates a debounce hook
- `/hook useAuth for authentication state` - Creates an auth hook
