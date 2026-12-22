# Test fixtures

Fixtures are synthetic or sanitized live responses. They contain no real names, ISU numbers or other personal data.

- Files without a `-live` origin below come from the MIT-licensed
  [my-itmo-api](https://github.com/alllexey-dev/my-itmo-api) KMP fixtures
  (`kmp/fixtures/<area>/<case>.json`, commit `9bac3ed`).
- `widgets/*.json` are the golden HTTP fixtures of ITMO.Widgets Backend
  (`src/test/resources/contract/http/<area>/<case>.json`, alllexey-dev/itmo-widgets-backend#58, commit `97f6a74`).
- These files were captured from the live services and passed through
  `scripts/sanitize-fixture.ts`, which keeps only the response shape:
  - `my-itmo/recordbook/specializations.json`
  - `my-itmo/finances/income.json`
  - `my-itmo/dormitory/{status,periods,contracts}.json`
  - `my-itmo/booking/my.json`
  - `my-itmo/queues/archive.json`
  - `my-itmo/sport/competitions.json`
  - `my-itmo/election/availability.json`
  - `my-itmo/booking/*.json`
  - `my-itmo/requests/{catalog,template,dictionary,details}.json`
  - `my-itmo/sport/competition-limits.json`
  - `bars/groups-live.json`

Never commit raw captures. Run new ones through the sanitizer first.
