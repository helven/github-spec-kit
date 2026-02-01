# 🗺️ Implementation Plan: [Project Name]
**Strategy:** Skeleton-First (Structure > Visuals > Logic)
**Stack:** [Insert Stack]
**Status:** In Progress

## 🏗️ Phase 1: Foundation (The Contract)

- [ ] **Task 001: Environment & Config**
    - **Human Goal:** Get the empty "Hello World" running with strict rules.
    - **📝 Spec Payload (Copy & Run):**
        > "Initialize the project structure. Install strict Linter/Formatter configs matching the Constitution. Setup the Styling Engine (e.g., Tailwind). Verify the server runs. CONSTRAINT: DO NOT build any UI yet. DO NOT allow 'any' types in config."
    - **🧪 Verification (YOU Check This):**
        - [ ] Linter runs without errors (`npm run lint`).
        - [ ] "Hello World" page renders in browser.

- [ ] **Task 002: Domain Models (The Law)**
    - **Human Goal:** Define the data structure (Types/DB Schema) before coding.
    - **📝 Spec Payload (Copy & Run):**
        > "Create the Data Contract file (e.g., `types/domain.ts` or `Models/Entity.php`). Define strict shapes for [Resource], User, and API Responses. Ensure no 'any' types. CONSTRAINT: DO NOT mix UI props with Domain Entities."
    - **🧪 Verification (YOU Check This):**
        - [ ] Open the file. Does it match your database/requirements?
        - [ ] **CRITICAL:** Do not proceed until you approve this file.

## 🎨 Phase 2: Visual Sandbox (Static UI)

- [ ] **Task 003: App Shell & Layout**
    - **Human Goal:** The frame (Sidebar, Navbar) works visually.
    - **📝 Spec Payload (Copy & Run):**
        > "Build the Global Layout (Sidebar/Navbar) and the Homepage. Use hardcoded links. Ensure the mobile menu toggle works. CONSTRAINT: DO NOT add any business logic. DO NOT connect to Router events yet."
    - **🧪 Verification (YOU Check This):**
        - [ ] Links change the URL (even if 404).
        - [ ] Mobile menu opens and closes.

- [ ] **Task 004: [Resource] List & Detail Mockups**
    - **Human Goal:** See the "Read" views with fake data.
    - **📝 Spec Payload (Copy & Run):**
        > "Create the List View and Detail View for [Resource]. Create a `const MOCK_DATA` array inside the file. Render the UI using this fake data. Focus on grid/table layout. CONSTRAINT: DO NOT fetch data from API."
    - **🧪 Verification (YOU Check This):**
        - [ ] Does the Table/Grid look correct?
        - [ ] Is the data readable?
        - [ ] Does it stack correctly on mobile?

- [ ] **Task 005: [Resource] Form Mockup**
    - **Human Goal:** Visualize the "Write" inputs.
    - **📝 Spec Payload (Copy & Run):**
        > "Create the Form View for [Resource]. Add all input fields required by Task 002. Add visual 'Error' states to inputs to check styling. CONSTRAINT: DO NOT wire up `onSubmit`. DO NOT use complex form libraries yet."
    - **🧪 Verification (YOU Check This):**
        - [ ] Are all inputs present?
        - [ ] Do error messages look good (red text)?

## 🧠 Phase 3: The Engine (Logic)

- [ ] **Task 006: State/Controller Layer**
    - **Human Goal:** The "Brain" exists (Store or Backend Controller).
    - **📝 Spec Payload (Copy & Run):**
        > "Implement the State Store or Backend Controller. Implement actions: `fetchAll`, `fetchOne`, `create`, `update`, `delete`. Handle loading/error states. CONSTRAINT: DO NOT mutate state directly. DO NOT store derived data."
    - **🧪 Verification (YOU Check This):**
        - [ ] Check code: Does it use the Types from Task 002?
        - [ ] Check code: Is data normalized (if required)?

- [ ] **Task 007: Service/Repository Layer**
    - **Human Goal:** Data fetching simulation.
    - **📝 Spec Payload (Copy & Run):**
        > "Create the API Client or Repository. Implement methods that return **Mock Promises** (simulated 500ms delay) matching Task 002 data shapes. CONSTRAINT: DO NOT connect to real backend yet."
    - **🧪 Verification (YOU Check This):**
        - [ ] Unit Test or Console Log confirms data flows.

## 🔌 Phase 4: Wiring (Integration)

- [ ] **Task 008: Wire Read Operations**
    - **Human Goal:** The List View loads from the Brain.
    - **📝 Spec Payload (Copy & Run):**
        > "Refactor List & Detail views. Remove `MOCK_DATA`. Connect to the Store/Controller. Trigger fetch on mount. Show Skeleton Loader while loading. CONSTRAINT: DO NOT remove the Loading Skeleton."
    - **🧪 Verification (YOU Check This):**
        - [ ] Refresh page. See Skeleton -> Data.
        - [ ] Verify "Empty State" if list is empty.

- [ ] **Task 009: Wire Write Operations**
    - **Human Goal:** The Form updates the Brain.
    - **📝 Spec Payload (Copy & Run):**
        > "Refactor Form view. Connect inputs to state/form-handler. On Submit, call the Store/Controller create/update action. Handle success redirect. CONSTRAINT: DO NOT allow submit if validation fails."
    - **🧪 Verification (YOU Check This):**
        - [ ] Create item -> Redirects to List -> Item appears.
        - [ ] Click "Save" on empty form -> Validation errors appear.

## ✨ Phase 5: Polish

- [ ] **Task 010: Edge Cases & Feedback**
    - **Human Goal:** Error handling.
    - **📝 Spec Payload (Copy & Run):**
        > "Add Global Error Boundary (404/500 pages). Add Toast Notifications for success/failure actions. CONSTRAINT: DO NOT leave any `console.log` in the code."
    - **🧪 Verification (YOU Check This):**
        - [ ] Go to a random URL (`/xyz`) -> See 404 Page.
        - [ ] Disconnect Internet -> See Error Toast.