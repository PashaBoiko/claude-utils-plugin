# /test - Unit Test Generator

Generate unit tests for React components and hooks using React Testing Library.

## Usage

```
/test <ComponentOrHookName>
/test <file-path>
```

## Instructions

When the user invokes this skill:

1. **Analyze the target**:
   - Read the component/hook source code
   - Identify props, state, and behaviors
   - Find edge cases and error conditions
   - Check for async operations

2. **Create comprehensive tests**:
   ```
   ComponentName/
   └── ComponentName.test.tsx
   ```

3. **Follow these conventions**:
   - Use React Testing Library (not Enzyme)
   - Query by accessibility roles first (`getByRole`)
   - Test behavior, not implementation
   - Use `userEvent` over `fireEvent`
   - Mock external dependencies
   - Group tests with `describe` blocks
   - Use clear test names: "should [expected behavior] when [condition]"

4. **Test template for components**:
   ```tsx
   import { render, screen } from '@testing-library/react';
   import userEvent from '@testing-library/user-event';
   import { ComponentName } from './ComponentName';

   describe('ComponentName', () => {
     const defaultProps = {
       // Default test props
     };

     const renderComponent = (props = {}) => {
       return render(<ComponentName {...defaultProps} {...props} />);
     };

     describe('rendering', () => {
       it('should render without crashing', () => {
         renderComponent();
         expect(screen.getByRole('...')).toBeInTheDocument();
       });

       it('should render children correctly', () => {
         renderComponent({ children: 'Test content' });
         expect(screen.getByText('Test content')).toBeInTheDocument();
       });
     });

     describe('interactions', () => {
       it('should handle click events', async () => {
         const onClick = vi.fn();
         renderComponent({ onClick });

         await userEvent.click(screen.getByRole('button'));

         expect(onClick).toHaveBeenCalledTimes(1);
       });
     });

     describe('edge cases', () => {
       it('should handle empty state', () => {
         renderComponent({ items: [] });
         expect(screen.getByText('No items')).toBeInTheDocument();
       });
     });
   });
   ```

5. **Test template for hooks**:
   ```tsx
   import { renderHook, act } from '@testing-library/react';
   import { useHookName } from './useHookName';

   describe('useHookName', () => {
     it('should return initial value', () => {
       const { result } = renderHook(() => useHookName());
       expect(result.current.value).toBe(initialValue);
     });

     it('should update value when action is called', () => {
       const { result } = renderHook(() => useHookName());

       act(() => {
         result.current.action();
       });

       expect(result.current.value).toBe(expectedValue);
     });
   });
   ```

6. **Test coverage checklist**:
   - [ ] Renders correctly with default props
   - [ ] Renders correctly with all prop variations
   - [ ] Handles user interactions
   - [ ] Handles loading states
   - [ ] Handles error states
   - [ ] Handles empty/null data
   - [ ] Accessibility requirements met
   - [ ] Async operations complete correctly

## Examples

- `/test Button` - Generate tests for Button component
- `/test useAuth` - Generate tests for useAuth hook
- `/test src/components/Modal/Modal.tsx` - Generate tests for specific file
