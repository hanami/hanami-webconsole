# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Break Versioning](https://www.taoensso.com/break-versioning).

## [Unreleased]

### Added

### Changed

### Deprecated

### Removed

### Fixed

### Security

[Unreleased]: https://github.com/hanami/hanami-webconsole/compare/v3.1.0...main

## [3.1.0] - 2026-12-21

### Added

- Diagnostics (experimental): error pages can explain an error and offer a fix, including a fix that runs from the page. (@afomera in #15, @timriley in #18)

  Register a diagnostic class for an exception class with `Hanami::Diagnostics.register`. Call it from `config/diagnostics.rb` in your app or a slice:

  ```ruby
  # config/diagnostics.rb
  Hanami::Diagnostics.register "Sequel::DatabaseError", Bookshelf::Diagnostics::MissingTable
  ```

  A gem can provide diagnostics too. Name its diagnostics file with the `hanami_diagnostics` key in its gemspec metadata (e.g. `spec.metadata["hanami_diagnostics"] = "lib/rom/diagnostics.rb"`). 

  This API is experimental and may change in a later release. 
- For `Hanami::Router::NotFoundError`, show the app's routes and suggest the closest match (e.g. `/books/:id` for `/bookz/1`), or say where to add a route. (@afomera in #16, @timriley in #18)
- Error pages now show the exception's `#cause` chain, `did_you_mean` suggestions and `error_highlight` carets, none of which better_errors surfaced. (@afomera in #15)
- Request params, session, cookies and headers are filtered with your app's `config.logger.filters`, the same as in the logs. A value is shown as `[FILTERED]` when its key contains a filter key, with case ignored. (@afomera in #15, @timriley in 02d4b82)
- The per-frame console now keeps a history, navigable with the up and down arrows. (@afomera in #15)
- Add `Hanami::Webconsole::Middleware.allow_ip!` as public API, to let addresses other than localhost see the error page and use the console, such as `allow_ip!("192.168.0.0/16")` for a Docker network. Call it from `config/app.rb`, after requiring `hanami/webconsole`. This replaces better_errors' `BetterErrors::Middleware.allow_ip!`. (@timriley in #20)

### Changed

- Replace better_errors with a Hanami-native error page and console, styled after the Hanakai brand. (@afomera in #15, @makenosound in #19, @timriley in 7df123e and d056ea8)
- The console's security model is ported from better_errors, with changes. By default, the console is reachable only from loopback addresses (use `allow_ip!` to allow more), decided from `REMOTE_ADDR` alone (as in 3.0.1). Each console request must echo a CSRF token from an httponly cookie. That cookie is now `SameSite=Lax` (better_errors used `Strict`), so the consoles of pages that are already open keep working in Safari. Each page has a strict Content-Security-Policy with a per-response nonce. (@afomera in #15, @timriley in 5332610)
- Error pages are held in a bounded registry, so more than one error page is interactive at a time. A page from before a code reload or server restart reports an expired session rather than evaluating against unloaded constants. (@afomera in #15)
- `Hanami::Webconsole::Middleware` now takes the slice instead of its config. (@timriley in #18)
- Status codes now come from `config.render_error_responses` directly, so `Hanami::Router::NotFoundError` renders a 404 without patching `BetterErrors::Middleware#show_error_page`. (@afomera in #15)

### Removed

- The dependency on better_errors. Its settings no longer apply: `BETTER_ERRORS_EDITOR` and `BetterErrors.editor=` are ignored (use `HANAMI_EDITOR` instead), and `BetterErrors::Middleware.allow_ip!` no longer allows more addresses to reach the console (use `Hanami::Webconsole::Middleware.allow_ip!` instead). (@afomera in #15)

### Fixed

- binding_of_caller is now probed at load rather than only required. On an engine where it loads but raises when called, the error page degrades to one without local variables or a console, instead of breaking every exception raised in the process. (@afomera in #15)

[3.1.0]: https://github.com/hanami/hanami-webconsole/compare/v3.0.0...v3.1.0

## [3.1.0.rc1] - 2026-11-27

Pre-release. All changes are included in the 3.1.0 notes above. See the [3.1.0.rc1 CHANGELOG](https://github.com/hanami/hanami-webconsole/blob/v3.1.0.rc1/CHANGELOG.md) for the notes as released.

[3.1.0.rc1]: https://github.com/hanami/hanami-webconsole/compare/v3.0.0...v3.1.0.rc1

## [3.0.1] - 2026-11-24

### Security

- Decide whether a request may reach the console from `REMOTE_ADDR` alone, overriding BetterErrors' check. Previously, `X-Forwarded-For`, `Client-IP` and `Forwarded` headers were trusted from peers on private networks, so anyone on the same network could claim a loopback address and run code in the app. Requests without a `REMOTE_ADDR` are now denied. (@parndt in GHSA-qxv3-3w54-whwp)

[3.0.1]: https://github.com/hanami/hanami-webconsole/compare/v3.0.0...v3.0.1

## [3.0.0] - 2026-06-30

### Changed

- Update to binding_of_caller 2.0, which formally supports Ruby 4.0. Remove our internal workarounds for this. (@rvmtz in #14)
- Require Ruby 3.3 or newer.

[3.0.0]: https://github.com/hanami/hanami-webconsole/compare/v2.3.1...v3.0.0

## [3.0.0.rc1] - 2026-06-16

### Changed

- Update to binding_of_caller 2.0, which formally supports Ruby 4.0. Remove our internal workarounds for this. (@rvmtz in #14)
- Require Ruby 3.3 or newer.

[3.0.0.rc1]: https://github.com/hanami/hanami-webconsole/compare/v2.3.1...v3.0.0.rc1

## [2.3.2] - 2026-12-02

### Security

- Decide whether a request may reach the console from `REMOTE_ADDR` alone, overriding BetterErrors' check. Previously, `X-Forwarded-For`, `Client-IP` and `Forwarded` headers were trusted from peers on private networks, so anyone on the same network could claim a loopback address and run code in the app. Requests without a `REMOTE_ADDR` are now denied. (@parndt in GHSA-qxv3-3w54-whwp)

[2.3.2]: https://github.com/hanami/hanami-webconsole/compare/v2.3.1...v2.3.2

## [2.3.1] - 2025-12-18

### Changed

- Bypass binding_of_caller's Ruby version check and load its functionality directly. This ensures it continues to work when running under Ruby 4.0. (@timriley in #12)

[2.3.1]: https://github.com/hanami/hanami-webconsole/compare/v2.3.0...v2.3.1

## [2.3.0] - 2025-11-12

[2.3.0]: https://github.com/hanami/hanami-webconsole/compare/v2.3.0.beta2...v2.3.0

## [2.3.0.beta2] - 2025-10-17

### Changed

- Drop support for Ruby 3.1.

[2.3.0.beta2]: https://github.com/hanami/hanami-webconsole/compare/v2.3.0.beta1...v2.3.0.beta2

## [2.3.0.beta1] - 2025-10-03

[2.3.0.beta1]: https://github.com/hanami/hanami-webconsole/compare/v2.2.0...v2.3.0.beta1

## [2.2.0] - 2024-11-05

[2.2.0]: https://github.com/hanami/hanami-webconsole/compare/v2.2.0.rc1...v2.2.0

## [2.2.0.rc1] - 2024-10-29

[2.2.0.rc1]: https://github.com/hanami/hanami-webconsole/compare/v2.2.0.beta2...v2.2.0.rc1

## [2.2.0.beta2] - 2024-09-25

[2.2.0.beta2]: https://github.com/hanami/hanami-webconsole/compare/v2.2.0.beta1...v2.2.0.beta2

## [2.2.0.beta1] - 2024-07-16

### Changed

- Drop support for Ruby 3.0.

[2.2.0.beta1]: https://github.com/hanami/hanami-webconsole/compare/v2.1.0...v2.2.0.beta1

## [2.1.0] - 2024-02-27

[2.1.0]: https://github.com/hanami/hanami-webconsole/compare/v2.1.0.rc3...v2.1.0

## [2.1.0.rc3] - 2024-02-16

[2.1.0.rc3]: https://github.com/hanami/hanami-webconsole/compare/v2.1.0.rc2...v2.1.0.rc3

## [2.1.0.rc2] - 2023-11-08

[2.1.0.rc2]: https://github.com/hanami/hanami-webconsole/compare/v2.1.0.rc1...v2.1.0.rc2

## [2.1.0.rc1] - 2023-11-02

[2.1.0.rc1]: https://github.com/hanami/hanami-webconsole/compare/v2.1.0.beta2...v2.1.0.rc1

## [2.1.0.beta2] - 2023-10-04

### Fixed

- Set correct error codes for Hanami app exceptions. (@timriley)

[2.1.0.beta2]: https://github.com/hanami/hanami-webconsole/compare/v2.1.0.beta1...v2.1.0.beta2

## [2.1.0.beta1] - 2023-06-29

### Added

- Introduce `Hanami::Webconsole::Middleware`, a Rack middleware automatically used in the Hanami app when hanami-webconsole is bundled. (@timriley in #6)

### Changed

- Remove the Hanami v1 plugin. (@timriley in #6)

[2.1.0.beta1]: https://github.com/hanami/hanami-webconsole/compare/v0.2.0...v2.1.0.beta1

## [0.2.0] - 2019-01-18

### Added

- Official support for Ruby 2.6.0. (@jodosha)
- Support for `bundler` 2.0+. (@jodosha)

[0.2.0]: https://github.com/hanami/hanami-webconsole/compare/v0.1.0...v0.2.0

## [0.1.0] - 2018-04-11

[0.1.0]: https://github.com/hanami/hanami-webconsole/compare/v0.1.0.rc2...v0.1.0

## [0.1.0.rc2] - 2018-04-06

[0.1.0.rc2]: https://github.com/hanami/hanami-webconsole/compare/v0.1.0.rc1...v0.1.0.rc2

## [0.1.0.rc1] - 2018-03-30

[0.1.0.rc1]: https://github.com/hanami/hanami-webconsole/compare/v0.1.0.beta2...v0.1.0.rc1

## [0.1.0.beta2] - 2018-03-23

[0.1.0.beta2]: https://github.com/hanami/hanami-webconsole/compare/v0.1.0.beta1...v0.1.0.beta2

## [0.1.0.beta1] - 2018-02-28

### Added

- Package as Hanami plugin. (@jodosha & Anton Davydov)

[0.1.0.beta1]: https://github.com/hanami/hanami-webconsole/releases/tag/v0.1.0.beta1
