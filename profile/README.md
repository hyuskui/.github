<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <img alt="hyuskui" src="assets/logo-light.svg" width="300">
</picture>

### shadcn/ui for GPUI, in Rust.

Beautifully designed components for [GPUI](https://www.gpui.rs), the GPU-accelerated UI framework behind the Zed editor.<br>
Copy them into your app with one command and make them your own.

[![crates.io](https://img.shields.io/crates/v/hyuskui.svg?style=flat-square&color=0a0a0a)](https://crates.io/crates/hyuskui)
[![downloads](https://img.shields.io/crates/d/hyuskui.svg?style=flat-square&color=0a0a0a)](https://crates.io/crates/hyuskui)
[![docs](https://img.shields.io/badge/docs-ui.hyuskui.com-0a0a0a?style=flat-square)](https://ui.hyuskui.com/docs)
[![license](https://img.shields.io/badge/license-MIT-0a0a0a?style=flat-square)](https://github.com/hyuskui/ui/blob/main/LICENSE)

<a href="assets/hyuskui-launch.mp4"><img src="assets/hyuskui-launch.gif" alt="hyuskui in 45 seconds: forms, logins, charts, tables, AI Elements and Crypto Elements running natively in GPUI" width="840"></a>

<sub>▶ <a href="assets/hyuskui-launch.mp4">Watch the full video with sound</a></sub>

</div>

## Get started

```sh
cargo install hyuskui
cargo hyuskui init              # src/theme.rs and src/ui/mod.rs
cargo hyuskui add button card   # copies the source into src/ui/, yours to edit
```

No runtime dependency, no lock-in: every component is plain Rust in your `src/`.

## What's inside

| | What you get |
| :-- | :-- |
| **[66 components](https://ui.hyuskui.com/docs/components)** | Button, Dialog, Form, Data Table, Sidebar, Calendar, Chart and more, with one `theme.rs` for light and dark. |
| **[AI Elements](https://ui.hyuskui.com/docs/ai-elements)** | 21 patterns for agent apps: Chat, Prompt Input, Reasoning, Tool, Plan, Terminal, Test Results. |
| **[Crypto Elements](https://ui.hyuskui.com/docs/crypto-elements)** | 17 patterns for wallets and dApps on EVM, Solana and Bitcoin: swaps, approvals, signing, gas and transaction status. |
| **[Blocks](https://ui.hyuskui.com/blocks/featured)** | Whole screens: dashboards, sidebars, login and signup pages. |
| **[Charts](https://ui.hyuskui.com/charts/area)** | Area, bar, line, pie, radar and radial charts, drawn natively on the GPU. |
| **[Create](https://ui.hyuskui.com/create)** | Pick a base color, accent, radius and font, then copy the generated theme. |
| **[Figma](https://ui.hyuskui.com/docs/figma)** | The tokens and components as a Figma design file. |

## Repositories

- **[hyuskui/ui](https://github.com/hyuskui/ui)**: the component registry, the `cargo hyuskui` CLI and the docs site.

<div align="center">

<a href="https://ui.hyuskui.com"><img src="assets/og.png" alt="hyuskui components" width="840"></a>

<sub><a href="https://ui.hyuskui.com">ui.hyuskui.com</a> · <a href="https://hyuskui.com">hyuskui.com</a> · <a href="https://crates.io/crates/hyuskui">crates.io</a></sub>

</div>
