# @urbankitstudio/cli Changelog

## Unreleased

- `uks plans` prints two limits where it printed one `QUOTA`: `DISCOVERY` (keyed `lookup` and county calls per UTC
  day, from the server's new `discovery_quota`) and `OWNER-DATA QUOTA` (`owner_data_quota`, `-` on Free). The
  hosted API stopped charging keyed lookups to the plan quota: Starter now gets 1,000 lookups a day and keeps its 150
  owner-data units a month apart. Against an older server the CLI prints `-` for discovery and `quota` as before.
- `uks lookup --help` and the README's `unbilled-limit` row state the new limits.
- A Starter, Studio or Pro trial now gets the plan's full daily discovery limit; only owner data stays capped at
  500 a day until the first paid invoice. `uks plans` labels the trial limit as owner data:
  `7-day trial (500 owner-data units / day during the trial; terms below)`, and the README's lookup row drops the
  old 500-during-a-trial discovery figure.

- The CLI's copies of the coverage and access cores (synced from `@urbankitstudio/atlas` 0.9.29): `uks county` for a
  county the atlas records without an endpoint prints the county office's phone on the `County office:` line, when the
  record has one, and the line after it, "You can ask this office to publish a public parcel map service or to let
  UrbanKit Studio use its parcel data." A record that sets `coverage.requestable: false` gets the office without that
  line. `--json` `coverage.county_office` gains `phone`. The dependency range is still
  `@urbankitstudio/atlas` ^0.9.25, which an install resolves to 0.9.29 once that is on npm, so the five records added
  in 0.9.29 reach `uks county` then.
- `lookup` on a paused county: the `County office` row lists the phone when the answer carries one, and a new
  `Ask the office` row prints the server's `office_ask` beneath it.
- `request-county`: the hosted API now returns a `coverage` block on an accepted request for ANY county the atlas
  records without an endpoint (not only `coverage.requestable: false` ones), and the CLI prints its text after the
  accepted lines, as before.

## 0.1.11 (2026-12-15)

- The bundled data moves to `@urbankitstudio/atlas` ^0.9.25 (from ^0.6.30), so `uks county` and `uks find` know every
  county in that release. The records that set `coverage.requestable: false` (Coweta GA, and from 0.9.25 Charleston
  SC, Lexington SC and Thurston WA) now answer with their summary, the county office and "For these records, contact
  the county office above.", with `request: null` and no `uks request-county` line.
- `request-county`: when the server's accepted answer carries a `coverage` block (it does only for a county whose
  record sets `coverage.requestable: false`), the request is still stored, and the CLI prints the block's text after
  the accepted lines: why we do not have the county and its county office. Every other accepted answer prints as
  before. `--json` passes the block through unchanged.
- `uks county`: every record with no endpoint whose coverage block has a summary (every such record in the bundled
  data, ordinary and requestable:false alike) now gives that summary as its owner answer: `--json` `owner.why_none`
  is the summary, where it used to be "This county publishes no public parcel REST endpoint." That sentence was false
  for many of them, which publish a layer we do not index (Catoosa GA's has parcel numbers and addresses but no owner
  names; Coweta GA declined its licence terms). A record with no coverage block keeps the old sentence, and
  `Public REST: no` is unchanged. The text output prints that summary once, in the coverage block: the `Owner data:`
  line is left out when it would repeat it, and kept when the owner answer says something else.

## 0.1.10 (2026-12-15)

- The CLI's copy of the coverage core (`src/coverage-core.ts`, synced from `@urbankitstudio/atlas` 0.9.24) honours
  `coverage.requestable: false`: for a record that sets it, `uks county` carries `request: null` and
  `coverage.requestable: false`, and the text ends with the county office and "For these records, contact the county
  office above." in place of the recheck line and the `uks request-county` command. Every other county's answer is
  unchanged, with no `requestable` key.
- The CLI's bundled data is still `@urbankitstudio/atlas` ^0.6.30, which has no record that sets the field, so Coweta
  County, Georgia's answer reaches `uks` only after that dependency moves to ^0.9.24, a follow-up once 0.9.24 is on npm.

## 0.1.9 (2026-11-22)

