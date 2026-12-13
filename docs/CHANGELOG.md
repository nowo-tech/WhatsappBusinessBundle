# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Table of contents

- [[Unreleased]](#unreleased)
- [[1.4.1] - 2026-12-13](#141---2026-12-13)
- [[1.4.0] - 2026-11-14](#140---2026-11-14)
- [[1.3.0] - 2026-10-30](#130---2026-10-30)
- [[1.2.2] - 2026-10-13](#122---2026-10-13)
- [[1.2.1] - 2026-10-13](#121---2026-10-13)
- [[1.2.0] - 2026-10-13](#120---2026-10-13)
- [[1.1.4] - 2026-10-13](#114---2026-10-13)
- [[1.1.3] - 2026-10-09](#113---2026-10-09)
- [[1.1.2] - 2026-09-27](#112---2026-09-27)
- [[1.1.1] - 2026-09-25](#111---2026-09-25)
- [[1.1.0] - 2026-09-14](#110---2026-09-14)
- [[1.0.1] - 2026-09-07](#101---2026-09-07)
- [[1.0.0] - 2026-08-24](#100---2026-08-24)

## [Unreleased]

## [1.4.1] - 2026-12-13

### Changed

- PHP 8.6 and Symfony 8.2 support in CI (both stable, no allowed failures): `composer.json` allows PHP below 8.7 (was below 8.6) and a forward-compatibility workflow runs the suite on PHP 8.6 and on Symfony 8.2.
- Dev: Igor 0.11 (REQ-CS-008) — the idempotent `AbstractCloner::$defaultCasters` registration in `SensitiveDumpRegistrar` carries a documented `@igor-ignore` (false positive: same static callable on every boot, no request data). `igor-php/igor-php` accepts `^0.11.0` (supersedes #45).
- Demo: runs in UiKit's demo platform shell (`nowo-tech/ui-kit-bundle` ^2.60); the demo's own header is gone and the pages use the shell page headers and section cards. The demo gains a minimal Playwright e2e (`make test-e2e`). Demo only, no bundle change.
- Demo: `nowo-tech/ui-kit-bundle` and `nowo-tech/form-kit-bundle` are required by the demo; the page renders in UiKit's admin layout (masthead, page header, cards, default theme, no CSS framework) and the send form is a FormKit form (profile `demo`) instead of a plain `AbstractType` with a hand-written `<button>` (REQ-DEMO-014, REQ-DEMO-015).

### Added

- `.github/workflows/demo-smoke.yml` (weekly, on `v*` tags and on demand) runs `make demo-smoke`; the smoke URL and command are documented in `docs/DEMO-FRANKENPHP.md` (REQ-TEST-011).

### Documentation

- Spec Kit baseline maps `Transport/ProfileAwareTransportInterface.php` (FR-HTTP-006; inventory 62/62) (REQ-SPECKIT-001/003).
- Demo: Symfony 8.2.

[1.4.1]: https://github.com/nowo-tech/WhatsappBusinessBundle/releases/tag/v1.4.1

## [1.4.0] - 2026-11-14

### Added

- **Host transport (REQ-ARCH-001 rule 5):** a profile can be served by the host's own
  `Nowo\WhatsappBusinessBundle\Transport\TransportInterface` implementation through the new per-profile
  `transport_service` key, which names a service id and implies the new `transport: custom` value
  (`TransportKind::Custom`). The bundle aliases the service as `nowo_whatsapp_business.transport.<profile>` and never
  redefines, retags or decorates it; no `GraphApiClient` is built for a `custom` profile. The new
  `TransportServicePass` fails the build when the id is unknown or its class does not implement the port, and the
  configuration refuses `transport: custom` without `transport_service` and `transport_service` with any other
  `transport`. `cloud` and `mock` keep their defaults, wiring and behaviour unchanged.
- `Nowo\WhatsappBusinessBundle\Transport\ProfileAwareTransportInterface` (optional): one host service named by several
  `custom` profiles is bound to each profile through `forProfile(string $profile)`, called once when the profile's
  client is built (audit PH I-1).
- `GraphApiException::isPermanent()`, `GraphApiException::hostTransportFailure()` and
  `GraphApiException::invalidSendResponse()`; the constructor takes optional `$previous` and `$permanent` arguments.

### Changed

- `SendOutgoingMessageHandler` classifies failures with `GraphApiException::isPermanent()` (same outcome as before for
  Graph errors: 4xx except 429 permanent, status 0 / 429 / 5xx retried).
- The "WhatsApp send failed." log context and the `GraphApiException` dump have a new `permanent` key.

### Fixed

- Host transport hardening before 1.4.0 (audit PH; the `custom` transport is unreleased):
  - **L-1 / N-1:** `TransportServicePass` refuses a `transport_service` that is, or leads to through aliases and
    child-definition parents at any depth, a `nowo_whatsapp_business.*` service (for example another profile's
    `nowo_whatsapp_business.transport.<name>`), or that declares the bundle's `CloudApiTransport` / `MockTransport`
    class on itself or on any parent. A `custom` profile could otherwise send through another profile's live Cloud API
    token and phone number while its events reported its own name. A host factory, decorator or delegating transport
    that injects a bundle transport cannot be caught at compile time; `CONFIGURATION.md` documents it as the host's
    responsibility (I-7).
  - **L-2:** for a `custom` profile, any `Throwable` from the host `send()` other than `GraphApiException` now
    dispatches `MessageSendFailedEvent` and writes the error log (never the token or the original message), and is
    rethrown as `GraphApiException::hostTransportFailure()` (status 0, retried by Messenger) — permanent when the host
    exception implements Messenger's `UnrecoverableExceptionInterface`.
  - **L-3:** for a `custom` profile, a response without a non-empty string `messages[0].id` (such as `[]`) is a failed
    send (`GraphApiException::invalidSendResponse()`, permanent, failure event and log) instead of a success with an
    empty id. `cloud` and `mock` responses are handled exactly as before.

### Documentation

- `docs/CONFIGURATION.md` "Contract of a host transport": the response contract, which exception to throw and how it
  maps to Messenger retries, the media-id and download-URL checks a host transport must do itself (audit PH I-2), and
  one service shared by several profiles (I-1). `USAGE.md`, `ARCHITECTURE.md` and `UPGRADING.md` link to it;
  `UPGRADING.md` clarifies when `TransportKind::Custom` reaches host code and that `!== Mock` checks treat `custom` as
  live (I-6). `FRANKENPHP-WORKER-AUDIT.md` reviewed against the 1.4.0 source diff and `transport: cloud_api` corrected
  to `transport: cloud` (I-5).
- `docs/USAGE.md`: "Host architecture: standard Symfony and DDD / hexagonal (REQ-ARCH-001)" — the standard host path,
  the DDD / hexagonal host path (framework-free ports and events, wrapping the client behind a host port, replacing
  the outbound adapter, config through the config tree) and the rules that are not applicable (no entity, no
  `EntityManager`, no transaction). Linked from `README.md`.
- `docs/CONFIGURATION.md`: `transport_service` row and a "Host transport" section with a worked implementation and the
  worker-mode responsibilities; `docs/FRANKENPHP-WORKER-AUDIT.md` now states that the bundle does not reset a host
  transport.
- `docs/ARCHITECTURE.md`: ports and extension points (SPI) including `transport_service` and `TransportKind`, the event table and the standard Symfony / DDD host sections. Linked from `README.md`.

### Tests

- Audit PH regression tests: `TransportServicePassTest` (bundle ids, host alias chains, bundle transport classes),
  `CustomTransportBootTest` (cross-profile transport refused at compile time; one profile-aware service serving two
  profiles), `WhatsappClientTest` and `SendOutgoingMessageHandlerTest` (host exceptions, responses without a message id,
  Messenger retry mapping, Cloud unchanged), `GraphApiExceptionTest`.
- `WorkerKeptAliveKernelTest`: one kept-alive kernel, 1000 signed webhooks through `http_kernel` as two tenants, no resetter, isolation and memory assertions (REQ-RUNTIME-002); `docs/FRANKENPHP-WORKER-AUDIT.md` refreshed.

### CI

- Igor FrankenPHP worker-state audit job (`composer igor`, REQ-CS-008).
- Claude co-author baseline re-pointed after the history rewrite (git hygiene only).

### Dependencies

- Dev tooling only, no runtime change: Symfony security release 2026-11-04 (lockfile), `rector/rector` 2.8.3, PHPStan group, `friendsofphp/php-cs-fixer` 3.95.28; composer platform pinned to the PHP floor (8.2) and Dependabot constraints widened, PHPUnit 12+ ignored while the floor is 8.2.

[1.4.0]: https://github.com/nowo-tech/WhatsappBusinessBundle/releases/tag/v1.4.0

## [1.3.0] - 2026-10-30

Opt-in routes, kernel.debug-only unsigned webhooks, webhook profile binding, token never in exception traces (audit BU), Messenger attribute handler, 100% coverage gate. See [UPGRADING](UPGRADING.md#to-130).

### Security

Independent REQ-SEC-004 audit (Appendix BU, 2026-10-30): **Pass (good) / Low**. Fixes:

- **L1 (affects >= 1.0.0, < 1.3.0):** the Cloud API access token appeared in exception trace arguments (`GraphApiClient::request()` wrote `Authorization: Bearer` into its own `$options` parameter), so `FlattenException` (debug page, profiler exception panel) and error trackers that send frame arguments could store it when `zend.exception_ignore_args=Off`. The header is now built in a local copy; a regression test checks `FlattenException` / `getTrace()`.
- **L2 (affects >= 1.0.0, < 1.3.0, dev only):** the Symfony profiler HttpClient panel records request headers (including the bearer token). This cannot be redacted from the bundle; `docs/SECURITY.md` no longer claims the profiler is covered and documents the residual and host guidance.
- **L3:** `allow_unsigned_webhooks` is now forced to `false` at compile time unless `kernel.debug` is true and the environment is not `prod`, so an `%env()%` `app_secret` that is empty at runtime still rejects unsigned POSTs.
- **L4:** a signed webhook whose `metadata.phone_number_id` does not match the profile is rejected (403) and dispatches no event.
- Hardening: `X-Hub-Signature-256` must use the `sha256=` prefix; unknown profiles answer like a bad token / signature (403, no enumeration); the zero-config profile no longer ships the `demo-verify` verify token; permanent Graph 4xx (except 429) and unknown profiles are `UnrecoverableMessageHandlingException` in the Messenger handler (no retries); `logger` is injected with `IGNORE_ON_INVALID_REFERENCE` (no `TypeError` in containers without a logger).
- The container refuses to compile when a profile sets `allow_unsigned_webhooks: true` without `app_secret` unless `kernel.debug` is true (and always in `prod`), so staging / preprod kernels without debug fail closed too; a copied dev config would otherwise accept forged webhooks on a public endpoint. `allow_unsigned_webhooks` must be a literal boolean (`%env()%` is rejected).
- `docs/SECURITY.md`: the release security checklist (12.4.1) now covers all REQ-SEC-002 items (SECURITY docs, `.env`, secrets, recipe, input/output, `composer audit`, logs, crypto, exposure, limits/DoS) plus the REQ-SEC-004 audit row; threat model lists oversized webhook bodies and the unsigned-webhook guard.

### Changed

- Dependencies: `symfony/mime` lock bumped (bundle 7.4.22, demo 8.1.10) for CVE-2026-45070 so `composer audit --locked` is clean.
- Webhook routes are declared with `#[Route]` attributes on `WebhookController` (REQ-SF-004). `Resources/config/routing.yaml` is now a thin attribute import kept for backward compatibility; route names, paths, methods and requirements are unchanged. The controller is registered explicitly with `autoconfigure: false` (no `#[AsController]`), so on Symfony 7.3+ the host `routing.controllers` import never exposes the webhook: the routes stay opt-in.
- `SendOutgoingMessageHandler` is registered with `#[AsMessageHandler]` instead of an explicit `messenger.message_handler` tag (REQ-MSG-001); USAGE documents transport expectations, retries, failure transport, idempotency and logging.
- PHPDoc with an English description on every public method in `src/` (REQ-CS-001).
- PHPStan: the empty `phpstan-baseline.neon` is removed; `phpstan.neon.dist` states `ignoreErrors: []` (REQ-CS-006).
- Coverage: `make coverage-check` / `make test-coverage-100` targets (REQ-TEST-006); `make test-coverage` and the CI coverage step now fail below 100% line coverage (REQ-TEST-003).
- Demo: `make -C demo release-check` runs `update-bundle` first (composer update + dump-autoload + `cache:clear`, REQ-DEMO-007); the DNS block in `docker-compose.yml` is commented (REQ-DEMO-009); both Caddyfiles set the timeout hierarchy (PHP `max_execution_time` / `max_input_time` 30 s, Caddy write 35 s, FrankenPHP `max_wait_time` 15 s) and a 1 MB request body cap (REQ-RUNTIME-001). CONFIGURATION / DEMO-FRANKENPHP / README document the hierarchy; a test covers Graph timeouts.
- `docs/GITHUB_CI.md` records the local gate run used as CI evidence while GitHub Actions cannot run on this private repository (REQ-CI-003).
- Cursor rules: removed the frontend TS/Vite rule (no frontend); Twig, tests and docs rules aligned with this repository (REQ-IDE-004).
- Docs: USAGE states that host and demo forms are Symfony Form Types rendered with `form_start` / the `not child.rendered` child loop / `form_end`, and that raw `<form>` / `<input>` must not be reintroduced; `check-no-raw-html-form` enforces it in `release-check` (REQ-TWIG-005 rule 9).
- Developer tooling: `make release-check` runs the full REQ-MAKE-002 chain in order (`ensure-up` first, then `check-no-cursor-coauthor`, `check-open-prs`, new `check-no-raw-html-form` (REQ-TWIG-005), `composer-sync`, `cs-fix`, `cs-check`, `rector-dry`, `phpstan`, `igor`, `test-coverage`, demo release-check).
- Dependencies refreshed (Composer and pnpm/npm lock files of the bundle and its demos, campaign 2026-10-19).
- `.php-cs-fixer.dist.php`: `new ParallelConfig(2)` (REQ-CS-001).
- Documentation: wave-1 REQ compliance — README documentation list order and GitHub stars badge, canonical issue templates (`---feature-request.md`), GitHub CI requirements doc from the shared template, CONTRIBUTING Cursor Agent settings, TOCs, DEMO-FRANKENPHP dev/prod start and troubleshooting, Engram ↔ spec-driven cross-reference, spec-driven development rewrite, full GitHub Spec Kit manual, constitution title, baseline spec (US-*, grouped FR-*, SC-*, validation) and categorized inventory (60/60).

[1.3.0]: https://github.com/nowo-tech/WhatsappBusinessBundle/releases/tag/v1.3.0

## [1.2.2] - 2026-10-13

### Security

- `downloadMedia()` media id check now anchors at the true end of the string (PCRE `D` modifier): `"123\n"` was still accepted by `^[0-9A-Za-z_-]+$` and reached the Graph URL. `docs/SECURITY.md` threat model lists the media id validation.

### Changed

- CI: the per-Symfony install step no longer re-requires `symfony/yaml` with `--dev` (it is a runtime dependency since 1.2.1 and was moved to `require-dev` in every matrix cell). The matrix already covers the `^6.4` floor (6.4, 7.0, 7.4, 8.0, 8.1).

[1.2.2]: https://github.com/nowo-tech/WhatsappBusinessBundle/releases/tag/v1.2.2

## [1.2.1] - 2026-10-13

### Changed

- `symfony/yaml` moved from `require-dev` to `require`: the extension loads `services.yaml` with `YamlFileLoader`, so apps without `symfony/yaml` failed at container build.

[1.2.1]: https://github.com/nowo-tech/WhatsappBusinessBundle/releases/tag/v1.2.1

## [1.2.0] - 2026-10-13

### Security

- `downloadMedia()` (Cloud API transport) rejects media ids that do not match `^[0-9A-Za-z_-]+$` with `InvalidMediaIdException`, so a crafted id can no longer address another Graph path (e.g. `../PHONE_ID/messages`) with the profile access token.

### Fixed

- Non-JSON Graph responses (e.g. an HTML 502 page from a proxy) now throw `GraphApiException` (with the HTTP status) instead of leaking a `DecodingException`; `send()` therefore dispatches `MessageSendFailedEvent` for them too.
- Media downloads answering 3xx/4xx/5xx now throw `GraphApiException` (`httpStatus` set) instead of a raw HttpClient exception.

[1.2.0]: https://github.com/nowo-tech/WhatsappBusinessBundle/releases/tag/v1.2.0

## [1.1.4] - 2026-10-13

### Dependencies

- `igor-php/igor-php` 0.9.7 → 0.10.1 (require-dev constraint + development lock; #11).

[1.1.4]: https://github.com/nowo-tech/WhatsappBusinessBundle/releases/tag/v1.1.4

## [1.1.3] - 2026-10-09

### Changed

- Dev dependencies (lock refresh): PHPStan 2.3.1 (+ phpunit/symfony extensions 2.1), PHPUnit 11.5.57, Rector 2.7.0, `nowo-tech/phpstan-frankenphp` 1.2.3.
- Demo (Symfony 8): Twig 3.30.0, `twig/extra-bundle` 3.29.0, HotReloadBundle 1.5.5, TwigInspectorBundle 1.1.7.

[1.1.3]: https://github.com/nowo-tech/WhatsappBusinessBundle/releases/tag/v1.1.3

## [1.1.2] - 2026-09-27

### Added

- **REQ-CS-008:** `igor-php/igor-php` (require-dev only), root `igor.json`, Composer/`Makefile` `igor` target, and `release-check` wiring for FrankenPHP worker-state audit.

### Changed

- **Worker safety (Igor):** justified `// @igor-ignore` annotations and/or `ResetInterface` / request-scoped fixes so `make igor` passes on package `src/`.

[1.1.2]: https://github.com/nowo-tech/WhatsappBusinessBundle/releases/tag/v1.1.2

## [1.1.1] - 2026-09-25

### Fixed

- FrankenPHP worker mode without `kernel.reset`: sends recorded by `MockTransport` (the default transport when no profile is configured) no longer leak into later requests or grow for the life of the worker. A new `ResetMockTransportsOnRequestSubscriber` clears already-instantiated mock transports at the start of every main request, and `MockTransport` keeps at most `DEFAULT_MAX_RECORDED` (100) entries (optional `$maxRecorded` constructor argument).

### Notes

- See [UPGRADING.md](UPGRADING.md) and [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md).

[1.1.1]: https://github.com/nowo-tech/WhatsappBusinessBundle/releases/tag/v1.1.1

## [1.1.0] - 2026-09-14

### Security

- Redact access tokens, app secrets, and webhook verify tokens from `var_dump` / Symfony VarDumper / profiler dumps (`__debugInfo`, `SensitiveParameter`, optional VarDumper casters).
- Refuse Cloud API media downloads whose URL is not HTTPS on Meta hosts (or the configured `graph_base_uri` host); do not follow redirects (prevents Bearer-token SSRF).
- Do not put transport exception messages or Graph payloads into logs; sanitize Graph error messages that echo `EAA…` tokens.
- Webhook HTTP error bodies are generic (no exception text).
- Zero-config default profile now has `allow_unsigned_webhooks: false`.
- Profile / Graph / transport / client service definitions are private in the container (public aliases `nowo_whatsapp_business.client` and typed interfaces remain for injection).

### Added

- `SecretRedactor`, `MediaDownloadUrlPolicy`, and `SensitiveDumpRegistrar` helpers.
- `GraphApiException::transportFailure()` and `GraphApiException::mediaUrlRejected()`.

### Changed

- Outbound Graph / media HTTP requests use `max_redirects: 0`.

### Notes

- See [UPGRADING.md](UPGRADING.md) for integrator steps from 1.0.x.

[1.1.0]: https://github.com/nowo-tech/WhatsappBusinessBundle/releases/tag/v1.1.0

## [1.0.1] - 2026-09-07

### Changed

- **Dependency:** bump `symfony/service-contracts`.
- **Deps (dev/CI):** phpstan / rector / php-cs-fixer and GitHub Actions bumps.

### Notes

- **No API or configuration changes** for integrators.

[1.0.1]: https://github.com/nowo-tech/WhatsappBusinessBundle/releases/tag/v1.0.1

## [1.0.0] - 2026-08-24

### Added

- Initial public release: WhatsApp Cloud API client with named profiles, typed outbound messages, signed webhooks, mock transport, Messenger handler, and CLI commands.
