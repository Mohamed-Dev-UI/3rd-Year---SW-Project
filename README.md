# Libro UML Diagrams — Implementation Guide

## 1. Project Overview

Libro is a library app where users can find, view, and download learning materials (courses, books, articles, research papers). This guide defines the exact steps to produce the UML diagrams for Libro: **use‑case**, **activity**, **state machine**, **sequence**, and **architecture (component)** diagrams. It covers the full scope, the team split, and the conventions everyone must follow. All diagrams are created with **Software Ideas Modeler** and committed as source files plus exported images.

---

## 2. Actors and System Boundary

- **System boundary name:** `Libro`
- **Primary actor:** `User` (Learner)
- **Secondary actor in use‑case diagrams:** `Server` — only where it genuinely supports a use case (e.g., sign‑in, search, download).
- **Database:** never drawn as an actor in use‑case diagrams. It appears as a lifeline in sequence diagrams and as a component in architecture diagrams.
- **In sequence diagrams:** the User actor appears as a lifeline named `user : User`.
- **In activity diagrams:** use swimlanes only if more than one distinct responsibility area is involved (e.g., User vs. Server). Otherwise use a flat flow.
- **In state diagrams:** states describe the lifecycle of a single object/entity (e.g., a download, a session).
- **In architecture diagrams:** show components, interfaces, and dependencies; do not show actors.

---

## 3. Full List of Use Cases

### Authentication & Onboarding
- Sign In
- Sign Up
- Select Preferred Topics

### Finding & Using Materials
- Search Material
- Filter Material
- View Material
- Download Material
- Bookmark Material
- Rate Material

### Managing Downloads
- View Downloads
- Delete Download

### Profile Management
- Edit Profile
- Switch Account
- Add Account
- Remove Account

---

## 4. Team Work Split and File Ownership

Work is divided into four feature areas. Each member owns **five diagrams** (one of each type), **two flow‑of‑events documents**, and **one traceability file**. No member edits another member’s source files.

| Member | Feature area | Use‑case diagram | Activity diagram | State diagram | Sequence diagram | Architecture diagram | Flow‑of‑events files | Traceability file |
|--------|--------------|------------------|------------------|---------------|-------------------|----------------------|----------------------|-------------------|
| **M1** | Authentication & onboarding | `diagrams/use-cases/M1-auth-usecase.*` | `diagrams/activities/M1-signin-activity.*` | `diagrams/states/M1-auth-state.*` | `diagrams/sequences/M1-login-sequence.*` | `diagrams/architecture/M1-auth-architecture.*` | `flows/M1-login-flow.md`<br>`flows/M1-signup-summary.md` | `traceability/M1-trace.md` |
| **M2** | Discovery & viewing | `diagrams/use-cases/M2-discovery-usecase.*` | `diagrams/activities/M2-search-activity.*` | `diagrams/states/M2-browsing-state.*` | `diagrams/sequences/M2-search-sequence.*` | `diagrams/architecture/M2-discovery-architecture.*` | `flows/M2-search-flow.md`<br>`flows/M2-bookmark-summary.md` | `traceability/M2-trace.md` |
| **M3** | Download & material actions | `diagrams/use-cases/M3-download-usecase.*` | `diagrams/activities/M3-download-activity.*` | `diagrams/states/M3-download-state.*` | `diagrams/sequences/M3-download-sequence.*` | `diagrams/architecture/M3-download-architecture.*` | `flows/M3-download-flow.md`<br>`flows/M3-delete-download-summary.md` | `traceability/M3-trace.md` |
| **M4** | Profile & accounts | `diagrams/use-cases/M4-profile-usecase.*` | `diagrams/activities/M4-switch-account-activity.*` | `diagrams/states/M4-account-state.*` | `diagrams/sequences/M4-switch-account-sequence.*` | `diagrams/architecture/M4-profile-architecture.*` | `flows/M4-switch-account-flow.md`<br>`flows/M4-add-account-summary.md` | `traceability/M4-trace.md` |