- `plans`: a plan with a free trial prints the daily limit that applies during the trial, and that the trial
  has terms, beside its `7-day trial` note: `7-day trial (500 / day during the trial; terms below)`. The terms
  (the trial takes a card only, and each card gets one free trial in any 12 months) print once under the table
  as `Trial terms: ...`, in the server's own sentence. Both come from two new fields on `GET /api/v1/plans`,
  `trial_daily_limit` and `trial_terms`. A plan whose trial does not lower its quota (Starter) prints
  `7-day trial (terms below)`; a plan that never trials carries null for both and prints as before, as does
  the answer of a server that sends neither. `--json` passes both fields through unchanged.

## 0.1.8 (2026-10-20)

- `lookup` and `county`: the `County office` row prints the office's email after its url when the answer carries
  one (`county_office.email`, which `@urbankitstudio/atlas` 0.6.42 adds to the paused and coverage answers from
  the record's `contact.email`); a null email prints nothing after the url, as before. `--json` passes the field
  through unchanged.
- `src/access-core.ts` and `src/coverage-core.ts` (the synced copies of the atlas cores) carry
  `county_office.email` from 0.6.42.
- `lookup` and `county`: a county whose record carries `credit` (the publisher's required statement,
  `@urbankitstudio/atlas` 0.6.42) prints it verbatim as `Data credit: ...`, after the endpoints (`lookup`, from
  the hosted answer's `county.credit`) or after the notes (`county`, from the bundled record). `--json` carries
  it as `county.credit` (`lookup`, passed through) and `credit` (`county`, null when the record names none).
- Metadata only. The package author and the license holder now name UrbanKit Studio LLC.

## 0.1.7 (2026-10-18)

- `request-county` for a county the atlas already serves prints `<County>, <ST> is already in the atlas:
  <page url>.` and `No request was stored.`, exit 0, instead of "accepted". `POST /api/atlas/request` now
  answers such a county with a 200 `{status: "already_indexed", county_name, state_abbrev, page_url}` and
  stores nothing; `--json` passes that object through unchanged.

## 0.1.6 (2026-10-18)

- `lookup` for a county paused because its own GIS server is down (the hosted answer's paused `coverage` block with
  reason `upstream-broken`) reads as down, not as a pause: the one sentence `@urbankitstudio/atlas` 0.6.40 exports as
  `countyDownMessage()` ("Chester's GIS server is down on the county's end, so its parcel data can't be reached right
  now. Try again later, or use the county office's own site.") prints first, and the `Terms` row is left out, since no
  terms bear on it. The other rows (`Paused`, `Surfaces`, `Why`, `Since`, `County office`, `County page (free)`) and
  `--json` are unchanged.
- `src/access-core.ts` (the synced copy of the atlas access core) carries `countyDownMessage()` from 0.6.40.

## 0.1.5 (2026-10-18)

- `lookup` for a county that is paused (its terms or a law forbid paid use) prints the hosted answer's paused
  `coverage` block: what is paused (the preset, and the `Surfaces` by name), `Why`, `Terms` (the citation), `Since`, the county office and the free county
  page. `--json` passes the block through unchanged (`status: "paused"`, `preset`, `paused`, `reason`, `why`,
  `citation_url`, `since`, `county_office`, `free_alternatives`, `request: null`). A paused lookup is not billed.
- `src/access-core.ts` is a copy of `@urbankitstudio/atlas`'s paused-answer core (0.6.39), written by the monorepo's
  sync, until the dependency floor reaches the release that exports it. Offline commands are unchanged: which
  counties are paused is live data from the hosted API.
- `src/coverage-core.ts` (the synced copy of the atlas coverage core) drops an apostrophe from a county name in the
  `request` hint, as `@urbankitstudio/atlas` 0.6.39 does: `Prince George's` gives `prince-georges-county`.

## 0.1.4 (2026-10-17)

- `county` and `find` documents for a county we do not serve carry a `coverage` block: `status`
  (`"not-in-atlas"` for a county the atlas lacks, which may also be a misspelled name, `"no-public-data"` for
  one recorded with no public parcel endpoint), `reason`, `why`, `checked`, `recheck` (the next planned check,
  or null), `county_office`, `county_product` (the county's own paid channel, only when it sells the data),
  `request` and `message`, the whole block as
  text. The top-level `request` is that same object, so either can be POSTed. The block is the one the hosted
  API and MCP tools return, built by the same code (`src/coverage-core.ts`, a copy of `@urbankitstudio/atlas`'s
  `coverageAnswer` until the dependency floor reaches the release that exports it).
- The request body is the one every surface builds for the same county: `county_fips` with `county_name` and
  `state_abbrev` when the code is known, otherwise `state_slug` and `county_slug`, the same however the name
  was typed. The request `message` is the shared text the API and MCP tools send, and for a county with
  no public data it says we recheck such counties without promising to add them. The CLI's own `command` and
  `missing` fields stay.
- Human output for such a county, from `county`, `find` and `lookup`, prints the block's `message` verbatim:
  why, the check date and the next one, the county office and product, a spelling check for a name the atlas
  lacks, and how to request the county. A hosted answer that predates `message` still gets the `Why`, `Checked`,
  `County office`, `County product` and `Request it (free)` rows.
- `lookup` help and README: a keyed call for a county we do not serve, or one that fails on our side, no
  longer keeps its quota unit.
- A fourth 429 reaches `lookup`: `unbilled-limit`, sent once an account (all of its keys together) has made
  as many lookups in a UTC day that charged nothing as its quota number, at most 10,000 (500 on Free). A
  charged call never counts, nor does an upstream outage (a 502, 503 or 504; a 500 counts), a pay-as-you-go
  answer for a served county from a stale cached geocode, or a pay-as-you-go 402 `usage_not_recorded` other
  than one whose `op` token was minted for another address or another tool. It exits 3 like the others, with
  the server's message, the cap in `limit` and the body's `reset` (the next 00:00 UTC) in `reset_at`; the
  README's exit-code table lists it.

## 0.1.3 (2026-10-14)

- `lookup` takes `--op <operation_id>`, sent as `?op=`. A pay-as-you-go lookup whose billing could not be
  confirmed answers 402 with an `operation_id`; retrying the same address with it within 20 hours of the
  original request is never billed twice. The id contains a `|`, so quote it in the shell. A value that is
  not an operation id is refused locally (exit 2, `bad-arguments`), because the server would ignore it and
  bill a new lookup.
- A 402 that carries an `operation_id` prints it, with the `--op` retry, and `--json` puts it in the error
  document as a top-level `operation_id`. The exit code is unchanged (1).
- The server binds an operation id to the address it was issued for. With `--op` and a different address,
  a chargeable answer is refused and nothing is billed, and an answer that is not chargeable is returned as
  if no `--op` were sent.

## 0.1.2 (2026-10-13)

- `county` and `find` documents carry `pagination` (`"supported"` or `"unsupported"`) and `max_record_count` per
  endpoint, read from the atlas record's `supportsPagination` and `maxRecordCount` (published on the two
  Mississippi statewide layers from `@urbankitstudio/atlas` 0.6.30). On a layer that refuses pagination the
  `search_note` ends with the same sentences the hosted MCP writes: send one request without
  `resultRecordCount` or `resultOffset`, read at most `max_record_count` rows, and narrow the query when
  `exceededTransferLimit` is set, since no page 2 exists.
- `county` and `lookup` human output print a `Pagination` row and that note for such a layer, and nothing new
  for a layer that pages.
- No `uks` command sends an ArcGIS query itself; the documents above are how the CLI honours the flag.
- The dependency range moves to `^0.6.30`, the atlas release that defines the two keys. They are still read
  structurally, so older data, where every layer pages, keeps working.

## 0.1.1 (2026-10-10)

- The `bin` entry is `dist/uks.js` (no leading `./`), the form npm normalizes to, so `npm publish` no longer warns that it auto-corrected `package.json`. The `uks` command was installed either way.
- The README's install section shows the published package.
- First release published from `urbankitstudio/cli` over npm Trusted Publishing (OIDC), with provenance.

## 0.1.0 (2026-10-10)

First version of `uks`, the UrbanKit Studio command line.

### Commands

- `plans`, `whoami`, `usage` read the v1 account API (`/api/v1/plans`, `/api/v1/me`, `/api/v1/usage`).
- `states`, `find`, `county` answer offline from the bundled `@urbankitstudio/atlas` data (`^0.6.19`).
- `lookup` calls `GET /api/atlas/lookup`, keyless or keyed.
- `request-county` calls `POST /api/atlas/request`, free and keyless.
- `login` and `logout` manage a saved key; `UKS_API_KEY` takes precedence.

### Conventions

- `--json` prints one JSON document on stdout, for errors too.
- Exit codes: 0 success, 1 refused, 2 could not run, 3 rate limit, quota or county-request budget exhausted.
- `--api-base` and `UKS_API_BASE` point the CLI at another origin. A key is never sent over plain http
  except to a loopback address (localhost, ::1, 127.0.0.0/8).
