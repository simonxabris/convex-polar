---
"@convex-dev/polar": minor
---

Upgrade to Polar SDK 1.x and the 2026-10 API, support unit-based and tiered metered prices, and add a component-hosted webhook endpoint. (#100)

Upgrade `@polar-sh/sdk` to 1.x alongside the component and pin the Polar webhook endpoint to `2026-10`. Webhook callbacks and direct SDK results now use snake_case fields and timestamp strings. Existing app callbacks can keep `registerRoutes`. For built-in sync alone, mount the component with `httpPrefix: "/polar"` and bind `POLAR_WEBHOOK_SECRET` to serve the same URL. Existing component data is readable without a migration.
