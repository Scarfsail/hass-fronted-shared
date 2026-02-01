# Agent Guidelines for home assistant custom cards


## Semantic Release & Build Triggers

This project uses **semantic-release** with the Angular commit convention to automatically trigger builds and releases.

### Configuration
Located in `package.json` under the `release` section:
- Uses `@semantic-release/commit-analyzer` with Angular preset
- Releases are created from the `main` branch
- Build artifacts are uploaded to GitHub releases

### Commit Message Format

Commits must follow the **Angular Convention** to trigger builds:

```
<type>(<scope>): <subject>
```

#### Types that trigger releases:

| Type | Description | Release Type | Example |
|------|-------------|--------------|---------|
| `feat` | New feature | **Minor** (1.x.0) | `feat: add blurred overlay to detail view` |
| `fix` | Bug fix | **Patch** (1.0.x) | `fix: correct polygon transparency issue` |
| `perf` | Performance improvement | **Patch** (1.0.x) | `perf: optimize room color calculations` |
| `chore(deps)` | Dependency update | **Patch** (1.0.x) | `chore(deps): update lit to 3.3.2` |

#### Types that DO NOT trigger releases:

- `docs` - Documentation changes
- `style` - Code style/formatting changes
- `refactor` - Code refactoring (no behavior change)
- `test` - Test additions or changes
- `chore` - Build process, tooling (except `chore(deps)`)
- `ci` - CI/CD configuration changes

### Breaking Changes

To trigger a **Major** release (x.0.0), add `BREAKING CHANGE:` in the commit body:

```
feat: redesign configuration structure

BREAKING CHANGE: Room configuration now requires explicit entity objects
instead of string shortcuts. Update your configuration accordingly.
```

### Best Practices

1. **Always use appropriate prefixes** (`feat:` or `fix:`) when making changes that should trigger a build
2. **Be specific in commit messages** - helps with auto-generated release notes
3. **Use scopes** when applicable: `feat(detail-view):`, `fix(room-colors):`
4. **Test locally first** before committing to avoid unnecessary release cycles
5. **Use conventional commits** even for non-release types to maintain consistent history

### Quick Reference

- **New feature?** → `feat:`
- **Bug fix?** → `fix:`
- **Performance improvement?** → `perf:`
- **Dependency update?** → `chore(deps):`
- **Documentation only?** → `docs:` (no release)
- **Refactoring?** → `refactor:` (no release)

## Build Commands

This project uses **Vite** for building. Available npm scripts in `package.json`:

| Command | Description |
|---------|-------------|
| `npm run build-dev` | Build for development with source maps (`vite build --mode development`) |
| `npm run build-prod` | Build for production, minified (`vite build`) |
| `npm run watch` | Build in watch mode for development (`vite build --watch --mode development`) |

**Note:** This project does NOT have a `npm run build` command. Use `build-dev` or `build-prod` instead.


## LitElement Component Structure

All LitElement components in this project follow a strict organization pattern for consistency and maintainability. When creating or modifying components, **always** follow this order:

### 1. Static Configuration Methods (HA-specific)
Place these first for Home Assistant card components:
```typescript
@customElement("my-card")
export class MyCard extends LitElement implements LovelaceCard {
    // Static configuration methods (HA-specific)
    public static async getStubConfig(hass: HomeAssistant) { ... }
    public static getConfigElement() { ... }
    public static getConfigForm() { ... }
```

### 2. Static Styles
Always place `static styles` before instance properties:
```typescript
    // Static styles
    static styles = [sharedStyles, css`
        .my-class {
            color: red;
        }
    `]
```

### 3. Private Properties
Non-reactive private properties:
```typescript
    // Private properties
    private _internalValue?: string;
    private readonly someConstant = 500;
```

### 4. Public Properties
Properties decorated with `@property`:
```typescript
    // Public properties
    @property({ attribute: false }) public hass?: HomeAssistant;
    @property({ attribute: false }) public person?: PersonInfo;
```

### 5. State Properties
Private reactive properties decorated with `@state`:
```typescript
    // State properties
    @state() private _isLoading = false;
    @state() private _data?: MyData;
```

### 6. Constructor
Only if needed:
```typescript
    // Constructor
    constructor() {
        super();
        // Initialization
    }
```

### 7. HA-Specific Property Setters
For Home Assistant cards:
```typescript
    // HA-specific property setter
    public set hass(value: HomeAssistant) {
        this._hass = value;
    }
```

### 8. HA-Specific Methods
For Home Assistant cards, place interface methods here:
```typescript
    // HA-specific methods
    async setConfig(config: MyCardConfig) { ... }
    getCardSize() { ... }
    getGridOptions() { ... }
```

### 9. Lifecycle Methods
**Always in this execution order:**
```typescript
    // Lifecycle methods
    connectedCallback() {
        super.connectedCallback();
        // Setup
    }

    disconnectedCallback() {
        super.disconnectedCallback();
        // Cleanup
    }

    willUpdate(changedProperties: PropertyValues) {
        // Compute derived values before render
    }

    updated(changedProperties: PropertyValues) {
        // Actions after each update
    }

    firstUpdated(changedProperties: PropertyValues) {
        // One-time setup after first render
    }
```

### 10. Render Method
The main template rendering method:
```typescript
    // Render method
    render() {
        return html`...`;
    }
```

