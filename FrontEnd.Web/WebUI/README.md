# GCS - Generic Component System

A zero-dependency, standards-based Web Components framework for building enterprise applications. Built entirely with TypeScript, it provides 30+ production-ready UI components, a custom rendering engine, reactive state management, and full-stack patterns for CRUD, forms, routing, i18n, and theming.

## Table of Contents

- [Quick Start](#quick-start)
- [Architecture Overview](#architecture-overview)
- [Rendering Engine](#rendering-engine)
- [Custom Element Framework](#custom-element-framework)
- [Component Library](#component-library)
- [Form System](#form-system)
- [Validation](#validation)
- [Routing](#routing)
- [Internationalization (i18n)](#internationalization-i18n)
- [Theming](#theming)
- [Micro-Frontend Architecture](#micro-frontend-architecture)
- [Backend API](#backend-api)
- [Configuration](#configuration)
- [Development](#development)

---

## Quick Start

### Prerequisites

- [Node.js](https://nodejs.org/) (16+)
- [.NET 6.0 SDK](https://dotnet.microsoft.com/download/dotnet/6.0)

### Install & Build

```bash
# 1. Build the frontend library
cd FrontEnd.Web/WebUI
npm install
npm run build    # Outputs to ../wwwroot/lib/gcs-lib.js

# 2. Run the backend (serves API + static files)
cd ../
dotnet run --urls http://localhost:5000
```

### Access the Demo

Open `http://localhost:5000/demo/index.html` in your browser.

### Use in HTML

```html
<script src="../../lib/gcs-lib.js" type="module"></script>

<gcs-button kind="primary" size="large">Click Me</gcs-button>
```

No bundler, no imports, no toolchain required for consumers. Just a `<script>` tag and declarative HTML.

---

## Architecture Overview

```
FrontEnd.Web/
  Controllers/              ASP.NET Core REST API (applications, contacts)
  wwwroot/
    lib/gcs-lib.js          Compiled framework bundle (ES Module)
    demo/                   Demo application with 30+ component examples
  WebUI/
    src/
      custom-element/       Base CustomElement class + mixin system
      rendering/            Template engine with patcher-based DOM diffing
      components/           30+ reusable Web Components (gcs-* prefix)
      services/             App controller, i18n, theming, error handling
      utils/                Validation, data types, observer pattern, auth
      design-system/        CSS variables and variant generation
```

### Design Principles

1. **Zero runtime dependencies** - Built entirely on native Web Standards (Custom Elements v1, Shadow DOM, ES Modules)
2. **Declarative consumption** - Consumers write HTML, not JavaScript. Components handle data fetching, validation, and state internally
3. **Mixin composition over inheritance** - Capabilities are composed through mixins, not deep class hierarchies
4. **Metadata-driven components** - Properties and state are configured via static metadata objects with rich options (type coercion, validation, change interception, inheritance)
5. **Patcher-based rendering** - Templates compile into reusable patching rules, not a Virtual DOM tree

---

## Rendering Engine

GCS uses a tagged template literal function `html` that compiles templates into **patching rules** cached by template structure.

### How it works

```typescript
import { html, NodePatchingData } from 'gcs-lib';

render(): NodePatchingData {
    return html`
        <div class=${this.className}>
            <h1>${this.title}</h1>
            <ul>${this.items.map(item => html`<li>${item.name}</li>`)}</ul>
        </div>
    `;
}
```

### Patcher Cache System

When `html` is called:

1. The **template strings** (static parts) are used as a cache key
2. If seen before, the cached `NodePatcher` is reused (no re-parsing)
3. The patcher contains **compiled rules** (`PATCH_ATTRIBUTE`, `PATCH_CHILDREN`, `PATCH_EVENT`) that describe which positions in the DOM accept dynamic values
4. On update, only the **values** are compared and rules are applied surgically

This is fundamentally different from Virtual DOM diffing. The framework never compares DOM trees - it knows exactly where dynamic values live and patches them directly.

### Rule Types

| Rule | Purpose |
|------|---------|
| `PATCH_ATTRIBUTE` | Updates element attributes with type conversion |
| `PATCH_CHILDREN` | Updates child nodes (text, elements, arrays, null) |
| `PATCH_EVENT` | Adds, updates, or removes event listeners |

---

## Custom Element Framework

### Mixin Composition Chain

Every GCS component extends `CustomElement`, which is built by composing mixins:

```
HTMLElement
  -> MetadataInitializer    Processes static property/state metadata
  -> ShadowRoot             Attaches Shadow DOM (optional per component)
  -> NodePatching           Mounts and patches rendered DOM
  -> StylesPatching         Injects scoped CSS into Shadow Root
  -> ReactiveElement        Triggers re-render on property/state changes
  -> ParentChild            Tracks parent-child relationships between custom elements
  = CustomElement
```

### Defining a Component

```typescript
import { CustomElement, defineCustomElement, html, css, DataTypes } from 'gcs-lib';

export default class MyCard extends CustomElement {

    static get styles() {
        return css`
            :host { display: block; border: 1px solid var(--gcs-color-primary); }
            .title { font-weight: bold; }
        `;
    }

    static get properties() {
        return {
            title: {
                type: DataTypes.String,
                required: true,
                reflect: true
            },
            count: {
                type: DataTypes.Number,
                value: 0,                          // default
                canChange: (v) => v >= 0,          // reject negative
                afterChange: (v, old) => {         // side effect
                    console.log(`count: ${old} -> ${v}`);
                }
            }
        };
    }

    render() {
        return html`
            <div class="title">${this.title}</div>
            <span>Count: ${this.count}</span>
            <gcs-button click=${() => this.setProperty('count', this.count + 1)}>
                Increment
            </gcs-button>
        `;
    }
}

defineCustomElement('gcs-my-card', MyCard);
```

```html
<gcs-my-card title="Hello World"></gcs-my-card>
```

### Property Metadata Options

| Option | Type | Description |
|--------|------|-------------|
| `type` | `DataTypes \| DataTypes[]` | Property type(s) for coercion and validation |
| `value` | `any` | Default value |
| `attribute` | `string` | HTML attribute name if different from property name |
| `required` | `boolean` | Must have a value by `connectedCallback` |
| `reflect` | `boolean` | Sync property changes back to HTML attribute |
| `inherit` | `boolean` | Inherit value from nearest custom element parent |
| `defer` | `boolean` | Store function reference without calling it |
| `options` | `any[]` | Restrict to specific values (enum-like) |
| `beforeSet` | `(value) => value` | Transform value before assignment |
| `canChange` | `(newVal, oldVal) => boolean` | Veto a property change |
| `afterChange` | `(newVal, oldVal) => void` | Side effect after change |
| `afterUpdate` | `() => void` | Called after DOM re-render completes |

### State Management

Internal state that never syncs to HTML attributes:

```typescript
static get state() {
    return {
        isOpen: { value: false },
        items: { value: [] }
    };
}

// Update state (triggers re-render)
this.setState('isOpen', true);
```

### Lifecycle Hooks

| Hook | When |
|------|------|
| `connectedCallback()` | Element added to DOM |
| `disconnectedCallback()` | Element removed from DOM |
| `attributeChangedCallback()` | Observed attribute changed |
| `didMountCallback()` | After first render |
| `willUpdateCallback()` | Before re-render |
| `didUpdateCallback()` | After re-render |
| `willUnmountCallback()` | Before removing DOM nodes |
| `didAdoptChildCallback(child)` | Custom element child connected |
| `willAbandonChildCallback(child)` | Custom element child disconnecting |

### Parent-Child Relationships

GCS tracks relationships between custom elements (skipping regular HTML in between):

```typescript
// From any component:
this.adoptingParent    // nearest ancestor that is a CustomElement
this.adoptedChildren   // all descendant CustomElements
```

Properties marked `inherit: true` automatically cascade from parent to child without explicit passing.

---

## Component Library

All components use the `gcs-` prefix and are registered as standard Custom Elements.

### Layout

| Component | Tag | Description |
|-----------|-----|-------------|
| ApplicationView | `<gcs-app-view>` | App shell with header/left/center/right/footer slots |
| ApplicationHeader | `<gcs-app-header>` | Top bar with logo, title, and tool slots |
| Center | `<gcs-center>` | Centers content horizontally and vertically |
| Panel | `<gcs-panel>` | Container with header and body slots |
| Accordion | `<gcs-accordion>` | Collapsible content sections |
| Overlay | `<gcs-overlay>` | Modal backdrop |

### Navigation

| Component | Tag | Description |
|-----------|-----|-------------|
| HashRouter | `<gcs-hash-router>` | Client-side routing via URL hash |
| NavigationBar | `<gcs-nav-bar>` | Vertical/horizontal nav with link groups |
| NavigationLink | `<gcs-nav-link>` | Routable navigation item |
| ContentView | `<gcs-content-view>` | Dynamic content area driven by router |

### Data Display

| Component | Tag | Description |
|-----------|-----|-------------|
| DataGrid | `<gcs-data-grid>` | Sortable tabular data with customizable columns |
| DataList | `<gcs-data-list>` | Generic list with item templates |
| DataTemplate | `<gcs-data-template>` | Template renderer for dynamic content |
| CollectionPanel | `<gcs-collection-panel>` | Full CRUD interface (add/edit/delete with dialogs) |
| Loader | `<gcs-loader>` | Data loader with loading spinner |

### Form Fields

| Component | Tag | Description |
|-----------|-----|-------------|
| TextField | `<gcs-text-field>` | Text input |
| TextArea | `<gcs-text-area>` | Multi-line text input |
| NumberField | `<gcs-number-field>` | Numeric input |
| DateField | `<gcs-date-field>` | Date picker |
| CheckBox | `<gcs-check-box>` | Boolean toggle |
| ComboBox | `<gcs-combo-box>` | Dropdown selection with data binding |
| FileField | `<gcs-file-field>` | File upload |
| PasswordField | `<gcs-password-field>` | Password input |
| Slider | `<gcs-slider>` | Range slider |
| StarRating | `<gcs-star-rating>` | Star-based rating input |
| HiddenField | `<gcs-hidden-field>` | Hidden form value |

### Form & Validation

| Component | Tag | Description |
|-----------|-----|-------------|
| Form | `<gcs-form>` | Form with auto-load, submit, validation, dirty detection |
| FormField | `<gcs-form-field>` | Field wrapper with label, help tip, required indicator |
| ValidationSummary | `<gcs-validation-summary>` | Displays validation errors/warnings |
| Wizard | `<gcs-wizard>` | Multi-step form with shared data |

### UI Components

| Component | Tag | Description |
|-----------|-----|-------------|
| Button | `<gcs-button>` | Button with kind/size/variant options |
| Icon | `<gcs-icon>` | SVG icon renderer |
| Alert | `<gcs-alert>` | Status message (success/warning/danger/info) |
| Dialog | `<gcs-dialog>` | Modal dialog |
| DropDown | `<gcs-drop-down>` | Dropdown container |
| Pill | `<gcs-pill>` | Badge/tag |
| ToolTip | `<gcs-tool-tip>` | Tooltip |
| Selector | `<gcs-selector>` | Item selector |
| LocalizedText | `<gcs-localized-text>` | i18n text display |

### Tools & Tips

| Component | Tag | Description |
|-----------|-----|-------------|
| CloseTool | `<gcs-close-tool>` | Close button |
| ExpanderTool | `<gcs-expander-tool>` | Expand/collapse toggle |
| SorterTool | `<gcs-sorter-tool>` | Sort direction toggle |
| HelpTip | `<gcs-help-tip>` | Help icon with tooltip |
| RequiredTip | `<gcs-required-tip>` | Required field indicator |
| ModifiedTip | `<gcs-modified-tip>` | Modified field indicator |

---

## Form System

The form system provides enterprise-grade data entry with automatic API integration.

### Basic Form with API Binding

```html
<gcs-form
    load-url="http://localhost:5000/api/contacts/1"
    submit-url="http://localhost:5000/api/contacts/"
    label-width="20ch"
    label-align="right">

    <gcs-form-field required>
        <gcs-localized-text slot="label">Full Name</gcs-localized-text>
        <gcs-help-tip slot="tools">Enter first, middle, and last name</gcs-help-tip>
        <gcs-text-field slot="field" name="name"></gcs-text-field>
    </gcs-form-field>

    <gcs-form-field required>
        <gcs-localized-text slot="label">Gender</gcs-localized-text>
        <gcs-combo-box slot="field" name="gender"
            data='[{"code":"m","description":"Male"},{"code":"f","description":"Female"}]'
            id-field="code"
            display-field="description">
        </gcs-combo-box>
    </gcs-form-field>

    <gcs-form-field>
        <gcs-localized-text slot="label">Date of Birth</gcs-localized-text>
        <gcs-date-field slot="field" name="dateOfBirth"></gcs-date-field>
    </gcs-form-field>

    <gcs-form-field>
        <gcs-localized-text slot="label">Reputation</gcs-localized-text>
        <gcs-star-rating slot="field" name="reputation"></gcs-star-rating>
    </gcs-form-field>
</gcs-form>
```

### Form Features

- **Auto-load**: Fetches data from `load-url` and populates fields on mount
- **Auto-submit**: POSTs serialized data to `submit-url` on submit
- **Change tracking**: Tracks which fields have been modified (`modifiedFields` set)
- **Dirty detection**: Prompts user before navigating away from unsaved changes (`beforeunload`)
- **Loading states**: Shows spinner during load/submit operations
- **Error display**: Shows server errors inline
- **Field discovery**: Automatically finds and registers all nested field components

### Form Mixins

The `Form` component is built from these mixins:

| Mixin | Capability |
|-------|-----------|
| `Loadable` | Fetches data from server, shows spinner, populates component |
| `Submittable` | Serializes and POSTs form data |
| `Validatable` | Runs field and record validators before submit |
| `Errorable` | Displays error messages |
| `Sizable` | Supports size variants (large/medium/small) |

---

## Validation

GCS includes 15+ validators organized into field-level and record-level categories.

### Field Validators

| Validator | Purpose | Key Option |
|-----------|---------|------------|
| `RequiredValidator` | Field must have a value | `allowEmpty: boolean` |
| `EmailValidator` | Must be a valid email | - |
| `MinLengthValidator` | Minimum character count | `minLength: number` |
| `MaxLengthValidator` | Maximum character count | `maxLength: number` |
| `RangeValidator` | Value within numeric range | `minValue`, `maxValue` |
| `RegexValidator` | Match custom regex pattern | `regex: RegExp` |
| `AntiXssValidator` | Detect `<>` characters (XSS prevention) | - |
| `CustomSingleValueFieldValidator` | Custom function | `validateFcn: (value) => boolean` |
| `ServerFieldValidator` | Async server-side validation via POST | `url: string` |

### Record Validators (Cross-Field)

| Validator | Purpose | Key Option |
|-----------|---------|------------|
| `CompareValidator` | Compare two field values | `propertyToCompare`, `operator` |
| `CustomRecordValidator` | Custom multi-field logic | `validateFcn: (value) => boolean` |

### Validation Messages

Messages support i18n with template substitution:

```
"{{label}} is required"          -> "Full Name is required"
"{{label}} must be between {{minValue}} and {{maxValue}}"
```

### Programmatic Validator Creation

```javascript
import { createValidator } from 'gcs-lib';

const validator = createValidator({
    type: 'required',
    options: { allowEmpty: false }
});
```

---

## Routing

### Hash Router

Client-side routing based on URL hash fragments.

```html
<gcs-hash-router
    name="app"
    content-view-id="app-content-view"
    routes="getAppRoutes()">
</gcs-hash-router>

<gcs-content-view id="app-content-view"></gcs-content-view>
```

```javascript
function getAppRoutes() {
    return {
        '/':              { view: '/demo/views/intro.html' },
        '/button':        { view: '/demo/views/button.html' },
        '/layout/center': { view: '/demo/views/layout/center.html' },
        '/form':          { view: '/demo/views/form.html' }
    };
}
```

### Route Parameters

The router extracts path parameters and query strings:

```
#/users/42?tab=profile

appCtrl.routeParams = { id: "42", tab: "profile" }
```

### Navigation Bar

```html
<gcs-nav-bar router-name="app" links="getAppLinks()" orientation="vertical">
</gcs-nav-bar>
```

```javascript
function getAppLinks() {
    return {
        '/':       { text: 'Home' },
        '/users':  { text: 'Users', group: 'Management' },
        '/settings': { text: 'Settings', group: 'Management' }
    };
}
```

Links are automatically grouped and the active link is highlighted based on the current route.

### Programmatic Navigation

```javascript
import { navigateToRoute } from 'gcs-lib';
navigateToRoute('/users/42');
```

---

## Internationalization (i18n)

### Configuration

```javascript
window.appConfig = {
    intl: {
        data: {
            'en': { 'fullName': 'Full Name', 'submit': 'Submit' },
            'de': { 'fullName': 'Vollstaendiger Name', 'submit': 'Einreichen' },
            'fr': { 'fullName': 'Nom et prenom', 'submit': 'Soumettre' }
        }
    }
};
```

### Usage in HTML

```html
<gcs-localized-text>fullName</gcs-localized-text>
<!-- Renders: "Full Name" (en), "Vollstaendiger Name" (de), etc. -->
```

### How It Works

- `IntlProvider` extends `Observer` - all subscribed components are notified on language change
- Browser language is auto-detected as the default
- Validator messages are translated through the same system
- Template substitution: `"{{label}} is required"` resolves dynamic values

---

## Theming

### Theme System

Themes are CSS variable-based and persisted to `localStorage`.

```javascript
window.appConfig = {
    defaultTheme: '180-light',
    useThemeSelector: true
};
```

### CSS Variables

All GCS components use CSS custom properties for styling:

| Variable Pattern | Purpose |
|-----------------|---------|
| `--gcs-color-{kind}` | Text color by kind (primary, success, danger, etc.) |
| `--gcs-background-color-{kind}` | Background color by kind |
| `--gcs-color-contained-{kind}` | Text color for contained variant |
| `--gcs-background-color-contained-{kind}` | Background for contained variant |
| `--gcs-font-size-{size}` | Font size by size (large, medium, small) |
| `--gcs-icon-size-{size}` | Icon size by size |
| `--gcs-disabled-color` | Disabled state text color |
| `--gcs-disabled-background-color` | Disabled state background |
| `--gcs-min-height` | Minimum component height |
| `--gcs-margin` | Default margin |

### Component Variants

Components support three variant dimensions:

- **Kind**: `primary`, `secondary`, `tertiary`, `success`, `warning`, `danger`, `info`
- **Size**: `large`, `medium`, `small`
- **Variant**: `contained`, `outlined`, `text`

```html
<gcs-button kind="success" size="large" variant="contained">Save</gcs-button>
<gcs-alert kind="danger">Error occurred</gcs-alert>
```

### Theme Selector

```html
<gcs-theme-selector></gcs-theme-selector>
```

Built-in component that lets users switch themes at runtime. Selected theme is stored in `localStorage`.

---

## Micro-Frontend Architecture

GCS supports a server-driven micro-frontend model where the backend defines the application structure.

### How It Works

1. `ApplicationView` component loads application metadata from the API
2. The metadata defines **modules** (feature groups), **scripts** (entry points), and **routes** (URL-to-view mappings)
3. Scripts are dynamically loaded into the page
4. Routes are registered with the `HashRouter`
5. Views are looked up from the global `viewsRegistry`

### Application Metadata (from API)

```json
{
    "id": "d8092aeb-...",
    "type": {
        "title": "Application 1",
        "logo": "/images/app1-logo.svg",
        "scripts": [{ "type": "module", "source": "/js/app1.js" }],
        "modules": [
            {
                "name": "App1Mod1",
                "scripts": [{ "type": "module", "source": "/js/app1mod1.js" }]
            }
        ],
        "routes": [
            { "module": "App1Mod1", "name": "Users", "path": "/users", "view": "usersPage" }
        ]
    }
}
```

### Application Launcher

```html
<gcs-app-view load-url="http://localhost:5000/api/applications/{id}">
</gcs-app-view>
```

The component automatically:
- Fetches the application metadata
- Loads all module scripts
- Creates the router with routes
- Renders the navigation bar with module-grouped links
- Sets up the content view for route rendering

---

## Backend API

The ASP.NET Core backend serves two purposes: REST API and static file hosting.

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/applications` | List all applications |
| GET | `/api/applications/{id}` | Get application by ID (includes modules, routes, scripts) |
| GET | `/api/applications/links` | Get navigation links for all applications |
| GET | `/api/contacts` | List all contacts |
| GET | `/api/contacts/{id}` | Get contact by ID |
| POST | `/api/contacts` | Create a new contact (multipart form data with file upload) |

### Data Models

**ContactOutputDto**:
```
Id: int, Name: string, DateOfBirth: DateTime,
Gender: string, Reputation: int, Description: string,
Avatar: MemoryFile (generated image)
```

**ApplicationOutputDto**:
```
Id: Guid, Type: { Title, Logo, Scripts[], Modules[], Routes[] }
```

---

## Configuration

### appConfig.js

The global configuration object loaded before the framework:

```javascript
window.appConfig = {
    logo: './images/gcs-logo.svg',         // App logo path
    title: 'My Application',               // App title
    apiUrl: 'http://localhost:5000/api',    // Base API URL
    iconsPath: 'https://cdn.jsdelivr.net/...', // Bootstrap Icons CDN
    defaultTheme: '180-light',             // Default theme name
    useThemeSelector: true,                // Show theme switcher
    intl: {                                // i18n translations
        data: {
            'en': { ... },
            'de': { ... }
        }
    }
};
```

---

## Development

### Commands

```bash
cd FrontEnd.Web/WebUI

npm run build      # Clean + TypeScript + Rollup + API docs
npm run test       # ESLint + Jest with coverage
npm run lint       # ESLint only
npm run clean      # Remove wwwroot/lib/
npm run apiDoc     # Generate API documentation

# Run a single test
npx jest --testPathPattern="path/to/test"
```

### Build Pipeline

1. **Clean**: `rimraf ../wwwroot/lib` - removes previous build
2. **Compile**: `tsc` - TypeScript to JavaScript
3. **Bundle**: `rollup -c` - bundles into single ES module (`gcs-lib.js`)
4. **API Docs**: `api-extractor` - generates `.d.ts` rollup

### Test Setup

- **Framework**: Jest 27.5
- **DOM Environment**: happy-dom (lightweight, no browser needed)
- **TypeScript**: ts-jest transform
- **CSS**: jest-css-modules-transform
- **Pattern**: `src/test/` mirrors `src/` structure

### Conventions

- **Component tags**: `gcs-*` kebab-case (e.g., `gcs-data-grid`)
- **Component classes**: PascalCase (e.g., `DataGrid`)
- **File names**: PascalCase for components, camelCase for utilities
- **Component files**: Each component in its own directory with a `.styles.ts` companion
- **Styles**: Separate `.styles.ts` files composed via `mergeStyles()`