**Integration lead:** M1. M1 assembles the final report after all branches are merged, creates the **overall system architecture diagram** (`diagrams/architecture/system-architecture.*`), and merges traceability rows. M1 does not rewrite other members’ diagram source files.

---

## 5. No‑Conflict Rules

Follow these rules to avoid merge conflicts and lost work:

1. **One owner per file.** Only the assigned member edits their use‑case, activity, state, sequence, and architecture sources, exported images, and flow‑of‑events files.
2. **Work on separate branches:**
   - `m1-auth`
   - `m2-discovery`
   - `m3-download`
   - `m4-profile`
3. **Never edit another member’s diagram source.** Request changes through pull‑request comments.
4. **Shared files** (`README.md`, `common-conventions.md`, final report index, `system-architecture.*`) are edited only by M1 after review.
5. **Export images** with the same base filename as the source (e.g., `M1-auth-usecase.png`).
6. **Link to files** in the final report instead of copy‑pasting diagram content — one source of truth.
7. **Traceability is split by member.** Each member writes their own traceability file; M1 merges the rows.
8. **New diagram folders:** create `diagrams/activities/`, `diagrams/states/`, and `diagrams/architecture/` in your branch if they do not exist. M1 resolves any duplicate folder creation during integration.

---

## 6. Shared Conventions for All Diagrams

### 6.1 Use‑Case Diagram Rules

- Use cases are named **verb + noun** (e.g., `Sign In`, `Search Material`).
- Optional namespace: `Libro::Sign In`.
- Actors are placed outside the system boundary.
- Use cases are placed inside the system boundary.
- Use the correct relationship direction:

| Relationship | Notation | Direction |
|--------------|----------|-----------|
| Association | Solid line | Actor ↔ use case |
| Include | Dashed arrow labeled `<<include>>` | Base use case → included use case |
| Extend | Dashed arrow labeled `<<extend>>` | Extending use case → base use case |
| Generalization | Solid line with hollow triangle arrowhead | Specialized → general |

- No Database actor.

### 6.2 Activity Diagram Rules

Each activity diagram must contain:

- **Initial node** (filled circle) and **final node** (bullseye).
- **Activities** as rounded rectangles labelled with verb phrases (e.g., `Enter credentials`, `Validate password`).
- **Decision nodes** as diamonds with mutually exclusive guards on outgoing flows (e.g., `[credentials valid]`, `[else]`).
- **Merge nodes** where decision branches rejoin.
- **Fork/join bars** only if parallel activities genuinely exist (e.g., saving file and updating status). Do not invent parallelism.
- **Swimlanes** only when more than one responsibility area is involved (e.g., `User`, `Libro App`, `Server`). Keep to at most three swimlanes.
- **Flow arrows** with guards where relevant.
- One start node per diagram; one or more final nodes.

### 6.3 State Machine Diagram Rules

Each state diagram must contain:

- **Initial pseudostate** (filled circle) and **final state** (bullseye).
- **States** as rounded rectangles named as adjectives or conditions (e.g., `Logged Out`, `Downloading`, `Session Active`). State names describe *what is true*, not actions.
- **Transitions** as arrows labelled `event [guard] / action` (e.g., `submit [password matches] / createSession`). Omit parts that add no meaning.
- **Composite states** only if a state has meaningful internal sub‑states. Prefer flat diagrams with fewer than 10 states.
- **No more than one initial pseudostate**; one or more final states are allowed.
- Keep transitions deterministic — do not draw two transitions from the same state with the same event and overlapping guards.

### 6.4 Sequence Diagram Rules

Each sequence diagram must contain:

- Actor and lifelines named `instance : Class` (e.g., `ui : AppUI`, `server : Server`, `db : Database`, `storage : LocalStorage`).
- Activation bars where a lifeline is processing.
- Numbered messages in chronological order.
- Synchronous messages (solid arrowhead), reply messages (dotted line, open arrowhead), and self‑messages where appropriate.
- Guards such as `[credentials valid]`.
- An `alt` frame for main/exceptional or success/failure branches.
- An `opt` frame for optional steps.
- Create/delete/lost/found messages only when they add real meaning.