### 11. Public Helper Methods
Any public methods that are part of the component's API:
```typescript
    // Public methods
    public showDialog(params: DialogParams): void { ... }
```

### 12. Private Helper Methods
All private methods at the end:
```typescript
    // Private helper methods
    private _handleClick() { ... }
    private async _fetchData() { ... }
    private _computeValue() { ... }
}
```

### 13. Card Registration
For Home Assistant cards, add at the bottom of the file (outside the class):
```typescript
// Card registration
(window as any).customCards = (window as any).customCards || [];
(window as any).customCards.push({
    type: 'custom:my-card',
    name: 'My Card',
    description: 'Description',
    preview: true,
});
```

## Key Principles

1. **Always call `super` first** in lifecycle methods
2. **CSS before properties** - `static styles` should be early in the class
3. **Group by visibility and purpose**: static → public → private
4. **Lifecycle in execution order**: connected → willUpdate → render → firstUpdated → updated → disconnected
5. **Render should be pure** - no property changes inside `render()`
6. **Use `willUpdate()` for computed values**, not `render()`
7. **Event handlers and utilities at the end** as private helper methods

## Example Complete Structure

```typescript
import { LitElement, css, html } from "lit-element"
import { customElement, property, state } from "lit/decorators.js";

@customElement("my-component")
export class MyComponent extends LitElement {
    // Static styles
    static styles = css`
        :host {
            display: block;
        }
    `

    // Private properties
    private _timer?: number;

    // Public properties
    @property({ attribute: false }) public data?: MyData;

    // State properties
    @state() private _isLoading = false;

    // Lifecycle methods
    connectedCallback() {
        super.connectedCallback();
        this._startTimer();
    }

    disconnectedCallback() {
        super.disconnectedCallback();
        if (this._timer) clearTimeout(this._timer);
    }

    // Render method
    render() {
        if (this._isLoading) {
            return html`<ha-circular-progress active></ha-circular-progress>`;
        }
        return html`<div>${this.data?.name}</div>`;
    }

    // Private helper methods
    private _startTimer() {
        this._timer = window.setTimeout(() => {
            this._isLoading = false;
        }, 1000);
    }

    private _handleClick() {
        // Handle click
    }
}
```

## Common Patterns

### Dialog Components
```typescript
@customElement("my-dialog")
export class MyDialog extends LitElement {
    // Static styles
    static styles = [sharedStyles, css`...`]

    // Public properties
    @property({ attribute: false }) public hass!: HomeAssistant;

    // State properties
    @state() private _params?: DialogParams;

    // Public methods
    public showDialog(params: DialogParams): void {
        this._params = params;
    }

    // Render method
    render() { ... }

    // Private helper methods
    private _handleClose() { ... }
}
```

### Home Assistant Cards
```typescript
@customElement("my-card")
export class MyCard extends LitElement implements LovelaceCard {
    // Static configuration methods (HA-specific)
    public static async getStubConfig(hass: HomeAssistant) { ... }

    // Static styles
    static styles = [sharedStyles, css`...`]

    // Private config
    private config?: MyCardConfig;

    // State properties
    @state() private _hass?: HomeAssistant;

    // HA-specific property setter
    public set hass(value: HomeAssistant) {
        this._hass = value;
    }

    // HA-specific methods
    async setConfig(config: MyCardConfig) { ... }
    getCardSize() { ... }

    // Lifecycle methods
    connectedCallback() { ... }
    disconnectedCallback() { ... }

    // Render method
    render() { ... }

    // Private helper methods
    private async _fetchData() { ... }
}

// Card registration
(window as any).customCards = (window as any).customCards || [];
(window as any).customCards.push({ ... });
```

## Notes

- This structure is based on Lit framework best practices and Home Assistant custom card conventions
- It ensures consistent code organization across the entire project
- It makes components easier to understand and maintain
- It follows the natural lifecycle flow of LitElement components

## Development Principles

### YAGNI (You Aren't Gonna Need It)

**Always follow the YAGNI principle** - do not add functionality until it is actually needed. This applies to:

- **Methods**: Only create methods that are currently being used. Don't add "convenience methods" or "helper methods" for potential future use.
- **Properties**: Don't add properties that might be useful later.
- **Parameters**: Don't add optional parameters "just in case."
- **Classes**: Don't create abstractions for hypothetical future scenarios.

**Why YAGNI matters:**
- Reduces code complexity and maintenance burden
- Keeps the codebase focused on actual requirements
- Prevents premature optimization
- Makes code reviews faster
- Easier to understand what code is actually doing

**When to add new functionality:**
- When there is a concrete, immediate use case
- When it's being actively called/used in the codebase
- When it solves a current problem, not a hypothetical one

**Example violations to avoid:**
```typescript
// ❌ BAD - Adding methods "for future use"
class DataStore {
    getAllRecords() { ... }           // Not used anywhere
    clearCache() { ... }               // Not used anywhere
    getRecordCount() { ... }           // Not used anywhere
    refreshAll() { ... }               // Not used anywhere
}

// ✅ GOOD - Only methods that are actively used
class DataStore {
    getStoreForPerson(person) { ... } // Used in components
    getCachedStore(entity) { ... }    // Used in components
}
```

If you need functionality later, **add it then** - not before.
