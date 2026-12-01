# Phrebar-style PHP apps -- construction, config, and request hygiene

Rules for web apps in the Phrebar / PHPTemplateProject lineage: a
`Registry` lazily constructing `Component`s, `PageAction`s returning
Nife responses, views as plain PHP templates.

Distilled from the TSoft1010 development and review arc (2026-11-28
through 2026-12-01); the "why" notes reference incidents in that tree.

## Rule 1 -- the root Registry is a servlet context

Treat the root Registry as **shared across all executions**: one object,
process lifetime, no per-request state anywhere inside it. Nothing that
varies by request -- query parameters, session data, page settings like
a link `basePath` -- may be stored on the Registry or on lazily-built
components, because the *first* request's value gets baked into the
cache and serves everyone after.

```php
// NO: request state on the app-scoped registry
$registry->session = $session;
$registry->basePath = $request->getBasePath();

// YES: request state lives in per-request objects
$action = new App_PageAction_ShowThingPage($registry, $queryParams, $pageUtilParams);
```

**Escape hatch, correctly scoped:** `withConfig($overrides)` returns a
rebuilt Registry with an empty component cache. Use it for *process-local
configuration changes* -- a CLI `-o` flag, a test wanting a different
database file -- never as a per-request copy machine. If you find yourself
cloning the registry per request, that state belongs in the action layer.

## Rule 2 -- three kinds of parameters; name them differently

A Phrebar app has exactly three parameter channels, and the generic word
"params" must never be the only thing distinguishing them:

| Channel | Named | Built by | Contents |
|---|---|---|---|
| request input | `$queryParams` | Router, from the request | untrusted; read only via `requireParam()` |
| view vars | `$viewVars` | `getTemplateParameters()` | deliberate template scope |
| construction params | `$pageUtilParams` etc. | the composer (Router or embedder) | trusted per-instance presentation settings |

Query keys must not merge into view scope or into construction params --
if they can, then `?anything=` silently rebinds anything, including
framework handles. (TSoft1010 had one bag for all three: `?PU=...`
replaced the view helper mid-template, `?basePath=//evil.example`
re-homed every link on the page.)

## Rule 3 -- a sanitizer is a confession

If a value needs `sanitize*()` before use, two roles of that value are
mixing somewhere upstream. Fix the channel split (Rule 2), not the value:
a setting that only ever arrives through a constructor from a trusted
composer needs *normalization* (trailing slashes, etc.), never defense.
Reserve sanitizing for genuinely untrusted classes of input -- parsed
HTML, URLs embedded in user-authored markup -- and put it where the trust
boundary actually is (e.g. a tree-walk policy before emit, as in the
TS1009 taint flow).

## Rule 4 -- config is environment variables, resolved once

- `init-environment.php` (the entry point) is the **only** code that calls
  `getenv()`, and the only place defaults exist:
  `$config = ['APP_DB' => getenv('APP_DB') ?: $default]`.
- The Registry holds that small bag keyed by env-var name; components read
  it through `requireConfig($key)`, which **throws** on missing -- a wrong
  construction should die loudly at first touch, not silently pick a
  plausible-but-unintended database.
- No layered env > JSON > default fallback *inside components*. Fallback
  ladders look helpful and read like archaeology during every incident
  that isn't about them.

## Rule 5 -- constructors take values, not contexts (by default)

Prefer `new App_Database($path)` over `new App_Database($registry)`. A component
that receives its *resolved inputs* is testable without a registry,
serialization-safe, and never surprises you with which ambient state it
consulted when. Resolution is the Registry's job (`loadDatabase()` calls
`requireConfig()` and hands over the result).

This is a rule of thumb about defaults, not a prohibition. A link back to
the Registry is legitimate -- sometimes clearly simpler, sometimes
necessary -- when a component needs many siblings, or needs to *fork* the
Registry for alternate-universe analysis: cloning it via `withConfig()` to
evaluate candidate settings in isolation is a real production pattern, and
the forking component's whole purpose is registry access. Default to flat
value-passing so component graphs stay simple; reach for the registry link
only when it measurably simplifies the code or is functionally required --
and say which in a comment, so the next reader knows it was a choice.
(Historically, the registry link was often just laziness -- hand-written code
taking the easy context grab. With agents churning out code "like a madman",
the extra precision at construction time is cheap, so the balance has shifted
toward values.)

## Rule 6 -- `getFoo()` for settings, `loadFoo()` for components

Magic property access order: computed getters first, then the component
cache, then loaders/class instantiation. Scalars (paths, directories) must
not enter the component cache -- caching a resolved string as though it
were an object hides config reads behind component machinery. And a
generic "class_exists, construct with `$this`" fallback must match the
constructors that actually exist (Rule 5 made `Database($registry)` wrong);
if no code path can reach it, delete it.

## Rule 7 -- render by streaming; stringification is the embedder's business

Views are *outputtable* closures: they echo. Wrap them in an echo-aware
blob (Nife's `Nife_OutputBlob`) so the normal response path never buffers,
and let stringification (`__toString`, `ob_*`) happen only when a consumer
genuinely needs a body string. Sub-views are includes that echo -- no
capture-then-echo round trips.

Consequences:

- **All validation finishes before the blob is returned.** A mid-view
  failure happens after headers are sent; the 200 becomes retroactively
  inaccurate and no handler can fix the status line.
- Make death visible: a `headers_sent()`-aware error path should dump
  diagnostics into the open stream and stamp an "aborted" marker at the
  end, so a half-page can't be mistaken for a whole one.

## Rule 8 -- link prefixes are derived from the request, not configured

Generated pages are siblings under an app root; the correct relative
prefix from the requested URL to that root is a *computation*, not a
setting: `/parts` -> `./`, `/foo/` or `/foo/bar` -> `../`. Derive it in
the Router and pass it as a construction param (Rule 2). This survives
subdirectories and proxy rewrites with zero deployment knowledge; a
configured "base path" cannot, because the app is structurally blind to
prefixes a proxy adds or strips.

## Rule 9 -- laziness is part of the API

Constructing a Registry (and every component it builds on demand) must
touch no files, no sockets, no database. Tests should be able to write
`new App_Router(new App_Registry($root))` and exercise routing without any
environment existing. If merely *constructing* something can fail in ways
only certain routes trigger, push that work to first use.

## Composition note

Rules 1 and 4 together give the property that made every other fix cheap:
**configuration has one home, and it isn't the request.** Everything a
deployment can change is in the Registry's config bag (resolved at the
entry point); everything a request can influence is a constructor argument
on a per-request object, visible at the call site. When a bug is always
one-or-the-other, "which is this value?" stops being a mystery.
