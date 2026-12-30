# livetennisapi 0.2.2

* From 30 December 2026, `rankings()` needs the Ultra plan in both modes, and
  so does `player_stats()`. A Pro subscription that was active when the
  change took effect keeps these while it runs. Pro is the Basic data with 10,000 calls a
  day and 300 a minute.
* An `lta_plan_error` now carries `upgrade_tier`, the plan the API names in
  the 403 body, upper-cased. It is `NA` when the API names none.
* The 403 `upgrade_required` message names a plan only when the API named it.
  Otherwise it says the endpoint needs a higher plan.

# livetennisapi 0.2.1

* jsonlite moves from Suggests to Imports. httr2 reads every response with
  jsonlite but does not install it, so on a clean install of 0.2.0 every call
  stopped with an error asking for jsonlite.
* New vignette, "Today's tennis fixtures in R": read the schedule, reshape the
  tibble and chart fixtures by tour and hour. It builds from recorded responses
  in `inst/extdata`, so it needs no key.

# livetennisapi 0.2.0

* List functions return tibbles. `lta_meta()` reads a result's paging details.
* Retries follow the Python and JavaScript clients: dropped connections, 5xx
  and the per-minute 429 are retried, honouring `Retry-After` up to a minute. The daily-quota 429 and
  `abuse_throttled` are raised at once. Conditions carry `retry_after`, and an
  unreachable API raises `lta_connection_error`.
* `rankings()` takes `as_of`, `offset` and other query parameters through `...`.

# livetennisapi 0.1.0

* First release: wrappers for live matches, fixtures, players, tournaments, the
  results archive, head-to-head and rankings, plus `lta_get()` for any other
  endpoint. Typed error conditions for auth, plan, rate limit, not found and bad
  request.
