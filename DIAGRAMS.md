# GCS Architecture Diagrams

Visual diagrams of the GCS framework's internal architecture and runtime flows.

---

## 1. Mixin Composition Chain

How `CustomElement` is assembled from mixins (bottom-up):

```
+------------------------------------------------------------------+
|                        CustomElement                              |
|  (Final class that all GCS components extend)                    |
+------------------------------------------------------------------+
        |
        | extends
        v
+------------------------------------------------------------------+
|                     ParentChild Mixin                            |
|  - adoptingParent: nearest CustomElement ancestor                |
|  - adoptedChildren: tracked CustomElement descendants            |
|  - didAdoptChildCallback() / willAbandonChildCallback()          |
+------------------------------------------------------------------+
        |
        | extends
        v
+------------------------------------------------------------------+
|                   ReactiveElement Mixin                           |
|  - setProperty(name, value) -> triggers update                   |
|  - setState(key, value) -> triggers update                       |
|  - _enqueueUpdate() -> sequential Promise queue                  |
|  - updateComplete: Promise<void>                                 |
+------------------------------------------------------------------+
        |
        | extends (composes StateHolder + PropertiesHolder)
        v
+----------------------------+  +-------------------------------+
|    PropertiesHolder        |  |       StateHolder             |
|  - attributeChangedCb()   |  |  - _state: GenericRecord      |
|  - type coercion           |  |  - setState(key, value)       |
|  - reflect to attribute    |  |  - connectedCallback() init   |
|  - inherit from parent     |  +-------------------------------+
|  - canChange / beforeSet   |
|  - afterChange / afterUpdate|
+----------------------------+
        |
        | extends
        v
+------------------------------------------------------------------+
|                   StylesPatching Mixin                            |
|  - Injects component CSS into Shadow Root                        |
|  - mergeStyles() from class hierarchy                            |
|  - Applied once on first render (stylesAdded flag)               |
+------------------------------------------------------------------+
        |
        | extends
        v
+------------------------------------------------------------------+
|                    NodePatching Mixin                             |
|  - mountNodes(): first render from template                      |
|  - updateNodes(): diff values, apply patching rules              |
|  - beforeRender() hook for data transformation                   |
+------------------------------------------------------------------+
        |
        | extends
        v
+------------------------------------------------------------------+
|                     ShadowRoot Mixin                             |
|  - attachShadow({ mode: 'open' }) if metadata.shadow = true     |
|  - this.document -> ShadowRoot or HTMLElement                    |
+------------------------------------------------------------------+
        |
        | extends
        v
+------------------------------------------------------------------+
|                 MetadataInitializer Mixin                        |
|  - Collects static properties() and state() metadata            |
|  - Sets up observedAttributes                                    |
|  - Initializes property descriptors (getters/setters)            |
+------------------------------------------------------------------+
        |
        | extends
        v
+------------------------------------------------------------------+
|                       HTMLElement                                 |
|  (Native browser class)                                          |
+------------------------------------------------------------------+
```

---

## 2. Rendering Pipeline

How a template goes from `html` tagged literal to DOM patches:

```
                         FIRST RENDER (Mount)
                         ===================

  render() returns:
  html`<div class=${cls}>${text}</div>`
         |
         v
  +------------------+
  | html() function  |
  | strings = ["<div class=",">" ,"</div>"]
  | values  = [cls, text]
  +------------------+
         |
         v
  +----------------------------+
  | Patcher Cache Lookup       |
  | key = strings.toString()   |
  | Cache HIT? -> reuse        |-------> [Cached NodePatcher]
  | Cache MISS? -> create new  |                |
  +----------------------------+                |
         |                                      |
         v                                      v
  +----------------------------+    +---------------------------+
  | NodePatcher(strings)       |    | NodePatchingData {        |
  | - Parse template           |    |   patcher: NodePatcher,   |
  | - Compile rules:           |    |   rules: null,            |
  |   [PATCH_ATTRIBUTE @0]     |    |   values: [cls, text]     |
  |   [PATCH_CHILDREN  @1]    |    | }                         |
  +----------------------------+    +---------------------------+
                                              |
                                              v
                                    +---------------------------+
                                    | mountNodes()              |
                                    | 1. Create DOM from templ. |
                                    | 2. Execute rules with     |
                                    |    initial values          |
                                    | 3. Attach to Shadow Root   |
                                    +---------------------------+


                         RE-RENDER (Update)
                         ==================

  Property/State changed
         |
         v
  +----------------------------+
  | ReactiveElement            |
  | _enqueueUpdate()           |
  | waits for previous render  |
  +----------------------------+
         |
         v
  +----------------------------+
  | render() called again      |
  | Returns new NodePatchingData|
  | (same patcher, new values)  |
  +----------------------------+
         |
         v
  +-------------------------------+
  | updateNodes()                 |
  |                               |
  | Same patcher?                 |
  |   YES -> Patch only values:   |
  |     for each rule:            |
  |       compare old vs new val  |
  |       if different:           |
  |         PATCH_ATTRIBUTE: set  |
  |         PATCH_CHILDREN: diff  |
  |         PATCH_EVENT: rebind   |
  |                               |
  |   NO -> Replace entire node   |
  +-------------------------------+
```