### 6.5 Architecture (Component) Diagram Rules

Each architecture diagram must contain:

- **Components** as rectangles with the `«component»` stereotype (or the component icon). Name them as nouns (e.g., `AuthService`, `SearchService`, `LocalStorage`).
- **Provided interfaces** as lollipops (ball) on the component; **required interfaces** as sockets. Use plain dependency arrows if the tool’s notation is unwieldy, but be consistent.
- **Dependencies** as dashed arrows pointing from the dependent component to the component it depends on.
- **Layers or packages** as boundaries when helpful (e.g., `Presentation`, `Business Logic`, `Data`). Do not nest more than two levels.
- **No actors** in architecture diagrams — actors belong in use‑case and sequence diagrams.
- **No classes or methods** — this is a component‑level view, not a class diagram.
- **One diagram per module** (member‑owned) plus one **overall system architecture** (M1‑owned). The overall diagram must reuse the same component names as the module diagrams.

---

## 7. Step‑by‑Step Implementation per Member

### Member 1 — Authentication & Onboarding

#### Step 1: Use‑case diagram `M1-auth-usecase`

Draw the system boundary `Libro` and include these use cases:

- `Sign In`
- `Sign Up`
- `Select Preferred Topics`

Add actors and relationships:

- Actor `User` associated with all three use cases.
- Secondary actor `Server` associated with `Sign In` and `Sign Up`.
- `Sign In` **includes** `Validate Credentials` (`<<include>>`).
- `Display Login Error` **extends** `Sign In` (`<<extend>>`).
- `Sign Up` **includes** `Create Account`.
- `Select Preferred Topics` shown as an optional onboarding step after sign‑up (use `<<extend>>` only if it is truly optional).

Export as `M1-auth-usecase.png`.

#### Step 2: Activity diagram `M1-signin-activity`

Draw the Sign In workflow with these activities and decisions:

1. Initial node.
2. Activity: `Enter email and password` (swimlane: `User`).
3. Activity: `Send credentials to server` (swimlane: `Libro App`).
4. Activity: `Query user by email` (swimlane: `Server`).
5. Decision: `User found?`
   - `[no]` → Activity: `Return unknown-email error` → merge to final.
   - `[yes]` → Activity: `Validate password` (swimlane: `Server`).
6. Decision: `[password matches]`
   - `[yes]` → Activity: `Create session` → Activity: `Show success screen` → final.
   - `[else]` → Activity: `Return wrong-password error` → final.
7. Add an exceptional path for `[server unavailable]` from step 3 → Activity: `Show retry message` → final.

Export as `M1-signin-activity.png`.

#### Step 3: State diagram `M1-auth-state`

Draw the lifecycle of the **user session**:

- Initial pseudostate → `Logged Out`.
- `Logged Out` —`submit credentials`→ `Authenticating`.
- `Authenticating` —`[credentials valid] / createSession`→ `Logged In`.
- `Authenticating` —`[credentials invalid]`→ `Auth Error`.
- `Auth Error` —`retry`→ `Authenticating`.
- `Auth Error` —`cancel`→ `Logged Out`.
- `Logged In` —`sign out`→ `Logged Out`.
- `Logged In` —`[session expired]`→ `Logged Out`.
- Add a final state reachable from `Logged Out` when the user closes the app (optional; omit if it adds noise).

Export as `M1-auth-state.png`.

#### Step 4: Sequence diagram `M1-login-sequence`

Use lifelines: `user : User`, `ui : AppUI`, `server : Server`, `db : Database`.

Draw these messages in order:

1. User → App UI: enter email and password.
2. App UI → Server: send login credentials.
3. Server → Database: query user by email.
4. Database → Server: return user record.
5. Server → Server: validate password (self‑message, guard `[password matches]`).
6. Server → App UI: return success/failure.
7. App UI → User: show success screen or error message.

Add an `alt` frame:

- `[credentials valid]` → success screen
- `[else]` → error message

Export as `M1-login-sequence.png`.

#### Step 5: Architecture diagram `M1-auth-architecture`

Draw the auth module components:

