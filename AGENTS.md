# AGENTS.md — php-websocket-rpc

Async RPC over WebSocket for PHP and TypeScript. Monorepo with 5 packages: 3 PHP (`rpc`, `rpc-client`, `rpc-server`) + 2 npm (`@php-websocket-rpc/client`, `@php-websocket-rpc/codegen`).

## Monorepo structure

Root `composer.json` uses `replace` to manage split packages (no separate composer.json in sub-packages needed during dev). Root `package.json` uses npm workspaces for the TS packages.

| Package | Path | Language | Type |
|---|---|---|---|
| `php-websocket-rpc/rpc` | `src/Rpc/` | PHP | Core: data model, serialization, middleware pipeline, contract attributes |
| `php-websocket-rpc/rpc-client` | `src/RpcClient/` | PHP | Async WebSocket RPC client with contract proxies |
| `php-websocket-rpc/rpc-server` | `src/RpcServer/` | PHP | Async WebSocket RPC server with rate limiting |
| `@php-websocket-rpc/client` | `src/TypescriptRpcClient/` | npm | TS/JS client (browser + Node.js) |
| `@php-websocket-rpc/codegen` | `src/TypescriptCodegen/` | npm | TS interface generator from PHP contracts |

## Key commands

### PHP
```sh
composer install
vendor/bin/phpunit                          # all PHP tests
vendor/bin/phpunit --testsuite=rpc           # single suite
vendor/bin/mago lint --baseline lint-baseline.toml src/   # lint
vendor/bin/mago format src/                  # format
vendor/bin/mago format --check src/          # format check
```

### TypeScript
```sh
npm ci
npm test                                     # vitest run --passWithNoTests
npm run build                                # rollup (client) + tsc (codegen)
npm run typecheck                            # tsc --noEmit for both packages
npm run lint                                 # oxlint
npm run format                               # oxlint --fix
npm run sync:versions                        # sync npm workspace versions
```

### Full CI order (`.github/workflows/tests.yml`)
PHP: `composer validate --strict` → `mago lint` → `phpunit`
TS: `npm ci` → `oxlint` → `npm run build` → `npm run typecheck` → `npm test`

## Architecture

### Wire protocol
- **Format**: MsgPack-encoded `[FQCN_string, props_object]` over WebSocket binary frames
- **Serialization**: PHP uses `ext-msgpack` (`msgpack_pack`/`msgpack_unpack`), TS uses `@msgpack/msgpack`
- **ID generation**: `bin2hex(random_bytes(16))` — 32-char hex string

### 5 RPC patterns (auto-detected from PHP interface signatures + attributes)

| Pattern | Detection | Wire action |
|---|---|---|
| Call/Response | Non-void return, no Iterator/callable | `ContractInvocation` → `ContractResponse` |
| Notification | `void` return, no callable param | `ContractInvocation` → no reply |
| Stream | `Iterator`/`Generator` return or `#[RpcStream]` | `ContractStreamInvocation` → 0+ `ContractStreamValue` → `ContractStreamClose` |
| Subscribe | Callable param + void, or `#[RpcSubscribe]` | Same wire as Stream (semantic difference) |
| Publish | `#[RpcPublish('channel')]` | `ContractPublish` → no reply (server broadcasts) |

### PHP attributes (contract interface annotations)
- `#[RpcSubscribe(channel: 'name', type: 'string')]` — method target
- `#[RpcPublish('channel')]` — method target
- `#[RpcStream(type: 'string')]` — method target
- `#[NeedAuthorization]` / `#[NeedAuthorization(roles: ['admin'])]` — class or method target

### Key classes

