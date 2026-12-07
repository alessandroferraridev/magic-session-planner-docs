# Magic session planner

Development plan for a mobile app to organize in-person Magic: The Gathering sessions worldwide. The API uses NestJS; the iOS/Android/web app uses React Native with Expo. First distribution: a sideloaded Android APK and a web version on Vercel, both with Google sign-in; Apple sign-in and store publication are deferred (2 December 2026). Sessions hold several games, each with its own scoreboard (7 December 2026).

The repositories currently contain the development plan and bootstrap files. Application scaffolding, provider registrations, CI suites and deployment are implementation work in the roadmap. All-format hosting support is accepted, including official, community, historical, digital-at-a-physical-gathering and structured custom profiles. No product decision remains open.

## Documentation by topic

Each document owns the rules for its topic. Other documents link to those rules rather than maintain separate decision summaries.

| Topic | Document | Owns |
| --- | --- | --- |
| Product | [Product scope](./product-scope.md) | Audience, hosting/joining, post-start leaving, blocking, deletion, demo experience and MVP acceptance |
| Formats | [Formats and configuration](./formats.md) | Complete catalogue, rule revisions, preparation, teams/roles, custom formats and host fields |
| Authentication | [Authentication](./authentication.md) | Google/Apple flows (Apple prepared, disabled), provider availability, onboarding, identity linking, tokens, callbacks and revocation |
| Architecture | [Architecture](./architecture.md) | Stack, modules, repository boundaries, geographic search and localization design |
| Data and contracts | [Data and API](./data-and-api.md) | Entities, endpoints, immediate safety transactions, numeric admission limits and seat allocation |
| Notifications and jobs | [Delivery and recovery](./delivery-and-recovery.md) | Command outcomes/idempotency, snapshot/event ordering, push, lifecycle jobs and recovery without polling |
| Operations | [Operations](./operations.md) | Free infrastructure, environments, quotas, support operations, retention and backup/restore duties |
| Tests | [Testing strategy](./testing-strategy.md) | Unit/integration/E2E suites, test tools/runners, coverage, fixtures and CI gates |
| Release readiness | [Quality and release](./quality-and-release.md) | Performance/privacy checks, isolated store-review demo, release evidence and rollback readiness |
| Games and scoreboard | [Session games and scoreboard](./scoreboard.md) | Games within a session, guests, life/poison/commander counters, results, summary and their API |
| Web | [Web target](./web.md) | Browser build, Vercel hosting, CORS, web sign-in, storage and platform differences |
| Visual design | [Visual design](./design.md) | Dark blue/violet direction, colour tokens, design references, card-art format picker and artwork licensing |
| Development | [Development roadmap](./development-roadmap.md) | Ordered implementation steps, dependencies and completion checks |
| Git | [Git workflow](./git-workflow.md) | Branch roles, pull requests, GitHub protections, staging and release promotion |
| User guide | [User guide](./guide/README.md) | How to use the app (English and Italian), with screenshots captured by the device E2E job; updated with each step that changes what users see |

Start with product scope, then architecture and the roadmap. Consult the dedicated specification when implementing a feature and update that document when its requirements change.

## Workspace layout

```text
magic-session-planner-project/
  magic-session-planner-docs/         Shared specifications and development plan
  magic-session-planner-app/          React Native app and its tests/builds
  magic-session-planner-api/          NestJS API, schema, migrations and API tests
```

These are independent Git repositories. Keep them beside each other so relative cross-repository documentation links resolve. The parent workspace is not a Git repository.

All three repositories use protected `dev` as the default branch and `main` for release milestones. Routine work starts from `dev` and integrates through pull requests under the Git workflow. Existing GitHub rulesets are configured; real CI checks and delivery pipelines are roadmap tasks.