- `AppUI` (component, presentation layer).
- `AuthService` (component, business logic layer).
- `Database` (component, data layer).
- Dependencies: `AppUI` → `AuthService`; `AuthService` → `Database`.
- Provided interface on `AuthService`: `IAuth` (with operations `signIn`, `signUp`).
- Required interface on `AppUI`: `IAuth`.
- Group into layers `Presentation`, `Business Logic`, `Data` if the tool supports boundaries.

Export as `M1-auth-architecture.png`.

#### Step 6: Flow‑of‑events documents

Create `flows/M1-login-flow.md` using the template in Section 9. Include:

- Use case name: `Libro::Sign In`
- Primary actor: User; Secondary actor: Server
- Main flow
- Exceptional flow: wrong password, unknown email, server unavailable
- NFR notes: login response under 2 seconds, credentials encrypted in transit

Create `flows/M1-signup-summary.md` with main and exceptional flow for `Sign Up`.

#### Step 7: Traceability file `traceability/M1-trace.md`

Add rows for `Sign In`, `Sign Up`, `Select Preferred Topics` using the columns in Section 10.

---

### Member 2 — Discovery & Viewing

#### Step 1: Use‑case diagram `M2-discovery-usecase`

Draw the system boundary `Libro` and include these use cases:

- `Search Material`
- `Filter Material`
- `View Material`
- `Bookmark Material`

Add actors and relationships:

- Actor `User` associated with all four use cases.
- `Filter Material` **extends** `Search Material` (`<<extend>>`) — filtering is optional after searching.
- `Bookmark Material` **extends** `View Material` (`<<extend>>`) — bookmarking is optional from viewing.
- Optional: `Server` as secondary actor for `Search Material`.

Export as `M2-discovery-usecase.png`.

#### Step 2: Activity diagram `M2-search-activity`

Draw the Search Material workflow:

1. Initial node.
2. Activity: `Enter search query or select filter` (swimlane: `User`).
3. Activity: `Send search request` (swimlane: `Libro App`).
4. Activity: `Query materials matching input` (swimlane: `Server`).
5. Decision: `Results found?`
   - `[yes]` → Activity: `Sort results with downloads pinned at top` → Activity: `Display results` → final.
   - `[else]` → Activity: `Show “No materials found”` → final.
6. Add an exceptional path for `[invalid filter]` from step 3 → Activity: `Highlight invalid filter` → final.
7. Add an exceptional path for `[server timeout]` from step 4 → Activity: `Show retry option` → final.

Export as `M2-search-activity.png`.

#### Step 3: State diagram `M2-browsing-state`

Draw the lifecycle of the **browsing view**:

- Initial pseudostate → `Idle`.
- `Idle` —`enter query`→ `Searching`.
- `Searching` —`[results found] / showResults`→ `Results Shown`.
- `Searching` —`[no results]`→ `Empty Results`.
- `Empty Results` —`refine query`→ `Searching`.
- `Results Shown` —`select material`→ `Viewing Material`.
- `Viewing Material` —`back`→ `Results Shown`.
- `Results Shown` —`clear query`→ `Idle`.
- `Viewing Material` —`bookmark / toggleBookmark`→ `Viewing Material` (self‑transition) — only if bookmarking changes visible state.
- `Viewing Material` —`download`→ `Viewing Material` (self‑transition) — only if the download indicator changes.

Export as `M2-browsing-state.png`.

#### Step 4: Sequence diagram `M2-search-sequence`

Use lifelines: `user : User`, `ui : AppUI`, `server : Server`, `db : Database`.

Draw these messages in order:

1. User → App UI: enter search query or select filter.
2. App UI → Server: send search request.
3. Server → Database: query materials matching input.
4. Database → Server: return matching materials.
5. Server → App UI: return results (or empty list).
6. App UI → User: display results (downloaded items pinned at top).

Add an `alt` frame:

- `[results found]` → display results
- `[else]` → show “No materials found”

Export as `M2-search-sequence.png`.

#### Step 5: Architecture diagram `M2-discovery-architecture`

Draw the discovery module components:

- `AppUI` (component, presentation layer).
- `SearchService` (component, business logic layer).
- `Database` (component, data layer).
- Dependencies: `AppUI` → `SearchService`; `SearchService` → `Database`.
- Provided interface on `SearchService`: `ISearch` (with operations `search`, `filter`).
- Required interface on `AppUI`: `ISearch`.
- Group into layers `Presentation`, `Business Logic`, `Data`.

Export as `M2-discovery-architecture.png`.

#### Step 6: Flow‑of‑events documents

Create `flows/M2-search-flow.md` using the template. Include:

- Main flow
- Exceptional flow: empty result, invalid filter, server timeout
- NFR notes: fast search response, results ordered with downloads pinned

Create `flows/M2-bookmark-summary.md` for `Bookmark Material`.

#### Step 7: Traceability file `traceability/M2-trace.md`

Add rows for `Search Material`, `Filter Material`, `View Material`, `Bookmark Material`.

---

### Member 3 — Download & Material Actions

#### Step 1: Use‑case diagram `M3-download-usecase`

Draw the system boundary `Libro` and include these use cases:

- `Download Material`
- `Rate Material`
- `View Downloads`
- `Delete Download`

Add actors and relationships:

- Actor `User` associated with all four use cases.
- Secondary actor `Server` associated with `Download Material`.
- `Download Material` **includes** `Request Download URL` (`<<include>>`).
- `Delete Download` **extends** `View Downloads` (`<<extend>>`) — deletion is optional from the downloads list.
- `Rate Material` associated with `View Material` or shown as a separate user action.

Export as `M3-download-usecase.png`.

#### Step 2: Activity diagram `M3-download-activity`

Draw the Download Material workflow:

1. Initial node.
2. Activity: `Tap download on a material` (swimlane: `User`).
3. Activity: `Request download URL` (swimlane: `Libro App`).
4. Activity: `Fetch material metadata and URL` (swimlane: `Server`).
5. Decision: `URL valid and network available?`
   - `[no]` → Activity: `Show download error` → final.
   - `[yes]` → Activity: `Save file to local storage` (swimlane: `Libro App`).
6. Decision: `Storage sufficient?`
   - `[no]` → Activity: `Show insufficient-storage message` → final.
   - `[yes]` → Activity: `Show download progress and completion`.
7. Optional branch: `[update download status]` → Activity: `Send status update to server` → merge back.
8. Final node.

Export as `M3-download-activity.png`.

#### Step 3: State diagram `M3-download-state`

Draw the lifecycle of **a downloaded material**:

- Initial pseudostate → `Not Downloaded`.
- `Not Downloaded` —`tap download`→ `Downloading`.
- `Downloading` —`[progress < 100%]`→ `Downloading` (self‑transition showing progress).
- `Downloading` —`[download succeeds] / saveFile`→ `Downloaded`.
- `Downloading` —`[download fails]`→ `Download Error`.
- `Download Error` —`retry`→ `Downloading`.
- `Download Error` —`cancel`→ `Not Downloaded`.
- `Downloaded` —`delete`→ `Deleted`.
- `Downloaded` —`tap download`→ `Downloaded` (self‑transition — re‑download) — omit if redundant.
- `Deleted` → final state.

Export as `M3-download-state.png`.

#### Step 4: Sequence diagram `M3-download-sequence`

Use lifelines: `user : User`, `ui : AppUI`, `server : Server`, `db : Database`, `storage : LocalStorage`.

Draw these messages in order:

1. User → App UI: tap download on a material.
2. App UI → Server: request download URL.
3. Server → Database: fetch material metadata.
4. Database → Server: return metadata and URL.
5. Server → App UI: send download URL.
6. App UI → Local Storage: save file.
7. App UI → User: show download progress and completion.
8. App UI → Server: update download status (optional).

Add:

- `alt` frame for `[download succeeds]` / `[download fails]`
- `opt` frame for `[update download status]`

Export as `M3-download-sequence.png`.

#### Step 5: Architecture diagram `M3-download-architecture`

Draw the download module components:

- `AppUI` (component, presentation layer).
- `DownloadService` (component, business logic layer).
- `Server` (component, remote service).
- `Database` (component, data layer).
- `LocalStorage` (component, data layer).
- Dependencies: `AppUI` → `DownloadService`; `DownloadService` → `Server`; `DownloadService` → `LocalStorage`; `Server` → `Database`.
- Provided interface on `DownloadService`: `IDownload` (with operations `requestUrl`, `saveFile`, `updateStatus`).
- Group into layers `Presentation`, `Business Logic`, `Data`.

Export as `M3-download-architecture.png`.

#### Step 6: Flow‑of‑events documents

Create `flows/M3-download-flow.md` using the template. Include:

- Main flow
- Exceptional flow: no network, invalid URL, insufficient storage, interrupted download
- NFR notes: progress feedback, saved file integrity, optional offline access

Create `flows/M3-delete-download-summary.md` for `Delete Download`.

#### Step 7: Traceability file `traceability/M3-trace.md`

Add rows for `Download Material`, `Rate Material`, `View Downloads`, `Delete Download`.

---

### Member 4 — Profile & Accounts

#### Step 1: Use‑case diagram `M4-profile-usecase`

Draw the system boundary `Libro` and include these use cases:

- `Manage Account` (general use case)
- `Edit Profile`
- `Switch Account`
- `Add Account`
- `Remove Account`

Add actors and relationships:

- Actor `User` associated with the account use cases.
- **Generalization** arrows from `Edit Profile`, `Switch Account`, `Add Account`, `Remove Account` to `Manage Account`. This diagram is the team’s required example of generalization.
- Secondary actor `Server` for account operations where account data is validated.

Export as `M4-profile-usecase.png`.

#### Step 2: Activity diagram `M4-switch-account-activity`

Draw the Switch Account workflow:

1. Initial node.
2. Activity: `Select “Switch Account”` (swimlane: `User`).
3. Activity: `Read saved accounts from local storage` (swimlane: `Libro App`).
4. Activity: `Show account list` (swimlane: `Libro App`).
5. Activity: `Select an account` (swimlane: `User`).
6. Activity: `Request account/session validation` (swimlane: `Libro App`).
7. Activity: `Query account record` (swimlane: `Server`).
8. Decision: `Account valid?`
   - `[yes]` → Activity: `Set active account in local storage` → Activity: `Show selected profile` → final.
   - `[else]` → Activity: `Show expired-session or missing-account message` → Activity: `Offer add-account flow` → final.
9. Optional branch: `[add new account]` from step 4 → Activity: `Launch Add Account flow` → merge back to step 4.

Export as `M4-switch-account-activity.png`.

#### Step 3: State diagram `M4-account-state`

Draw the lifecycle of the **account/session**:

- Initial pseudostate → `No Active Account`.
- `No Active Account` —`add account`→ `Account Active`.
- `Account Active` —`switch account`→ `Switching Account`.
- `Switching Account` —`[account valid] / setActiveAccount`→ `Account Active`.
- `Switching Account` —`[session expired]`→ `Session Expired`.
- `Switching Account` —`[account missing]`→ `Session Expired`.
- `Session Expired` —`reauthenticate`→ `Account Active`.
- `Session Expired` —`remove account`→ `No Active Account`.
- `Account Active` —`sign out`→ `No Active Account`.
- `Account Active` —`edit profile`→ `Account Active` (self‑transition — omit if it adds no state change).

Export as `M4-account-state.png`.

#### Step 4: Sequence diagram `M4-switch-account-sequence`

Use lifelines: `user : User`, `ui : AppUI`, `server : Server`, `db : Database`, `storage : LocalStorage`.

Draw these messages in order:

1. User → App UI: select “Switch Account”.
2. App UI → Local Storage: read saved accounts.
3. Local Storage → App UI: return account list.
4. App UI → User: show account list.
5. User → App UI: select an account.
6. App UI → Server: request account/session validation.
7. Server → Database: query account record.
8. Database → Server: return account record.
9. Server → App UI: return success/failure.
10. App UI → Local Storage: set active account.
11. App UI → User: show selected profile.

