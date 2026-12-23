---
name: standards-data
description: PIE's standards on data and boundaries (P24 to P28 and P41), preloaded into Bob and Claudia.
user-invocable: false
---

# PIE standards: data and boundaries

The P rules on data and boundaries. The rest, with how rules are numbered and cited, are in
`ada:standards`.

## Data and boundaries

**P24. Read REST input with the explicit getters.** `$request->get_url_params()`,
`get_json_params()` or `get_query_params()`, never `$request['key']` or `get_param()`. The shorthand
checks the JSON body before the URL, so a body `id` silently overrides the route's `id` and the write
lands on a different record from the one in the URL.

**P25. Business data is read and written through the object that owns it.** In functional code, no
`get_post_meta()`, `update_post_meta()`, `get_field()` or `update_field()`, and no WooCommerce
`->get_meta()` / `->update_meta_data()` on business data from outside the class that owns it. Call a
method on the owner that wraps the storage call. If the method doesn't exist, add it to the class;
don't go round it. Reads and writes alike. Why: when the storage changes (HPOS, custom tables, a
different field plugin), the change is made once in the class, not chased through the codebase.

- **Exempt:** ACF options pages, theme content fields read by templates, and a module's own custom
  post type meta inside that module.
- Applies to new and changed code. Existing direct calls are moved when touched. The project's
  `STANDARDS.md` names its owning classes and any missing accessors.

**P26. Text from outside that reaches the customer is cleaned and capped.** `sanitize_text_field()`
plus a length cap measured with `mb_strlen()`. Over-long input is rejected with a 400, never
truncated, or the caller's record and the invoice disagree.

**P27. A write that has landed is never reported as failed.** A REST write handler has a
`catch ( \Throwable )` beside any lock `finally`, which logs and returns the plugin's own JSON 500
rather than WordPress's critical-error page. Steps after the write (notes, transients, re-reads) sit
in their own try/catch: log the failure and still return 200. Otherwise the caller retries a change
that already happened.

**P28. Nothing that correct operation depends on is kept in a transient.** A transient is a cache
and can be gone before its expiry: with a persistent object cache it lives only in memory and is
evicted under pressure; without one it can be deleted by the expired-transient clean-up,
`wp transient delete --all` or a cache-flush plugin. Use transients only where losing the value costs
a repeat of some work (log throttles, cached reads). Idempotency records, locks-by-flag, "already
sent" markers and anything else that prevents a double charge, double email or double write go in
durable storage: meta on the owning object through its class (P25), or a table.

**P41. Outbound HTTP goes through the WordPress HTTP API.** PHP that a project writes sends its
server-side requests with `wp_remote_get()`, `wp_remote_post()`, `wp_remote_request()` and the
other `wp_remote_*` functions. When the URL, or its host, comes from outside the code (an admin
setting, customer input, a webhook payload), use the `wp_safe_remote_*` variants, so the request
can't be pointed at the server's own network. Browser-side `fetch()` and XHR are not covered: the
rule is about the server's outbound calls.

A reviewer looks for any other client:

- Guzzle (`GuzzleHttp\`).
- `curl_init()` and `curl_exec()`.
- `file_get_contents()`, `fopen()`, `simplexml_load_file()` or `new SimpleXMLElement()` on a URL.
- `fsockopen()` and `stream_socket_client()`.
- A vendor SDK that brings its own HTTP client.

A third-party SDK or library that brings its own HTTP client isn't made to comply; it is flagged. It
is recorded in the project's `STANDARDS.md` as an S rule that narrows P41. The rule says which
library, what it bypasses (local blocks, `pre_http_request` stubs in tests, HTTP logging) and how it
is kept from sending from a local copy (for example, kept inactive locally).

Optionally, if the library accepts an HTTP client or handler (a PSR-18 client, a Guzzle handler),
routing it through the HTTP API brings it under the local blocks and test stubs. Use
`wp_safe_remote_request()` when its URL or host can come from outside the code, and
`wp_remote_request()` otherwise. A library recorded in `STANDARDS.md` isn't a finding, even if it
could take a handler; routing it through the HTTP API is a Should fix at most.

A third-party plugin (code the project doesn't write) isn't rewritten. When it sends around the
HTTP API, it is recorded in `STANDARDS.md` the same way.

Severity: "Must fix" when the project's own code calls another client directly, and when a library
or plugin that sends around the HTTP API isn't recorded in `STANDARDS.md` (the fix is the record).

Why: local safety blocks (a mu-plugin that refuses calls to a live service), `pre_http_request`
stubs in tests and HTTP logging all hook into the HTTP API. Any other client goes around them, so a
local copy can send to a live service and a test can reach the network. A marketing plugin that
sends through Guzzle can't be blocked locally, so it has to stay inactive on local copies.
