# discord.goover.dev

Static **Cloudflare Pages** landing page for the official **goover.dev Discord Community** (`https://discord.goover.dev`).

## Features
- **Live Discord Widget Integration**: Fetches live online member count, active member avatars, and the official `discord.gg` invite URL (`https://discord.gg/kNbcKyG5` fallback) directly from Discord's public Guild Widget API (`1158000498952126464`).
- **Bilingual (DE / EN)**: Automatic browser language detection with persistent `DE` / `EN` toggle.
- **Unified goover.dev Glassmorphism Design**: Zero external dependencies, matching `donate.goover.dev` with animated background orbs, topic showcase cards, and 1-click invite link copy.
- **Security Headers (`_headers`)**: Strict Content-Security-Policy (allowing iframe embedding from `goover.dev` / `*.goover.dev`), `X-Content-Type-Options: nosniff`, and `Referrer-Policy`.

## Deployment (Cloudflare Pages)
1. Connect the repository in Cloudflare Pages (or upload the folder directly).
2. Build command: *(none — static HTML)*
3. Output directory: `/`
4. Custom domain: `discord.goover.dev`

## Contributors & Support
- **Contributors:** See [`CONTRIBUTORS.md`](CONTRIBUTORS.md)
- **Support:** [donate.goover.dev](https://donate.goover.dev)