**PHP client** (`PhpWebsocketRpc\RpcClient\Client\`):
- `RpcClient::connect('ws://...')` — static factory, returns connected client
- `->createProxy(ServiceInterface::class)` — returns dynamic proxy using `proxy-manager-lts`
- Low-level `call()`, `notify()`, `subscribe()`, `publish()` are internal (used by the proxy layer)

**PHP server** (`PhpWebsocketRpc\RpcServer\Server\`):
- `RpcServer::attach($httpServer, $router, '/path', $logger)` — static factory
- `->registerService(Interface::class, $implementation)` — register handlers
- `->useAuthentication($authProvider, $authzProvider?)` — wires auth middleware + `#[NeedAuthorization]` checks
- `->use($middleware)` — register server middleware
- `->channel('name')->push($data)` — server-push to channel

**TS client** (`@php-websocket-rpc/client`):
- `RpcClient.connect(uri, options?)` — async factory
- `->createProxy<T>(options)` — returns JS `Proxy` with pattern dispatch
- Ships built-in `AuthServiceProxy` so users don't need codegen for auth
- `Subscription<T>` implements `AsyncIterable<T>` (push + await pattern)

### Middleware
Shared `MiddlewarePipeline` class. PHP: `ServerMiddlewareInterface` (handle payload + session), `ClientMiddlewareInterface` (handle payload). Built-in: `RateLimiterMiddleware`, auth middleware (auto-wired).

### Auth flow
1. Server calls `->useAuthentication($provider)` — wires auth middleware
2. `AuthenticationProvider::validateToken(string $token): ?WebsocketUserInterface`
3. User stored in `ClientSession` attribute `_auth_user`
4. `#[NeedAuthorization]` checked via reflection before dispatch
5. `ClientSessionContext::getSession()` — fiber-safe current session accessor for service methods

## Testing

- **PHP**: PHPUnit, `bootstrap=vendor/autoload.php`, 3 suites: `rpc`, `rpc-client`, `rpc-server`
- **TS**: vitest, co-located with source (`*.test.ts`), uses `vi.fn()` mocks (no real WebSocket)
- **PHP server tests** require `ext-msgpack` and run against a real server instance in-process

## CI/CD quirks

- **Monorepo split** (`.github/workflows/split.yml`): On push to `main` or tags, each `src/*` sub-directory is split to its own repo via `danharrin/monorepo-split-github-action`
- **npm release** (`.github/workflows/release.yml`): On push to `main` → dev tag (`0.1.0-dev.YYYYMMDD.SHA`); on `v*` tags → `latest`
- **Version sync**: `node scripts/sync-versions.mjs` (without args = sync to highest; with version = set specific)
- **Baseline lint**: `lint-baseline.toml` suppresses known issues (complexity, style) — do not add new baseline entries without discussion
- **`composer.lock` is gitignored**; `package-lock.json` is committed (reproducible CI builds)

## Codegen (`@php-websocket-rpc/codegen`)

- CLI: `php-rpc-codegen -i src/Contracts -o generated/contracts.ts`
- Parses PHP interfaces + enums + DTO classes via `php-parser` AST
- Generates: TS interfaces, `classMap` (for wire deserialization), enum types, proxy configs (`satisfies ProxyOptions`)
- Attributes recognized: `RpcStream`, `RpcSubscribe`, `RpcPublish`
- Pattern inference fallback: void → notify, non-void → call
- Example output: `examples/__generated/math-contracts.ts`

## Examples

All in `examples/`. Run server before client:
```sh
php examples/contract_server.php &   # starts ws://127.0.0.1:9502/rpc
php examples/contract_client.php      # exercises all 5 patterns
```

Auth example:
```sh
php examples/auth_server.php &
php examples/auth_client.php          # tests auth, roles, logout
```

TS client example: `examples/contract-ts-client.ts`

## Dependency notes
- PHP 8.5+ (uses `private(set)`, asymmetric visibility, property hooks)
- `ext-msgpack` required everywhere
- `amphp/amp` v3 — async runtime (fibers); all blocking ops use `\Amp\async()`
- `proxy-manager-lts` — PHP dynamic proxy generation (client)
- `@msgpack/msgpack` — TS msgpack binding
- `ws` — dev dependency for Node.js tests