Add:

- `alt` frame: `[account valid]` / `[session expired or account missing]`
- `opt` frame: `[add new account]`

Export as `M4-switch-account-sequence.png`.

#### Step 5: Architecture diagram `M4-profile-architecture`

Draw the profile module components:

- `AppUI` (component, presentation layer).
- `AccountService` (component, business logic layer).
- `Server` (component, remote service).
- `Database` (component, data layer).
- `LocalStorage` (component, data layer).
- Dependencies: `AppUI` → `AccountService`; `AccountService` → `Server`; `AccountService` → `LocalStorage`; `Server` → `Database`.
- Provided interface on `AccountService`: `IAccount` (with operations `switchAccount`, `addAccount`, `removeAccount`, `editProfile`).
- Group into layers `Presentation`, `Business Logic`, `Data`.

Export as `M4-profile-architecture.png`.

#### Step 6: Flow‑of‑events documents

Create `flows/M4-switch-account-flow.md` using the template. Include:

- Main flow
- Exceptional flow: expired session, removed account, invalid credentials
- NFR notes: account data protected, fast switch, local account list consistency

Create `flows/M4-add-account-summary.md` for `Add Account`.

#### Step 7: Traceability file `traceability/M4-trace.md`

Add rows for `Edit Profile`, `Switch Account`, `Add Account`, `Remove Account`.

---

### Integration Lead (M1) — Overall System Architecture

After all branches are merged, M1 creates `diagrams/architecture/system-architecture.*` showing:

- **Presentation layer:** `AppUI` (single component; all module UIs are part of it).
- **Business logic layer:** `AuthService`, `SearchService`, `DownloadService`, `AccountService`.
- **Data layer:** `Database`, `LocalStorage`.
- **Remote service:** `Server` (hosts all services; `Database` is accessed through `Server`).
- **Dependencies:**
  - `AppUI` → each service (`AuthService`, `SearchService`, `DownloadService`, `AccountService`).
  - Each service → `Server`.
  - `Server` → `Database`.
  - `DownloadService` and `AccountService` → `LocalStorage`.
- **Reuse component names exactly as they appear in the four module diagrams.**
- No actors, no classes, no methods beyond interface names.

Export as `system-architecture.png`.

---

## 8. Checklists

### 8.1 Use‑Case Diagram Checklist

Every use‑case diagram must have:

- [ ] System boundary named `Libro`
- [ ] Actors outside the boundary
- [ ] Use cases inside the boundary
- [ ] Verb + noun names
- [ ] Association lines actor ↔ use case
- [ ] At least one `<<include>>` where required shared behavior exists
- [ ] At least one `<<extend>>` where optional/exceptional behavior exists
- [ ] Generalization only where “is‑a” is true
- [ ] No Database actor
- [ ] Readable layout and exported image

### 8.2 Activity Diagram Checklist

Every activity diagram must have:

- [ ] Initial node and at least one final node
- [ ] Activities named with verb phrases
- [ ] At least one decision node with mutually exclusive guards
- [ ] Merge node(s) where branches rejoin
- [ ] Swimlanes only where more than one responsibility area is involved (max three)
- [ ] Fork/join only for genuine parallelism
- [ ] Exceptional paths shown (not hidden)
- [ ] Readable layout and exported image

### 8.3 State Diagram Checklist

Every state diagram must have:

- [ ] Initial pseudostate and at least one final state
- [ ] States named as conditions/adjectives, not actions
- [ ] Transitions labelled `event [guard] / action` (omit parts that add no meaning)
- [ ] No two transitions from the same state with the same event and overlapping guards
- [ ] Fewer than 10 states (split into a second diagram if larger)
- [ ] Composite states only if genuinely needed
- [ ] Readable layout and exported image

### 8.4 Sequence Diagram Checklist

Every sequence diagram must have:

