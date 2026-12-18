# Elwood Portal

Management UI for Elwood pipelines, built with Next.js and Monaco.

Elwood's goal is to keep integration logic portable across hyperscalers. Azure is the first published native cloud deployment; AWS and Google Cloud support are planned, with no committed release dates. The [cloud portability roadmap](https://github.com/max-favilli/elwood/blob/main/docs/cloud-portability.md) covers provider packages, installation and migration.

New to Elwood? Read the [Pipelines introduction](https://github.com/max-favilli/elwood/blob/main/docs/pipelines.md), then follow [Build your first integration](https://github.com/max-favilli/elwood/blob/main/docs/first-integration.md). The tutorial covers YAML, a DSL script, real/mock tests, deployment and execution inspection using local demo systems. The backend's [documentation home](https://github.com/max-favilli/elwood/blob/main/docs/README.md) organizes the remaining guides and references.

## Local workspace

Use Node.js 22+ and the .NET SDK selected by the backend's `global.json`.
Clone the repositories into sibling folders:

```text
workspace/
├── elwood/
└── elwood-portal/
```

From `elwood-portal`, install dependencies and start both applications:

```sh
npm ci
npm run dev:all
```

The portal runs at http://localhost:3000 and the Runtime API at
http://localhost:5000. Ctrl+C stops both process trees. The API runs from its
project directory so its pipeline and local secret paths resolve correctly.
`start-dev.ps1` and `start-dev.sh` invoke the same launcher and can be called
from another working directory. Keep ports 3000 and 5000 free.

For a separately hosted API, set `NEXT_PUBLIC_API_URL` in `.env.local` and
start just the portal with `npm run dev`.

## Management access and deployment

`dev:all` creates a loopback-only management token and prints its file path. Paste that file's contents into the portal's management sign-in screen. The token stays in this browser tab's session storage until sign-out or tab closure. The playground does not require sign-in. A separately started API denies management access until identities are configured; there is no anonymous management fallback.

Save draft and Validate never publish a pipeline. Test draft runs the current editor snapshot synchronously, with an explicit choice between real systems and mock fixtures. Save the draft, then use **Deploy** to activate that exact revision. Conflicting edits return a reload/reconcile error. Existing filesystem pipelines remain live and display **Migrate existing deployment** before draft editing is enabled. Execution history shows the exact revision used.

For shared credentials, permission scopes, secret grants and the legacy migration procedure, see the backend's [management and deployment guide](https://github.com/max-favilli/elwood/blob/main/docs/management-and-deployment.md). Native Azure catalogs, item inspection, selected retry and acknowledged replay are available in the explicitly enabled distributed runtime.

## Deldo and Eagle pilot installation

Use the compatible backend release and operating limits in the [versioned pilot handoff](https://github.com/max-favilli/elwood/blob/main/docs/pilot-handoff.md). Provisioning, hosting costs and business-system acceptance belong to the consumer project. `dev:all` starts a filesystem development runtime; it does not provision Azure or enable the cloud distributed profile. Draft real/mock testing remains available locally.

For a deployed runtime, set `NEXT_PUBLIC_API_URL` to its HTTPS origin **before** `npm run build`; the browser bundle embeds this value. Run `npm ci`, `npm run build` and `npm start` on the consumer's approved Node.js 22+ host. Configure HTTPS in front of the portal and its exact origin in the runtime's CORS allowlist. Do not put management tokens or connector secrets in `NEXT_PUBLIC_*` settings. Sign in with a scoped runtime identity and verify draft testing, execution/item inspection, selected retry and replay permissions before granting team access.

The backend handoff includes separate installation smoke commands for Deldo and Eagle. A successful portal build does not establish runtime readiness, secret access, retention health or safe SAP/SQL retries.

## DSL alignment and validation

The portal pins the TypeScript DSL package `@elwood-lang/core` to 0.7.28.
This matches the Core/Json 0.7.28 language release, including the [per-evaluation clock API](https://github.com/max-favilli/elwood/blob/main/docs/replay-clock.md) for hosts that replay scripts. The playground uses the default live clock. Keyword property names such as `$.from.address` remain supported.
It uses the published package, so production builds do not depend on
the sibling checkout. When upgrading the DSL, update the dependency and lockfile
together, then refresh and verify the bundled examples:

```sh
npm run examples:sync
npm test
npm run build
npm run lint
```

Only `examples:sync` requires the sibling repository. The gallery preserves
fixture bindings and wraps CSV/XML/text inputs as JSON strings for the JSON
input editor. The example suite checks the installed DSL against their expected
outputs. For the two crypto examples, it instead verifies the unsupported-runtime
diagnostic: `hash()` and `rsaSign()` currently depend on CommonJS `require` and
are unavailable in browsers and native Node ESM. The other 111 examples are
checked against their expected outputs.

Real-system draft tests can call and change configured destinations. Choose **Mocks** for isolated fixture-based execution; an execution's test label alone does not make real connector calls a dry run.

## Local draft tests

Open a draft, choose **Test draft**, then explicitly select **Mocks** or **Real systems** under **Connectors**. Run stays disabled until a mode is selected. Mock mode offers **Replace fixtures with template** for the current editor snapshot. Edit response bodies and optional `expectBody` assertions, enter the trigger JSON and run. **Steps and data** shows transformed data, diagnostics and connector calls; the same inspection is available under **Executions**.

Both sync and async definitions run synchronously for local tests without saving or deploying. Real tests use the host's test secret grants and can change external systems. Mock runs cannot contact real systems or access secrets. Supported connectors include HTTP Basic/OAuth2, SQL Server procedures and Azure Blob reads/writes. Retry/resume/replay applies to deployed durable executions. Local supplied-trigger tests do not subscribe to RabbitMQ or Event Grid. See the backend's [local testing guide](https://github.com/max-favilli/elwood/blob/main/docs/local-testing.md) for the JSON contract and API details.

### Public HTTP sample pipelines

Choose **New Pipeline → Start from** for Order echo, Cart creation and delivery, HTTP 503 failure or HTTP timeout. Each creates a draft with a unique name/endpoint and includes synthetic input and mock fixtures in **Test draft**. Select **Mocks** or **Real systems** explicitly. The error/timeout examples intentionally fail; their expected outcomes are shown in the panel.

The cart example defaults to Postman Echo for delivery. Replace its output URL with your own Webhook.site receiving URL to inspect delivered requests there. See the backend's [public HTTP examples](https://github.com/max-favilli/elwood/blob/main/docs/examples/public-http/README.md) for setup, limitations and verification. `npm run samples:sync` regenerates the checked-in sample bundle from the sibling backend repo; standalone portal clones use that bundle directly.

### Connector samples

The same **Start from** gallery includes authenticated orders, product SQL/SAP and Deldo supplier imports. All three run with bundled mocks and no credentials. Real tests require host-owned Test secret/identity grants; deployment uses separate Run grants. **Steps and data → Connector calls** shows SQL/Blob operation metadata and results/receipts as well as HTTP headers/bodies. See the backend's [connector contracts](https://github.com/max-favilli/elwood/blob/main/docs/connectors.md) and [connector examples](https://github.com/max-favilli/elwood/blob/main/docs/examples/connectors/README.md) for prerequisites. The Deldo example includes its `.elwood` scripts and returns five offers/six rejected rows from synthetic CSV.

Historical M5 visual verification (7 October 2026): the Deldo mock flow completed through the portal; Blob metadata and SQL/Blob receipts were expanded, and the SQL receipt was reopened from execution history. See the backend’s `docs/implementation-plan.md` for that checkpoint and the [pilot handoff](https://github.com/max-favilli/elwood/blob/main/docs/pilot-handoff.md) for the subsequently released cloud hosting and retention behavior.


## Portal verification

Use Node 22 (matching CI), then run `npm ci`, `npm test`, `npm run test:components`, `npm run lint`, `npx tsc --noEmit` and `npm run build`.

`npm test` passes 121 tests: 113 DSL example fixtures and eight gallery/helper/API/sample checks (the separate live Azure browser test is opt-in and skipped locally). `npm run test:components` now passes **24** Vitest/React Testing Library tests. They cover authoring, real/mock selection, exact unsaved snapshots, save-before-deploy, conflict display, permissions, execution inspection/recovery acknowledgements, keeping saved tokens on non-401 failures, terminal polling, distributed item selection/inspection/retry commands, replay capability gating/lost responses and partial stage counts. Browser-dependent editor boundaries, routing/session context and network calls are mocked. These are component tests, not a new browser walkthrough.

The earlier dependency warning about Next.js 16.2.3/Axios was historical: the second-review package upgraded Next to >=16.4.0 and Axios to >=1.20.0. Re-run `npm audit` at release time; an old audit is not a current security guarantee.

On 3 November 2026, the compatible patch refresh resolved Next.js to 16.4.4, DOMPurify to 3.4.17 and follow-redirects to 1.16.2. `npm audit --omit=dev` reported zero vulnerabilities. The full development dependency audit still reported 16 moderate and two high advisories, which were not addressed in that refresh. The standard production build passed with the updated Next.js version.

On 17 December 2026, the dependency security refresh updated Next.js and `eslint-config-next` to **16.5.3**, the Monaco DOMPurify override to **3.5.1**, and the affected transitive dependencies, including Vite, cross-spawn, Undici, Zod, semver and TypeScript ESLint. The DOMPurify override remains necessary because Monaco 0.57.0 pins an older version; the patched version addresses its [template sanitization advisory](https://github.com/cure53/DOMPurify/security/advisories/GHSA-hrxw-jjj6-2g2j). Next.js and Vite include the fixes described in their [Next.js](https://github.com/vercel/next.js/security/advisories/GHSA-mfr8-8qww-v76h) and [Vite](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7) advisories.

A fresh `npm ci`, `npm audit` and `npm audit --omit=dev` report **zero vulnerabilities**, down from 15 affected packages (two critical, three high and 10 moderate). Validation passes 121 Node tests (one opt-in live Azure test skipped), 24 component tests, type checking and the production build; the build succeeds on its first attempt without the earlier security warning. Lint has no errors and the same three existing hook-dependency warnings. Elwood DSL remains pinned to 0.7.27. These audit results are dated observations; rerun both audits when updating or releasing dependencies.

The 18 December 2026 DSL alignment to 0.7.28 passed the same 121 Node tests, 24 component tests, type check and production build. Installation reports zero dependency vulnerabilities; lint retains the same three hook-dependency warnings. The playground continues to use the live clock unless its host explicitly supplies the new evaluation option.

## Distributed item controls

For an execution with a distributed work profile, **Steps and data → Work items** provides stage selection, journal-derived stage counts with their observation interval/coverage, status filtering, ordinal lookup, bounded pages and item/attempt details. Input/output/receipt previews load only when requested. Empty filtered pages can have a next page; page counts cover that page. Stage counts are interval observations, not an atomic live snapshot, and missing/corrupt observations are unknown. Polling stops for terminal executions; refresh remains available.

After the execution settles as Failed/AwaitingReview, operators with recovery permission can select failed items, confirm their exact ordinals/attempts and retry them on the original revision. Uncertain writes require a separate acknowledgement. A lost response retains the request ID and offers **Resend retry request**; rejected selections remain visible. Completed items cannot be newly selected. Whole-step resume remains hidden. Explicit whole-execution replay creates a fresh run using the original or a selected published revision; it requires separate repeated-delivery and uncertain-write acknowledgements. Replay checks installation support, and preserves the request ID/options after a lost response. File-content suppression still applies unless force processing is selected.

The matching API routes, replay controls, bounded cleanup and finite accounting are wired into the backend's explicitly enabled distributed Azure/Redis profile. Consult the [pilot handoff](https://github.com/max-favilli/elwood/blob/main/docs/pilot-handoff.md) for the published version, installed-profile evidence, measured limits and consumer acceptance gates. Existing local/ordinary deployments do not enable distributed execution automatically.
