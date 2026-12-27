# Changelog

All notable changes to **discord.goover.dev** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Integrated self-hosted, cookieless Umami web analytics (`https://analytics.goover.dev/script.js`, `data-do-not-track="true"`, restricted to `discord.goover.dev`) and updated `_headers` CSP (`script-src` & `connect-src`).
- Added an automatic 5-second countdown redirect banner with progress bar and cancel button (DE/EN localized; automatically skipped when embedded inside an iframe) so analytics events are reliably recorded before redirecting to the Discord invite.
- Initial release of `discord.goover.dev` static Cloudflare Pages landing page with live Discord Widget API integration (`goover.dev` guild `1158000498952126464`), automatic `discord.gg/kNbcKyG5` invite link sync, DE/EN switcher, 1-click copy toast, 6 topic cards, SVG logo, and Cloudflare `_headers` security policy.