- [ ] Title matching one use case
- [ ] Actor/lifelines named `instance : Class`
- [ ] Activation bars
- [ ] Numbered messages in time order
- [ ] Synchronous request messages
- [ ] Reply messages (dotted line, open arrowhead)
- [ ] Self‑message where internal validation occurs
- [ ] Guard `[condition]` where flow depends on a condition
- [ ] `alt` frame for main/exceptional flow
- [ ] `opt` frame for optional steps
- [ ] Create/delete/lost/found only if meaningful

### 8.5 Architecture Diagram Checklist

Every architecture diagram must have:

- [ ] Components with `«component»` stereotype (or icon)
- [ ] Component names as nouns, consistent across module and system diagrams
- [ ] Provided/required interfaces (lollipop/socket) or consistent dependency arrows
- [ ] Dependencies pointing from dependent to dependency
- [ ] Layers/packages as boundaries where helpful (max two levels)
- [ ] No actors, no classes, no methods (interface names only)
- [ ] Readable layout and exported image

---

## 9. Flow‑of‑Events Template

Each flow file must use this structure:

```markdown
# Use Case: Libro::<Use Case Name>

## Actors
- Primary:
- Secondary:

## Preconditions
- ...

## Main Flow
1. ...
2. ...

## Exceptional Flow
- ...

## Postconditions
- ...

## NFR Notes
- ...
```

---

## 10. Traceability Matrix

Each member fills their own file (`traceability/M1-trace.md`, etc.) using these columns:

| README use case | Owner | Use‑case diagram | Activity diagram | State diagram | Sequence diagram | Architecture diagram | Flow file | Notes |
|-----------------|-------|------------------|------------------|---------------|-------------------|----------------------|-----------|-------|

M1 merges these rows into the final report.

---

## 11. Review and Definition of Done

Each member’s work is done when:

- [ ] Use‑case diagram source and exported image are committed
- [ ] Activity diagram source and exported image are committed
- [ ] State diagram source and exported image are committed
- [ ] Sequence diagram source and exported image are committed
- [ ] Architecture diagram source and exported image are committed
- [ ] Flow‑of‑events files are complete
- [ ] Traceability rows are complete
- [ ] No shared file was edited outside ownership
- [ ] Review partner approved the pull request

**Review rotation:**

- M1 reviews M2
- M2 reviews M3
- M3 reviews M4
- M4 reviews M1

**Final integration (M1):**

- Create the **overall system architecture diagram** (`diagrams/architecture/system-architecture.*`) reusing module component names.
- Create a final report index linking all diagrams and flow files.
- Merge traceability rows into a single matrix.
- Do not rewrite other members’ diagram source files.
- Submit the complete package: **4 use‑case diagrams, 4 activity diagrams, 4 state diagrams, 4 sequence diagrams, 4 module architecture diagrams, 1 overall system architecture diagram, 8 flow‑of‑events documents, and the merged traceability matrix.**

---

## 12. Repository Layout (after merge)

```
diagrams/
  use-cases/
    M1-auth-usecase.*
    M2-discovery-usecase.*
    M3-download-usecase.*
    M4-profile-usecase.*
  activities/
    M1-signin-activity.*
    M2-search-activity.*
    M3-download-activity.*
    M4-switch-account-activity.*
  states/
    M1-auth-state.*
    M2-browsing-state.*
    M3-download-state.*
    M4-account-state.*
  sequences/
    M1-login-sequence.*
    M2-search-sequence.*
    M3-download-sequence.*
    M4-switch-account-sequence.*
  architecture/
    M1-auth-architecture.*
    M2-discovery-architecture.*
    M3-download-architecture.*
    M4-profile-architecture.*
    system-architecture.*        (M1 integration)
flows/
  M1-login-flow.md
  M1-signup-summary.md
  M2-search-flow.md
  M2-bookmark-summary.md
  M3-download-flow.md
  M3-delete-download-summary.md
  M4-switch-account-flow.md
  M4-add-account-summary.md
traceability/
  M1-trace.md
  M2-trace.md
  M3-trace.md
  M4-trace.md
  merged-trace.md                (M1 integration)
README.md
common-conventions.md
```

Each `*` denotes both the tool source file (e.g., `.sim`) and the exported `.png`.