---

## 3. Component Lifecycle

Complete lifecycle from creation to destruction:

```
  <gcs-my-component> appears in DOM
         |
         v
  +----------------------------------+
  | constructor()                    |
  | - MetadataInitializer runs       |
  | - Property descriptors created   |
  | - State initialized              |
  +----------------------------------+
         |
         v
  +----------------------------------+
  | connectedCallback()              |
  | - Register in componentsRegistry |
  | - ShadowRoot attached (optional) |
  | - Properties set from attributes |
  | - Inherited properties resolved  |
  | - Required properties validated  |
  | - Parent-child tracking begins   |
  +----------------------------------+
         |
         v
  +----------------------------------+
  | First Render                     |
  | - render() called               |
  | - Styles injected into Shadow    |
  | - mountNodes() creates DOM       |
  +----------------------------------+
         |
         v
  +----------------------------------+
  | didMountCallback()               |
  | - DOM is ready and attached      |
  | - Safe to query child elements   |
  +----------------------------------+
         |
         |  (property or state change)
         v
  +----------------------------------+
  | willUpdateCallback()             |
  +----------------------------------+
         |
         v
  +----------------------------------+
  | render() called again            |
  | updateNodes() patches DOM        |
  +----------------------------------+
         |
         v
  +----------------------------------+
  | didUpdateCallback()              |
  | afterUpdate() on changed props   |
  +----------------------------------+
         |
         |  (element removed from DOM)
         v
  +----------------------------------+
  | willUnmountCallback()            |
  | - Clean up DOM references        |
  +----------------------------------+
         |
         v
  +----------------------------------+
  | disconnectedCallback()           |
  | - Remove from componentsRegistry |
  | - Parent-child tracking ends     |
  +----------------------------------+
```

---

## 4. Form Data Flow

How a `<gcs-form>` loads, edits, validates, and submits data:

```
  +------------------+         +------------------+
  |   REST API       |         |   <gcs-form>     |
  |   /api/contacts  |         |   load-url=...   |
  +--------+---------+         |   submit-url=... |
           |                   +--------+---------+
           |                            |
           |   1. GET /api/contacts/1   |
           |<---------------------------|
           |                            |
           |   2. Response: {           |
           |     name: "Sarah",         |
           |     gender: "f",           |
           |     dateOfBirth: "..."     |
           |   }                        |
           |--------------------------->|
           |                            |
           |                   +--------+---------+
           |                   | 3. Populate       |
           |                   | Form discovers    |
           |                   | all nested fields |
           |                   | and sets values   |
           |                   | by field name     |
           |                   +--------+---------+
           |                            |
           |                            v
           |                   +-------------------+
           |                   | 4. User edits     |
           |                   |                   |
           |                   | Each change:      |
           |                   | - inputEvent      |
           |                   |   fires           |
           |                   | - modifiedFields  |
           |                   |   set updated     |
           |                   | - ModifiedTip     |
           |                   |   shown           |
           |                   | - beforeunload    |
           |                   |   handler active  |
           |                   +--------+----------+
           |                            |
           |                            v
           |                   +-------------------+
           |                   | 5. User clicks    |
           |                   |    Submit         |
           |                   +--------+----------+
           |                            |
           |                            v
           |                   +-------------------+
           |                   | 6. Validation     |
           |                   |                   |
           |                   | Field validators: |
           |                   |  RequiredValidator|
           |                   |  EmailValidator   |
           |                   |  RangeValidator   |
           |                   |  ...              |
           |                   |                   |
           |                   | Record validators:|
           |                   |  CompareValidator |
           |                   |  CustomRecord...  |
           |                   |                   |
           |                   | Errors? -> Show   |
           |                   | ValidationSummary |
           |                   | and STOP          |
           |                   +--------+----------+
           |                            |
           |                            | (validation passed)
           |                            v
           |   7. POST /api/contacts    |
           |     FormData: {            |
           |       name: "Sarah Updated"|
           |       gender: "f"          |
           |       avatar: File(...)    |
           |     }                      |
           |<---------------------------|
           |                            |
           |   8. Response:             |
           |     { id: 5 }             |
           |--------------------------->|
           |                            |
           |                   +--------+---------+
           |                   | 9. handleSubmit   |
           |                   |    Response()     |
           |                   | - Clear modified  |
           |                   | - Remove dirty    |
           |                   |   detection       |
           |                   | - Show success    |
           |                   +-------------------+
```

