# The Stack UI

This repository contains the PIN-protected v50.1 shell. For a public, no-sign-in version, use **[Stack PWA](https://github.com/lilfangsproject-wq/stack-pwa)** or **[open the live demo](https://lilfangsproject-wq.github.io/stack-pwa/)**.

<p align="center">
  <a href="https://lilfangsproject-wq.github.io/stack-pwa/"><img src="https://raw.githubusercontent.com/lilfangsproject-wq/stack-pwa/public-release/docs/screenshots/home.png" width="240" alt="The public Stack PWA home screen with fictional demo data" /></a>
</p>

## v50.1 shell notes

PIN unlock → Cloudflare Worker BFF (`../worker/`). No browser `GITHUB_PAT`. No voice.
SW cache: `the-stack-shell-v50.1-rebirth`.

Secrets (Cloudflare only): `GITHUB_PAT`, `STACK_ACCESS_PIN`.

Live mirror: https://lilfangsproject-wq.github.io/the-stack-ui/
