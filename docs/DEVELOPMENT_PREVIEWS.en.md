# Development Preview Guide

In addition to public demos, PXYAPPS can provide controlled previews for active quantitative software customization and open-source adaptation work. A development preview helps a client review progress and confirm requirements. It is not a production environment or final deliverable.

## Preview Types

| Type | Audience | Update method | Expected state |
| --- | --- | --- | --- |
| Developer live environment | Developer only | Updates after a file is saved | Debugging, interruptions, and temporary errors are expected |
| Client preview | Authorized clients | Updates after a committed revision is built | Progress is visible; short restarts may occur |
| Public demo | Registered users | Uses the latest checked revision | Main evaluation flows should remain available |

Clients do not connect directly to the developer's live debugging server. A client preview is built from a committed revision so the displayed version can be identified, diagnosed, and restored to the latest usable state.

## Access and Privacy

- Client previews validate both the signed-in account and project permission.
- An unlisted URL is not an access-control mechanism.
- Preview pages are excluded from search indexing. Client names, requirements, and preview addresses are not listed in the public catalog.
- Code branches, configuration, uploaded files, databases, and task results are isolated between clients.
- Internal server addresses, filesystem paths, service credentials, and other client information are not returned to the browser.

Do not submit real exchange, broker, MT4/MT5, or wallet credentials to a preview. Testing a private integration requires a separately agreed credential-handling method, test account, permission scope, and cleanup procedure.

## Updates and Feedback

A preview may display a version label or short commit identifier and update time. If a new revision fails to build or pass checks, the entry may continue serving the latest successful version. Useful feedback includes:

- The preview version and time of the issue.
- Steps taken and the expected result.
- The actual behavior or error message.
- A redacted screenshot or sample dataset when relevant.

Feedback supports continued implementation and does not by itself constitute acceptance. Milestone acceptance, source delivery, deployment, data migration, maintenance duration, and fees remain governed by separately agreed written terms.

## Availability and Data

- A development preview may rebuild, restart, throttle requests, or become temporarily unavailable.
- Preview data may be cleared during upgrades, fixes, or test completion.
- Previews do not include production service levels, disaster recovery, or long-term data guarantees.
- Stable dedicated environments, fixed versions, and durable data require a separate deployment and delivery plan.
- Market data, indicators, models, AI output, and backtests remain subject to the repository's usage and risk notice.