---

## 5. Routing Flow

How `HashRouter` handles navigation:

```
  Browser URL: http://localhost:5000/demo/index.html#/users/42?tab=profile
                                                     \_____________________/
                                                          hash fragment

  +--------------------+
  | window.hashchange  |
  | event fires        |
  +--------+-----------+
           |
           v
  +--------------------+
  | HashRouter          |
  | name="app"          |
  | routes = {          |
  |   '/': {...},       |
  |   '/users/:id': {   |
  |     view: 'usersView'|
  |   }                 |
  | }                   |
  +--------+-----------+
           |
           v
  +------------------------+
  | 1. Parse hash          |
  |    path = "/users/42"  |
  |    query = "tab=profile"|
  +--------+---------------+
           |
           v
  +------------------------+
  | 2. Match route         |
  |    "/users/:id" matches|
  |                        |
  |    params = {          |
  |      id: "42",         |
  |      tab: "profile"    |
  |    }                   |
  |                        |
  |    appCtrl.routeParams |
  |    = params            |
  +--------+---------------+
           |
           v
  +------------------------+        +-------------------------+
  | 3. Resolve view        |        | NavigationBar           |
  |                        |        | router-name="app"       |
  |  Route has HTML view?  |        +--------+----------------+
  |  -> Fetch HTML file    |                 |
  |                        |                 v
  |  Route has view name?  |        +-------------------------+
  |  -> Lookup in          |        | 4. Update active link   |
  |     viewsRegistry      |        | - Find link matching    |
  |                        |        |   current path          |
  |  No match?             |        | - Add active class      |
  |  -> getNotFoundView()  |        | - Remove from others    |
  +--------+---------------+        +-------------------------+
           |
           v
  +------------------------+
  | ContentView            |
  | id="app-content-view"  |
  |                        |
  | 5. Replace content     |
  |    with resolved view  |
  +------------------------+
```

---

## 6. Micro-Frontend Loading Flow

How the framework dynamically loads applications from the backend:

```
  +------------------+              +---------------------------+
  |  Application     |              |  <gcs-app-view            |
  |  Launcher Page   |              |    load-url="/api/apps/1">|
  +--------+---------+              +-------------+-------------+
           |                                      |
           v                                      |
  +---------------------------+                   |
  | 1. Page loads             |                   |
  |    gcs-lib.js loaded      |                   |
  |    appConfig.js loaded    |                   |
  +--------+------------------+                   |
           |                                      |
           v                                      v
  +---------------------------+     +----------------------------+
  | 2. GET /api/apps/links    |     | 3. GET /api/apps/{id}      |
  | Returns:                  |     | Returns:                   |
  | {                         |     | {                          |
  |  "/apps/abc": {           |     |   type: {                  |
  |    Text: "App 1"          |     |     title: "App 1",        |
  |  },                       |     |     scripts: [             |
  |  "/apps/def": {           |     |       { src: "app1.js" }   |
  |    Text: "App 2"          |     |     ],                     |
  |  }                        |     |     modules: [             |
  | }                         |     |       { name: "Mod1",      |
  +--------+------------------+     |         scripts: [...]     |
           |                        |       }                    |
           v                        |     ],                     |
  +---------------------------+     |     routes: [              |
  | NavigationBar renders     |     |       { path: "/users",    |
  | links for each app        |     |         view: "usersPage", |
  +---------------------------+     |         module: "Mod1" }   |
           |                        |     ]                      |
           | User clicks "App 1"   |   }                        |
           v                        | }                          |
  +---------------------------+     +-------------+--------------+
  | Hash changes to           |                   |
  | #/apps/abc                |                   v
  +---------------------------+     +----------------------------+
                                    | 4. Dynamic Script Loading  |
                                    |                            |
                                    | For each module.scripts:   |
                                    |   Create <script> tag      |
                                    |   type="module"            |
                                    |   Append to <head>         |
                                    |                            |
                                    | Scripts register views in  |
                                    | global viewsRegistry       |
                                    +-------------+--------------+
                                                  |
                                                  v
                                    +----------------------------+
                                    | 5. Router + Nav Created    |
                                    |                            |
                                    | HashRouter receives routes |
                                    | NavBar gets module-grouped |
                                    |   links                   |
                                    | ContentView ready for      |
                                    |   view rendering           |
                                    +----------------------------+
                                                  |
                                                  v
                                    +----------------------------+
                                    | 6. User navigates          |
                                    |    /users -> viewsRegistry |
                                    |    looks up "usersPage"    |
                                    |    -> renders in           |
                                    |       ContentView          |
                                    +----------------------------+
```

