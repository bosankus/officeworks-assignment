# Officeworks catalogue PoC

An Android app for browsing, searching and enquiring about products, with a small backend in front of
the [Fake Store API](https://fakestoreapi.com). Enquiries are emailed to a sales inbox.

**Stack, and why**

- **Client: Android app in Kotlin**, structured as Kotlin Multiplatform with Compose Multiplatform UI
  (Android target only). Kotlin and Compose are my strongest stack, and keeping domain, data and UI in
  shared modules enforces the boundaries the brief asks for, while leaving room for iOS later.
- **Backend: Node.js + TypeScript** (Fastify, zod). The brief prefers TypeScript; Fastify and zod give
  typed validation and fast in-process tests with little code. It sits between the app and Fake Store,
  so the data source and email provider can change without touching the app.

More in [DECISIONS.md](DECISIONS.md).

## Run it

You need **[Android Studio](https://developer.android.com/studio)**, plus either **Docker** or
**[Node.js](https://nodejs.org) 22.9+** for the backend. Run the commands from the project folder
unless a step says otherwise.

**1. Start the backend** (pick one, and leave it running)

<details open>
<summary><b>Option A: Docker</b> (one command, any OS)</summary>

```bash
docker compose up --build
```

Older Docker versions use `docker-compose up --build` instead.

</details>

<details open>
<summary><b>Option B: Node.js, no Docker</b> (two terminals)</summary>

Terminal 1, the mail catcher ([Mailpit](https://mailpit.axllent.org)), so enquiry emails have somewhere to go.
This one can run from any folder, e.g. Downloads:

| OS | Install once | Run |
|---|---|---|
| macOS | `brew install mailpit` | `mailpit` |
| Linux | `sudo sh < <(curl -sL https://raw.githubusercontent.com/axllent/mailpit/develop/install.sh)` | `mailpit` |
| Windows (PowerShell) | `Invoke-WebRequest https://github.com/axllent/mailpit/releases/latest/download/mailpit-windows-amd64.zip -OutFile mailpit.zip`<br>`Expand-Archive mailpit.zip mailpit` | `.\mailpit\mailpit.exe` |

Terminal 2, the API. Same commands on every OS:

```bash
cd backend
npm install
npm run dev
```

Every backend setting has a working default, so there's nothing to configure (`backend/.env.example`
lists them). Without Mailpit the app still browses and searches; only sending an enquiry fails.

</details>

Either way, the backend is ready when http://localhost:3000/api/v1/products/featured shows 5 products,
and enquiry emails appear at http://localhost:8025.

**2. Open the project in Android Studio and start an emulator**

Opening it once lets Android Studio find your Android SDK. Then **Device Manager** → ▶ on any phone.

**3. Install the app** (in a new terminal)

| macOS / Linux | Windows |
|---|---|
| `./gradlew :androidApp:installDebug` | `gradlew.bat :androidApp:installDebug` |

Or in Android Studio, pick **androidApp** and press ▶ Run. If the command line says Java is missing,
use the Run button, or point `JAVA_HOME` at the JDK bundled with Android Studio.

**4. Try it**

| Check | How |
|---|---|
| 5 featured products | Open the app |
| Category: 3 top rated, then the rest | Tap a category chip; tap it again to go back |
| Search | Type "jacket" and press search; "zzzz" shows the empty state |
| Product page | Tap any product |
| Enquiry | Product → **Enquire** → fill in name and email → **Send** → "Thank you". The email arrives at http://localhost:8025 |

<details>
<summary>Real phone or another machine?</summary>

The emulator reaches your computer at `10.0.2.2`. For anything else, pass the backend's address:

```bash
./gradlew :androidApp:installDebug -Pofficeworks.baseUrl=http://192.168.1.20:3000/api/v1/
```

</details>

## How it fits together

### Screens

```mermaid
flowchart LR
    Home["Home<br/>featured · category chips · search bar"] -- "tap a product" --> Detail["Product page"]
    Home -- "search" --> Search["Search results"]
    Search -- "tap a product" --> Detail
    Detail -- "Enquire" --> Enquiry["Enquiry form"]
    Enquiry -- "Send" --> Thanks["Thank you"]
    Thanks -- "Back to product" --> Detail
```

### Module dependencies

Arrows point from a module to what it depends on (taken from each `build.gradle.kts`).

```mermaid
flowchart TB
    App["androidApp<br/>MainActivity, manifest"]
    Shared["shared<br/>AppNavHost · Koin wiring"]

    subgraph Features["Feature modules (never depend on each other)"]
        direction LR
        Cat["feature:catalogue<br/>Home · Search · Product page"]
        Enq["feature:enquiry<br/>Enquiry form · Thank you"]
        Future["feature:cart, feature:account, ...<br/>(future: same two dependencies)"]
    end

    UI["core:ui<br/>theme · components · UiError · formatPrice"]
    Data["core:data<br/>Ktor client · DTOs · repositories"]
    Domain["core:domain<br/>models · repository interfaces · use cases<br/>pure Kotlin, depends on nothing"]

    App --> Shared
    Shared --> Cat
    Shared --> Enq
    Shared -.-> Future
    Shared --> Data
    Shared --> UI
    Shared --> Domain

    Cat --> UI
    Cat --> Domain
    Enq --> UI
    Enq --> Domain
    Future -.-> UI
    Future -.-> Domain

    UI --> Domain
    Data --> Domain

    classDef future stroke-dasharray: 5 5,fill:none
    class Future future
```

The rules this enforces:

- `core:domain` is the centre and depends on nothing, so business rules can't leak into Android or network code.
- Features see only `core:domain` and `core:ui`. They never see `core:data`, so the API can change without touching a screen.
- Features never depend on each other. Catalogue opens Enquiry through `AppNavHost` in `shared`, which is the only module that knows every feature.
- `shared` is the only module that knows about `core:data`: Koin binds the repository interfaces to their Ktor implementations there.

**Adding a feature (dotted box):** create `feature:cart` depending on `core:domain` and `core:ui`, add its
repository interface to `core:domain` and the implementation to `core:data`, then register it in `shared`
(one Koin binding and one navigation entry). No existing feature changes.

### Architecture

```mermaid
flowchart LR
    subgraph Android["Android app · Kotlin Multiplatform + Compose"]
        direction TB
        Shell["androidApp + shared<br/>MainActivity · Koin · AppNavHost"]
        Cat["feature:catalogue<br/>Home · Search · Product page"]
        Enq["feature:enquiry<br/>Enquiry form · Thank you"]
        UI["core:ui<br/>theme · components · error messages · prices"]
        Domain["core:domain<br/>use cases · repository interfaces · models"]
        Data["core:data<br/>repositories · Ktor client · safeApiCall"]
        Shell --> Cat
        Shell --> Enq
        Cat --> UI
        Enq --> UI
        Cat --> Domain
        Enq --> Domain
        Data -. "implements" .-> Domain
    end
    subgraph Backend["Backend · Node.js + Fastify"]
        direction TB
        Routes["Routes under /api/v1<br/>zod validation · rate limits"]
        CatSvc["CatalogueService<br/>featured · categories · search"]
        EnqSvc["EnquiryService<br/>+ IdempotencyGuard"]
        Store["FakeStoreProductRepository<br/>cached 5 min, refreshed in background"]
        Mail["SmtpEmailSender"]
        Routes --> CatSvc
        Routes --> EnqSvc
        EnqSvc --> CatSvc
        CatSvc --> Store
        EnqSvc --> Mail
    end
    Data -- "HTTP JSON (API_CONTRACT.md)" --> Routes
    Store -- "GET /products" --> FakeStore[("Fake Store API")]
    Mail -- "SMTP" --> Inbox[("Sales inbox<br/>Mailpit locally")]
    Cat -. "product images only" .-> FakeStore
```

Features never depend on `core:data` or on each other; `shared` wires the concrete classes with Koin.
On the backend, `server.ts` is the only file that picks implementations, so swapping Fake Store or the
email provider is a one-line change there.

### Browsing: Home loads

```mermaid
sequenceDiagram
    actor User
    participant Home as HomeScreen
    participant VM as HomeViewModel
    participant Repo as Use cases + repository
    participant API as Backend /api/v1
    participant FS as Fake Store
    User->>Home: opens the app
    Home->>VM: collects uiState (Loading)
    par in parallel
        VM->>Repo: featured products
        Repo->>API: GET /products/featured
    and
        VM->>Repo: categories
        Repo->>API: GET /categories
    end
    opt catalogue cache empty or older than 5 min
        API->>FS: GET /products
        FS-->>API: about 20 products
    end
    API-->>Repo: JSON
    Repo-->>VM: DataResult Success or Failure
    VM-->>Home: uiState Content or Error
    Home-->>User: category chips and 5 featured products
```

Search, categories and the product page follow the same path with their own endpoints.

### Enquiry: sent exactly once

```mermaid
sequenceDiagram
    actor User
    participant Form as Enquiry screen + ViewModel
    participant UC as SubmitEnquiryUseCase
    participant API as Backend POST /enquiries
    participant Guard as IdempotencyGuard
    participant Mail as Sales inbox
    Note over Form: one Idempotency-Key per form, reused on every retry
    User->>Form: fills in the form, taps Send
    Form->>UC: submit(form, key)
    UC->>UC: validate with the same rules as the backend
    alt invalid
        UC-->>Form: field errors shown inline
    else valid
        UC->>API: POST /enquiries with Idempotency-Key
        API->>Guard: run(key, fingerprint of the body)
        alt new key
            Guard->>Mail: send email to sales
            API-->>UC: 201 with enquiryId
            UC-->>Form: Thank you
        else same key and same body (a retry)
            Guard-->>API: original result, no second email
            API-->>UC: 201 with the same enquiryId
        else same key, different body
            API-->>UC: 409
        else email server down
            API-->>UC: 502, key released so a retry is safe
        end
    end
```

All product data comes from the backend; only product images load straight from the image URLs Fake
Store provides (see DECISIONS.md, "Images").

## Run the checks

One command runs everything in order, like CI: format and lint → unit tests → UI tests → release build →
install. It needs an emulator running, not the backend.

```bash
./scripts/ci.sh          # add --fix to auto-format first
```

On Windows, run it from Git Bash or WSL. Backend checks: `cd backend && npm run check` (also run by
GitHub Actions on every PR that touches `backend/`).

| Step | What it checks |
|---|---|
| 1 | ktlint and Compose rules on every Kotlin file |
| 2 | Unit tests in every module (JVM) |
| 3 | Compose UI tests and whole-app navigation tests on the emulator |
| 4 | Release build with R8 (built, not installed) |
| 5 | Installs the debug app |

After a backend change, refresh the app's contract test data (backend running):
`./scripts/capture-contract-fixtures.sh`.

## Project layout

```
backend/            Node.js + TypeScript API (backend/README.md)
androidApp/         Android entry point
shared/             App shell: navigation and dependency wiring
core/domain/        Models, repository interfaces, use cases (pure Kotlin)
core/data/          API client, DTOs, repositories
core/ui/            Theme (light/dark) and shared components
feature/catalogue/  Home, category filter, search, product page
feature/enquiry/    Enquiry form and thank-you screen
```

## More

- [DECISIONS.md](DECISIONS.md): why it's built this way, assumptions, what was cut, known limitations
- [API_CONTRACT.md](API_CONTRACT.md): the API both sides are built against
- [AI_USAGE.md](AI_USAGE.md): how AI was used, and where it got things wrong
- [CLAUDE.md](CLAUDE.md): rules for AI agents working in this repo
