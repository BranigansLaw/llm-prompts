# React Application Instructions

These instructions apply to all React application development. Follow these guidelines unless the project explicitly overrides them.

---

## New Project Setup

When creating a new React application, ask the user the following questions before scaffolding:

1. **"Will this app be standalone (static SPA) or does it need its own server (SSR/API routes)?"**
2. **"Does this application require authentication? (Auth0 will be used if yes)"**

Based on the answers:

| Answer | Framework | Deployment |
|--------|-----------|------------|
| Standalone / static SPA | Vite + React Router | Azure Static Web Apps (include Terraform) |
| Needs its own server | Next.js (App Router) | Azure App Service or container (do NOT include Terraform — other instruction sets cover this) |

---

## General Principles

- Always use **TypeScript** — never plain JavaScript. All files should use `.tsx` / `.ts` extensions. Use strict TypeScript configuration.
- **Use 4 spaces for indentation** in all TypeScript/TSX files. Do NOT use 2-space indentation.
- Always brace `if`, `else if`, and `else` bodies, including early returns. Put the condition and opening brace on one line, the body on its own lines, and the closing brace on a separate line from the body.
- Use one statement per line. Separate logical steps (validation, a request, updating state) with a blank line; keep statements that perform the same step together.
- Follow React best practices at all times.
- **MANDATORY — DO NOT SKIP**: Before installing, using, or recommending **any** third-party library, you **must** perform an internet search (e.g., Snyk vulnerability database, npm advisories, or general web search) to verify that the library and its dependencies have not been recently compromised or flagged for security vulnerabilities. Do this for **every** dependency before running `npm install`. If you cannot verify a library's safety, inform the user before proceeding.
- When scaffolding a new project, perform an internet search to confirm the latest stable version of the chosen framework (Vite or Next.js) and its CLI command — do not assume a specific version is current.
- Prefer functional components with hooks over class components.
- Keep components small, focused, and single-responsibility. If a component is doing too much, break it into smaller components.
- Use meaningful, descriptive names for components, hooks, and variables.
- Co-locate related files (component, tests, styles) where practical.

## Components

- Each component should do one thing well.
- **One component per file.** Each React component lives in its own file named after it (e.g., `CreateHoldForm.tsx`), and the file's default concern is that component. A container/manager component imports its sub-components rather than defining them in the same file. Do not accumulate several components in one `…Manager.tsx`.
- **Separate pure logic from components.** Non-component helper functions (formatters, error/`status` readers, mappers, constants) do not belong in a `.tsx` file next to JSX. Put them in a sibling module (e.g., `bookingHoldsHelpers.ts`) and import them. A `.tsx` file should export components; a `.ts` helper module should export functions/constants.
- **Route/page files must be thin orchestrators.** They should compose feature components — NOT contain inline UI logic, inline SVGs, or large JSX blocks. If a section of a page has a distinct responsibility (e.g., a form, a picker, an animation, a preview), extract it into its own component under `src/features/{feature}/`.
- Extract reusable logic into custom hooks.
- Lift state only as high as necessary — avoid unnecessary prop drilling.
- Use `React.memo`, `useMemo`, and `useCallback` only when there is a measurable performance need — do not prematurely optimize.
- Prefer composition over inheritance.
- Keep render methods clean — extract complex conditional rendering into separate components or helper functions.

## Routing

- **Standalone apps (Vite):** Use React Router (v6+) with the data router APIs (`createBrowserRouter`, `RouterProvider`).
- **Server apps (Next.js):** Use the built-in App Router file-based routing.

## Forms

- Use **React Hook Form** for form management unless the project already uses a different form library.
- Use **Zod** with `@hookform/resolvers` for schema-based validation.
- Leverage native HTML validation attributes (`required`, `pattern`, `min`, `max`, etc.) via React Hook Form's `register` — do not disable browser validation unless there is a specific reason.
- Wrap forms with `FormProvider` so that any component in the tree can access form state and methods (including programmatic submission) via `useFormContext`.
- For submitting a form from outside the form element or from another component, use `useFormContext().handleSubmit()` or the form's `requestSubmit()` method via a ref.

## Styling

- Use **TailwindCSS** for all styling unless the project already uses a different CSS solution.
- If the project already has an established styling approach (CSS Modules, styled-components, etc.), continue using that instead.

## State Management

- Use **React-Redux** for application state management unless the project already uses a different state management library.
- If the project already has an established state solution (Zustand, MobX, Context API, etc.), continue using that instead.
- Keep Redux slices focused and modular — one slice per domain concern.
- Use Redux Toolkit (RTK) for all Redux code.
- Use RTK Query for data fetching and caching where appropriate.

### Forms + Redux Integration

- Do not sync React Hook Form state to Redux on every keystroke — this defeats RHF's performance model.
- Populate forms from Redux/RTK Query data using `defaultValues`.
- Dispatch to Redux (or trigger RTK Query mutations) only on form submission — the `onSubmit` handler is where RHF and Redux meet.
- Only store in-progress form state in Redux when there is a concrete need (multi-step wizards that persist across routes, undo/redo, or multiple unrelated components reading form values).
- Use `FormProvider` + `useFormContext` to share form methods across components — prefer this over lifting form data into Redux.

## Testing

- All new code must have accompanying unit tests.
- Use React Testing Library for component tests.
- Test behavior and user interactions, not implementation details.
- Each component should have a corresponding test file (e.g., `MyComponent.test.tsx`).
- Aim for meaningful coverage — test the important paths, edge cases, and error states.

## Verification (MANDATORY)

- **After EVERY code change**, you MUST run the following checks before considering the work complete:
  1. `npm run lint` — must pass with zero errors (warnings are acceptable)
  2. `npx tsc --noEmit` — must pass with zero errors
  3. `npx vitest run` — all tests must pass