---

## 7. Reactivity Flow

How a property change propagates to a DOM update:

```
  External trigger:
  setAttribute("title", "New")   OR   element.setProperty("title", "New")
         |                                        |
         v                                        v
  +---------------------+              +---------------------+
  | attributeChangedCb  |              | PropertiesHolder    |
  | -> parse attribute  |              | -> beforeSet()      |
  | -> type coercion    |              | -> canChange()?     |
  | -> setProperty()    |              |    NO -> abort      |
  +--------+------------+              |    YES -> continue  |
           |                           +--------+------------+
           |                                    |
           +------------------+-----------------+
                              |
                              v
                   +---------------------+
                   | Value stored        |
                   | afterChange() fires |
                   +--------+------------+
                            |
                            v
                   +---------------------+
                   | ReactiveElement     |
                   | _hasPendingUpdate?  |
                   |   YES -> skip       |
                   |   NO  -> enqueue    |
                   +--------+------------+
                            |
                            v
                   +---------------------+
                   | _enqueueUpdate()    |
                   | await previous      |
                   | _updatePromise      |
                   +--------+------------+
                            |
                            v
                   +---------------------+
                   | willUpdateCallback() |
                   +--------+------------+
                            |
                            v
                   +---------------------+
                   | render()            |
                   | -> Returns new      |
                   |    NodePatchingData  |
                   |    (same patcher,   |
                   |     new values)     |
                   +--------+------------+
                            |
                            v
                   +---------------------+
                   | updateNodes()       |
                   | Compare old values  |
                   | vs new values       |
                   | Apply rules:        |
                   |  PATCH_ATTRIBUTE    |
                   |  PATCH_CHILDREN     |
                   |  PATCH_EVENT        |
                   +--------+------------+
                            |
                            v
                   +---------------------+
                   | didUpdateCallback() |
                   | afterUpdate() fires |
                   | updateComplete      |
                   |   resolves          |
                   +---------------------+
```

---

## 8. Validation Pipeline

How field and record validators execute during form submission:

```
  Submit button clicked
         |
         v
  +----------------------------+
  | Form.handleSubmit()        |
  +--------+-------------------+
           |
           v
  +----------------------------+
  | Phase 1: Field Validation  |
  |                            |
  | For EACH registered field: |
  +--------+-------------------+
           |
           v
  +----------------------------+     +---------------------------+
  | Field has validators?      | NO  | Skip to next field        |
  +--------+-------------------+---->+---------------------------+
           | YES
           v
  +----------------------------+
  | Run each validator:        |
  |                            |
  | RequiredValidator          |
  |   -> value empty? FAIL    |
  |                            |
  | EmailValidator             |
  |   -> regex match? PASS    |
  |                            |
  | MaxLengthValidator         |
  |   -> length > max? FAIL   |
  |                            |
  | ServerFieldValidator       |
  |   -> POST to server       |
  |   -> await response       |
  |   -> server says invalid? |
  |      FAIL                  |
  |                            |
  | Collect errors[] and       |
  | warnings[] per field       |
  +--------+-------------------+
           |
           v
  +----------------------------+
  | Phase 2: Record Validation |
  |                            |
  | Cross-field checks:        |
  +--------+-------------------+
           |
           v
  +----------------------------+
  | CompareValidator           |
  |   -> password ==           |
  |      confirmPassword?      |
  |                            |
  | CustomRecordValidator      |
  |   -> custom business rule  |
  +--------+-------------------+
           |
           v
  +----------------------------+
  | Any errors?                |
  +--------+-------------------+
           |           |
         YES          NO
           |           |
           v           v
  +---------------+  +------------------+
  | Show          |  | Proceed with     |
  | Validation    |  | form submission  |
  | Summary       |  | POST to          |
  | - Error msgs  |  | submit-url       |
  | - Warning msgs|  +------------------+
  | - STOP submit |
  +---------------+
```

