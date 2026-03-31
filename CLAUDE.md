# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Hybrid ASP.NET Core 6.0 + TypeScript Web Components project (GCS-FrontEnd). The backend provides REST APIs, while the frontend is a custom web components framework with reusable UI components, virtual DOM diffing, routing, i18n, theming, and validation.

## Build & Development Commands

### Frontend (WebUI) — run from `FrontEnd.Web/WebUI/`

```bash
npm run build        # Clean, compile TypeScript, bundle with Rollup, extract API docs
npm run test         # Lint + Jest with coverage
npm run lint         # ESLint only
npm run clean        # Remove compiled output (../wwwroot/lib)
npm run apiDoc       # Generate API documentation via api-extractor
```

### Backend (.NET) — run from `FrontEnd.Web/`

```bash
dotnet build
dotnet run
```

### Running a Single Test

```bash
cd FrontEnd.Web/WebUI
npx jest --testPathPattern="path/to/test"
```

## Architecture

### Frontend (`FrontEnd.Web/WebUI/src/`)

**Custom Element Framework** (`custom-element/`): Mixin-based composition architecture. `CustomElement` is built by composing mixins: `ParentChild`, `ReactiveElement`, `StateHolder`, `PropertiesHolder`, `NodePatching`, `StylesPatching`, `ShadowRoot`, `MetadataInitializer`. Each mixin adds specific capabilities.

**Rendering Engine** (`rendering/`): Virtual DOM implementation using tagged template literals (`html` function). `NodePatcher` handles efficient DOM diffing/patching with a marker-based system for tracking dynamic content.

**Components** (`components/`): ~40+ web components registered as custom elements with `gcs-` prefix (e.g., `gcs-button`, `gcs-data-grid`, `gcs-collection-panel`). Each component typically has its own directory with a main `.ts` file and a `.styles.ts` file.

**Services** (`services/`): `appCtrl` is the central application controller. `componentsRegistry` handles component lookup. Includes application config, error handling, i18n, theming, and user services.

**Data Layer** (`utils/data/`): `DataProvider` interface for API communication. `DataTypes` enum for type definitions. Observer pattern used for state management.

### Backend (`FrontEnd.Web/`)

ASP.NET Core 6.0 Web API with controllers organized by domain (`Controllers/applications/`, `Controllers/contacts/`). Uses DTO pattern with separate input/output DTOs.

## Key Conventions

- **Component naming**: kebab-case HTML tags (`gcs-*`), PascalCase classes, PascalCase file names for components, camelCase for utilities
- **Component structure**: One component per directory, paired with a `.styles.ts` file
- **Style composition**: Use `mergeStyles` and separate `.styles.ts` files
- **Rendering**: Tagged template literals via `html` function — not JSX
- **Shadow DOM**: Components use Shadow DOM for style isolation
- **Tests**: Mirror source structure under `src/test/`, use Jest with happy-dom environment
- **TypeScript**: Strict mode, ESNext target/module, no unused locals/parameters
