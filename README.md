# Pavlo Claude Utils Marketplace

A Claude Code plugin marketplace with expert agents and skills for front-end development and Monetate personalization.

## Installation

```bash
# Add the marketplace
claude plugin marketplace add your-username/claude-utils-plugin

# Install plugins
claude plugin install claude-fe-plugin@pavlo-claude-utils-plugin
claude plugin install claude-monetate-plugin@pavlo-claude-utils-plugin
```

## Available Plugins

### claude-fe-plugin

Front-end development with React and TypeScript.

| Type | Name | Description |
|------|------|-------------|
| Agent | `typescript-expert` | TypeScript type system, generics, best practices |
| Agent | `react-expert` | React architecture, hooks, performance |
| Skill | `/component` | Generate React components with TypeScript |
| Skill | `/hook` | Create custom React hooks |
| Skill | `/test` | Generate unit tests with React Testing Library |

**Hooks:** Auto-format with Prettier, auto-fix with ESLint, type-check on save.

### claude-monetate-plugin

Monetate personalization platform integration.

| Type | Name | Description |
|------|------|-------------|
| Agent | `engine-api-expert` | Monetate Engine API for server-side/headless personalization |
| Agent | `js-integration-expert` | JavaScript API tracking, custom actions, A/B tests |
| Skill | `/monetate-engine` | Build Engine API requests |
| Skill | `/monetate-tracking` | Generate JavaScript tracking code |
| Skill | `/monetate-action` | Create custom JavaScript actions |

## Usage

### Skills

```
/component Button
/hook useDebounce
/test UserProfile
/monetate-tracking product page
/monetate-action promo bar
```

### Agents

```
Use the typescript-expert agent to review my types
Use the react-expert agent to optimize this component
Use the engine-api-expert agent to build a personalization request
```

## License

MIT