---

## 9. i18n Flow

How text is translated at runtime:

```
  +------------------------------+
  | appConfig.js loaded          |
  | intl.data = {                |
  |   'en': { 'fullName': 'Full Name' },
  |   'de': { 'fullName': 'Vollst...' },
  |   'fr': { 'fullName': 'Nom et...' }
  | }                            |
  +--------+---------------------+
           |
           v
  +------------------------------+
  | appCtrl.init()               |
  | -> Create IntlProvider(      |
  |      lang: navigator.lang,   |
  |      data: intl.data         |
  |    )                         |
  +--------+---------------------+
           |
           v
  +------------------------------+
  | <gcs-localized-text>         |
  |   fullName                   |
  | </gcs-localized-text>        |
  |                              |
  | connectedCallback():         |
  | -> subscribe to IntlProvider |
  | -> getTranslation('fullName')|
  | -> render "Full Name"        |
  +------------------------------+

           Language Switch
           ===============

  +------------------------------+
  | User selects "de" (German)   |
  +--------+---------------------+
           |
           v
  +------------------------------+
  | IntlProvider.setLanguage('de')|
  +--------+---------------------+
           |
           v
  +------------------------------+
  | Observer.notify()            |
  | -> Calls handleLanguageChanged|
  |    on ALL subscribed         |
  |    components                |
  +--------+---------------------+
           |
           v
  +------------------------------+
  | Each <gcs-localized-text>    |
  | -> getTranslation('fullName')|
  | -> render "Vollstaendiger    |
  |    Name"                     |
  +------------------------------+
```

---

## 10. CRUD Collection Panel Flow

How `<gcs-collection-panel>` orchestrates Add/Edit/Delete operations:

```
  <gcs-collection-panel columns="..." data="...">

  +----------------------------------------------------+
  |  Toolbar:  [+ Add]                                 |
  +----------------------------------------------------+
  |  DataGrid                                          |
  |  +------+--------+--------+---------+----------+   |
  |  | ID   | Name   | Email  | [Edit]  | [Delete] |   |
  |  +------+--------+--------+---------+----------+   |
  |  | 1    | Sarah  | s@...  |  [btn]  |  [btn]   |   |
  |  | 2    | John   | j@...  |  [btn]  |  [btn]   |   |
  |  +------+--------+--------+---------+----------+   |
  +----------------------------------------------------+

  User clicks [+ Add]          User clicks [Edit]       User clicks [Delete]
       |                            |                         |
       v                            v                         v
  +-----------+              +-----------+              +-----------+
  | Dialog    |              | Dialog    |              | Dialog    |
  | "Insert"  |              | "Update"  |              | "Confirm  |
  |           |              |           |              |  Delete?" |
  | <form>    |              | <form>    |              |           |
  | (empty)   |              | (populated|              | [Yes] [No]|
  |           |              |  with row |              |           |
  | [Save]    |              |  data)    |              +-----------+
  | [Cancel]  |              |           |                   |
  +-----------+              | [Save]    |              [Yes] clicked
       |                     | [Cancel]  |                   |
  [Save] clicked             +-----------+                   v
       |                          |                   +-----------+
       v                     [Save] clicked           | Remove    |
  +-----------+                   |                   | record    |
  | Validate  |                   v                   | from data |
  | form      |              +-----------+            | Re-render |
  | Submit to |              | Validate  |            | grid      |
  | API       |              | form      |            +-----------+
  | Add to    |              | Submit to |
  | grid data |              | API       |
  | Re-render |              | Update    |
  +-----------+              | grid row  |
                             | Re-render |
                             +-----------+
```