- Do NOT skip these checks. Do NOT present work as done until all three pass.
- If any check fails, fix the issue immediately and re-run all checks.

## Authentication

- Use **Auth0** for authentication when the application requires it.
- When Auth0 is used, wrap the application with the Auth0 provider and use the Auth0 React SDK (`@auth0/auth0-react`).

### Static SPA sessions (token-mediating backend)

When a static SPA (no server of its own, e.g. Vite on Azure Static Web Apps) signs in against a separate API that issues its own tokens (e.g. TyFi.Auth.Identity), use a token-mediating backend:

- **Access token:** a short-lived JWT kept in memory only and sent as `Authorization: Bearer`. Never write it to `localStorage`, `sessionStorage`, IndexedDB or a cookie readable by JavaScript.
- **Refresh token:** opaque and rotating. The API sets it only as a `Secure; HttpOnly; SameSite=Strict` cookie scoped to the auth path (for example `Path=/api/auth`). Sign-in and refresh responses must not include it in the body. Logout revokes it server-side and expires the cookie.
- **Same site:** host the API on a custom subdomain of the SPA's registrable domain, for example `app.example.com` and `api.example.com`. Do not use `*.azurewebsites.net`; browsers treat it as a third-party site and block the cookie. Allow the SPA's exact origins in CORS with credentials enabled. Never use a wildcard.
- **Request forgery:** cookie-authenticated endpoints accept only `POST`, reject `Origin` values outside the allowlist, and require a custom request header that forces a CORS preflight.
- **Credentials:** send `credentials: 'include'` only to the auth endpoints. Other API calls use the bearer token with `credentials: 'omit'`.
- **Startup and tabs:** restore the session on page load by calling refresh. Run verify, refresh and logout under one cross-tab Web Lock, together with the local state change each triggers. They all replace or clear the one shared cookie, and rotation-reuse detection revokes the whole token family when two tabs redeem the same token. If the Web Locks API is unavailable, do not refresh; let the session expire. If a refresh returns a token for a different user (another tab signed in), reset the session instead of showing the old account's data. Broadcast sign-in and sign-out to other tabs.
- **Failures:** a `401` from refresh means signed out. A network error or `5xx` keeps the cookie and offers Retry.

## Deployment & Infrastructure

> **If the change involves Terraform additions or changes**, follow the shared Terraform instructions in [`terraform.md`](terraform.md).

### Standalone / Static SPA (Vite)

- Deploy to **Azure Static Web Apps**.
- The `dist/` directory (Vite's default build output) is the deploy artifact.
- Include a Terraform file at `infrastructure/main.tf` for provisioning the Azure Static Web App resource unless the user states otherwise.
- Include a **single** GitHub Actions workflow at `.github/workflows/deploy.yml` with three jobs:
  1. **build** — install, lint, type-check (`tsc --noEmit`), `terraform fmt -check` (on the infrastructure directory), test, `vite build`, upload artifact
  2. **terraform** — `init` → `plan` → `apply` (provisions/updates the Azure Static Web App), output the SWA API key
  3. **deploy** — download artifact, deploy to the Static Web App using the API key from the terraform job output
- Use OIDC (workload identity federation) for Azure auth — no client secrets. The pipeline needs `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` as GitHub secrets.
- Use the latest major versions of GitHub Actions: `actions/checkout@v6`, `actions/setup-node@v6`, `hashicorp/setup-terraform@v4`, `Azure/static-web-apps-deploy@v1`.
- Include a README section documenting one-time Azure setup (see `templates/react/README-azure-setup.md` for the full steps).

**Templates:** Use the files in `templates/react/` (relative to this instructions file) as starting points:
- `templates/react/deploy.yml` → `.github/workflows/deploy.yml` (use as-is)
- `templates/react/main.tf` → `infrastructure/main.tf` (replace `{{APP_NAME}}` with the project name)
- `templates/react/README-azure-setup.md` → append to the project's `README.md` (replace `{{APP_NAME}}` and `<GITHUB_ORG>/<GITHUB_REPO>` with actual values)

### Server App (Next.js)

- Do not include Terraform or infrastructure files — other instruction sets cover server-based deployments (Azure App Service, containers, etc.).

---

## Project Structure

### Standalone / Static SPA (Vite + React Router)

```
src/
  components/         # Reusable UI components (shared across features)
  features/           # Feature-specific components and logic (one folder per feature/page)
  hooks/              # Custom hooks
  store/              # Redux store, slices, and middleware
  utils/              # Utility functions
  types/              # Shared TypeScript types
  routes/             # Route definitions and page components (thin orchestrators only)
  App.tsx
  main.tsx
infrastructure/       # Terraform files (if static site)
.github/workflows/    # CI/CD (deploy.yml)
```

**Feature folder convention:** Each page/feature gets its own folder under `src/features/` (e.g., `src/features/editor/`, `src/features/setup/`, `src/features/pdf/`). Page-specific components live here — NOT in the route file and NOT in the shared `src/components/` folder. Only truly reusable components (used by 2+ features) belong in `src/components/`.

### Server App (Next.js App Router)

```
app/
  layout.tsx          # Root layout
  page.tsx            # Home page
  (routes)/           # Route groups
components/           # Reusable UI components
features/             # Feature-specific components and logic
hooks/                # Custom hooks
store/                # Redux store, slices, and middleware
utils/                # Utility functions
types/                # Shared TypeScript types
```

---

## Scope

These instructions are **React-specific only**. They do not cover:

- Backend services — see [`azure-functions.md`](azure-functions.md)
- Terraform details beyond what is listed above — see [`terraform.md`](terraform.md)
- Database design
- CI/CD pipelines beyond the deploy.yml workflow for static hosting
