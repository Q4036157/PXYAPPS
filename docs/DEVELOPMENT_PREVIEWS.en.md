# Development Preview Guide

In addition to public demos, PXYAPPS can provide controlled previews for active quantitative software customization and open-source adaptation work. A development preview helps a client review progress and confirm requirements. It is not a production environment or final deliverable.

## Preview Types

| Environment | Audience | Update method | Expected state |
| --- | --- | --- | --- |
| Shared `preview` | Developer and authorized clients | Reloads or rebuilds after saved changes | Debugging, unfinished work, and temporary errors are expected |
| `public_demo` | Registered users | Uses the latest checked commit | Main evaluation flows should remain available |

The developer and authorized clients access the same shared preview instance, so they see the same code state, build identifier, and update time. A build watcher generates the shared frontend output without exposing a development debugging server to clients. A preview may contain uncommitted changes and displays its base commit, dirty state, build identifier, and update time. The public demo uses only a committed revision that passed checks.

## Access and Privacy

- Shared previews validate both the signed-in account and project permission.
- An unlisted URL is not an access-control mechanism.
- Preview pages are excluded from search indexing. Client names, requirements, and preview addresses are not listed in the public catalog.
- Code branches, configuration, uploaded files, databases, and task results are isolated between clients.
- Internal server addresses, filesystem paths, service credentials, and other client information are not returned to the browser.

Do not submit real exchange, broker, MT4/MT5, or wallet credentials to a preview. Testing a private integration requires a separately agreed credential-handling method, test account, permission scope, and cleanup procedure.

## Updates and Feedback

A preview displays its base commit, dirty state, build identifier, and update time. If a saved change fails to reload or build, the page should show the failed update state while the public demo continues serving its latest successful commit. Useful feedback includes:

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
