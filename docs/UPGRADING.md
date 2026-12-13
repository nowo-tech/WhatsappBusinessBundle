# Upgrading

## Table of contents

- [Unreleased](#unreleased)
- [To 1.4.1](#to-141)
- [To 1.4.0](#to-140)
  - [New: plug your own transport (REQ-ARCH-001 rule 5)](#new-plug-your-own-transport-req-arch-001-rule-5)
  - [Worth knowing](#worth-knowing)
- [To 1.3.0](#to-130)
- [To 1.2.2](#to-122)
- [To 1.2.1](#to-121)
- [To 1.2.0](#to-120)
- [To 1.1.4](#to-114)
- [To 1.1.3](#to-113)
- [To 1.1.2](#to-112)
- [From 1.1.0 to 1.1.1](#from-110-to-111)
- [From 1.0.x to 1.1.0](#from-10x-to-110)
  - [Behaviour changes to review](#behaviour-changes-to-review)
- [From 1.0.0 to 1.0.1](#from-100-to-101)
- [1.0.0](#100)

## Unreleased

## To 1.4.1

From **1.4.0**:

```bash
composer update nowo-tech/whatsapp-business-bundle
```

## To 1.4.0

From **1.3.0**:

```bash
composer update nowo-tech/whatsapp-business-bundle
```

Nothing to do: this release (to 1.4.0) is additive. Every existing configuration keeps its meaning and its behaviour.

### New: plug your own transport (REQ-ARCH-001 rule 5)

`transport` accepts a third value, `custom`, and every profile accepts a new `transport_service` key with the service
id of a host `Nowo\WhatsappBusinessBundle\Transport\TransportInterface` implementation:

```yaml
nowo_whatsapp_business:
    profiles:
        gateway:
            transport_service: App\Whatsapp\OnPremiseTransport
            phone_number_id: '%env(WHATSAPP_PHONE_NUMBER_ID)%'
            access_token: '%env(WHATSAPP_ACCESS_TOKEN)%'
```

- Setting `transport_service` is enough; `transport: custom` is inferred. The two contradictory combinations are
  refused at configuration time (`transport: custom` with no service, `transport_service` with `cloud` / `mock`).
- The service is **aliased** as `nowo_whatsapp_business.transport.<profile>`: the bundle never redefines, retags,
  decorates or resets it, so `shared`, `public` and every other setting stay as you declared them.
- A missing service id, a class that does not implement `TransportInterface`, a `nowo_whatsapp_business.*` id (such
  as another profile's `nowo_whatsapp_business.transport.<name>`, directly or through your own alias or `parent:`) and
  a service that declares the bundle's `CloudApiTransport` / `MockTransport` class on itself or a parent fail the build with a message naming the profile (new
  `TransportServicePass`, registered from `WhatsappBusinessBundle::build()`).
- Your `send()` must return a non-empty `messages[0].id` and report failures by throwing `GraphApiException`; any
  other exception, and a response without a message id, still dispatch `MessageSendFailedEvent`. Your transport
  validates its own media ids and download URLs. One service shared by two profiles is one instance with no profile
  context, unless it implements the new `ProfileAwareTransportInterface`. See
  [CONFIGURATION.md](CONFIGURATION.md#contract-of-a-host-transport).
- A `custom` profile builds no `GraphApiClient`, so it needs no `http_client`; `graph_version`, `graph_base_uri`,
  `timeout` and `connect_timeout` are unused. `phone_number_id` and `access_token` are still required, since
  `CloudApiProfile` carries them — use placeholders if your gateway does not need them.
- **Worker mode:** the bundle does not reset a host transport (only `mock` profiles are reset per request). Keep your
  implementation stateless; see [CONFIGURATION.md](CONFIGURATION.md#host-transport-transport_service).

`cloud` and `mock` are untouched: same defaults, same wiring, same behaviour as 1.3.0.

### Worth knowing

- `Nowo\WhatsappBusinessBundle\Config\TransportKind` has a new case, `Custom`. Code that `match`es on it **without
  a `default` arm** has to handle it, but only fails once a profile is actually configured with `transport_service`
  (`CloudApiProfile::$transport` is the only place the bundle exposes it, and existing configurations never produce
  `Custom`). Static analysis flags the missing arm earlier. Note too that a check written as
  `if ($profile->transport !== TransportKind::Mock) { /* live */ }` silently treats a `custom` profile as live Graph
  traffic; compare against `TransportKind::Cloud` when you mean the Cloud API.
- `GraphApiException` has a new `isPermanent()` method and two optional constructor arguments (`$previous`,
  `$permanent`); `SendOutgoingMessageHandler` now uses `isPermanent()`, which gives the same result as before for
  every Graph and Cloud error.
- Host architecture guidance (standard Symfony host and DDD / hexagonal host) is documented in
  [USAGE.md](USAGE.md#host-architecture-standard-symfony-and-ddd--hexagonal-req-arch-001).

## To 1.3.0

From **1.2.2**:

```bash
composer update nowo-tech/whatsapp-business-bundle
```

```bash
composer update nowo-tech/whatsapp-business-bundle
```

- **Webhook signature format:** `X-Hub-Signature-256` must be `sha256=<hex>` (what Meta sends). Custom tests or proxies sending a bare digest must add the prefix.
- **Profile binding:** a signed POST whose `metadata.phone_number_id` differs from the profile `phone_number_id` now gets 403 and dispatches no event. Point each Meta phone number at its own `/whatsapp/webhook/{profile}` URL.
- **Unknown profiles:** answer 403 (same body as a bad token / signature) instead of 404.
- **Zero-config profile:** `webhook_verify_token` defaults to `null` (was `demo-verify`); set it explicitly if you relied on the default.
- **Messenger:** Graph 4xx other than 429 and unknown profiles are thrown as `UnrecoverableMessageHandlingException` (original exception in `getPrevious()`): they are no longer retried. 429, 5xx and transport failures are still retried.
- **Unsigned webhooks:** the effective `allow_unsigned_webhooks` is `false` unless `kernel.debug` is true and the environment is not `prod`, even when `app_secret` comes from an env var.
- **Unsigned-webhook guard:** the container no longer compiles when a profile has `allow_unsigned_webhooks: true` and an empty `app_secret` unless `kernel.debug` is true — and never in `prod`. Non-debug staging / preprod kernels are refused too. Set `app_secret` (recommended), keep `allow_unsigned_webhooks: true` under `when@dev:` only, or use `allow_unsigned_webhooks: '%kernel.debug%'` (a container parameter, resolved to a literal boolean — the demo does this).
- **`allow_unsigned_webhooks` must be a literal `true` / `false`:** `%env(bool:…)%` values are rejected at compile time.
- **Routes:** no change needed. `@WhatsappBusinessBundle/Resources/config/routing.yaml` keeps working (it now imports the controller `#[Route]` attributes); route names and paths are unchanged. You may import `@WhatsappBusinessBundle/Webhook/WebhookController.php` with `type: attribute` instead. The webhook is **not** picked up by `resource: routing.controllers` (Symfony 7.3+): import the bundle routing explicitly as before.
- **Messenger:** the handler is registered with `#[AsMessageHandler]` (autoconfiguration). If you re-declared `SendOutgoingMessageHandler` in your own services with a `messenger.message_handler` tag, remove that tag so the message is not handled twice.

## To 1.2.2

From **1.2.1** — security - media id check anchored at end of string.

```bash
composer update nowo-tech/whatsapp-business-bundle
```

- No breaking changes. No application upgrade steps.

## To 1.2.1

From **1.2.0** — symfony/yaml required at runtime.

```bash
composer update nowo-tech/whatsapp-business-bundle
```

- No application upgrade steps (`symfony/yaml` is now a declared runtime dependency).

## To 1.2.0

From **1.1.4** — security - media ids validated, Graph decoding/download errors mapped to GraphApiException.

```bash
composer update nowo-tech/whatsapp-business-bundle
```

- `downloadMedia()` with a non-node id now throws `InvalidMediaIdException`.
- HTTP and JSON decoding errors from the Graph API now surface as `GraphApiException` (and `MessageSendFailedEvent` fires).

## To 1.1.4

From **1.1.3** — dependency refresh and repository maintenance.

```bash
composer update nowo-tech/whatsapp-business-bundle
```

- No breaking changes. No application upgrade steps.

## To 1.1.3

From **1.1.2** — dependency refresh only. No breaking changes. No application upgrade steps.

```bash
composer update nowo-tech/whatsapp-business-bundle
```

## To 1.1.2

From **1.1.1** — REQ-CS-008 Igor FrankenPHP worker audit (igor-php require-dev, igor.json, make igor).

```bash
composer update nowo-tech/whatsapp-business-bundle
php bin/console cache:clear
```

- No application upgrade steps for require-dev Igor tooling (REQ-CS-008). Consumers do not pull `igor-php/igor-php` transitively.

## From 1.1.0 to 1.1.1

FrankenPHP worker hardening (safe under worker mode even when the kernel is not reset between requests). **No code changes required** for typical apps.

```bash
composer update nowo-tech/whatsapp-business-bundle
```

Behaviour change for profiles using `transport: mock` (including the zero-config default profile):

- `MockTransport::recorded()` is cleared at the start of every main HTTP request (sub-requests keep it), not only by `kernel.reset`. Read it in the same request that sent the messages; do not rely on it to carry sends from one request to the next.
- `recorded()` keeps only the most recent `MockTransport::DEFAULT_MAX_RECORDED` (100) entries. Code that builds `MockTransport` directly can pass a different limit as the second constructor argument.

## From 1.0.x to 1.1.0

Security hardening release. Most apps need **no code changes** if they already use HMAC webhooks and inject `WhatsappClientInterface` / `nowo_whatsapp_business.client`.

```bash
composer update nowo-tech/whatsapp-business-bundle
```

### Behaviour changes to review

1. **`allow_unsigned_webhooks` default is `false`** for the zero-config / default profile template.  
   - Production: keep `false` and set `app_secret`.  
   - Local demos without Meta signatures: set `allow_unsigned_webhooks: true` explicitly (the bundle demo already does).

2. **Named profile / graph / transport / client definitions are private.**  
   - Prefer constructor injection of `WhatsappClientInterface` or the public alias `nowo_whatsapp_business.client`.  
   - Do not `$container->get('nowo_whatsapp_business.profile.*')` (or `.graph.*` / `.transport.*` / `.client.*`) unless you mark them public in your own compiler pass.

3. **Media downloads** only accept HTTPS URLs on Meta hosts (or the host of your `graph_base_uri`). Off-allowlist URLs throw `GraphApiException` with a generic message; redirects are not followed.

4. **Webhook error HTTP bodies** are generic (`Unknown WhatsApp Business profile.` / `Invalid WhatsApp webhook signature.`). Rely on logs/status codes, not response text.

5. **Transport / Graph failure messages** no longer echo raw transport exception text (avoids leaking tokens mirrored in error strings).

## From 1.0.0 to 1.0.1

No breaking changes. **No application upgrade steps.**

```bash
composer update nowo-tech/whatsapp-business-bundle
```

## 1.0.0

First public release. No upgrade path.
