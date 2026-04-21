# kuickship-compiler-releases

Distribution binaries for the **KuickShip Connection Language (KCL)** compiler.

## What this is

This repository is the public distribution point for the native `kuickship-compiler` binary. The **source code** lives in a private repository; only the compiled, signed binaries + signed manifest are published here as GitHub Release assets.

## How to consume

Install the Composer package in your Laravel project:

```
composer require kuickship/compiler
```

Set the download URL in your project `.env`:

```
COMPILER_RELEASE_BASE_URL=https://github.com/dm-dev-01/kuickship-compiler-releases/releases/download/v2.0
```

The Composer post-install hook downloads the right binary for your platform and verifies it against `manifest.json`.

## Integrity

Every release includes:

- 5 native binaries (Linux x64/ARM64, macOS x64/ARM64, Windows x64)
- A `.sig` sidecar per binary (SHA-256 + HMAC-SHA256)
- `manifest.json` listing every binary with its SHA-256

SHA-256 verification is mandatory at install time. HMAC verification is optional (only runs when `KCL_SIGNING_SECRET` is set server-side).

## Built by

[KuickShip](https://kuickship.com) — the visual Laravel application builder.
