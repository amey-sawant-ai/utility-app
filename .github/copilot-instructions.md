# Copilot instructions — utility-app ✅

Purpose: short, actionable guidance so AI coding agents can be immediately productive in this repository.

## Quick facts
- Language: **Rust** (edition `2024`).
- Single binary crate (see `Cargo.toml`).
- Entry point: `src/main.rs` (small GUI app using `gpui` and `gpui_component`).
- No CI/workflows or existing AI instruction files were found in the repo.

---

## How to build & run (exact commands)
- Build: `cargo build` or `cargo check`
- Run: `cargo run` (requires a graphical session — X11/Wayland) ⚠️
- Format & lint: `cargo fmt --all` and `cargo clippy --all-targets --all-features` (recommended before PRs)
- Tests: `cargo test` (there are no tests currently in the repo)

> Note: this is a GUI application. Running in headless CI requires an X server (Xvfb) or an alternate strategy.

---

## Architecture & important patterns (high signal)
- The app is a single-window GUI built with `gpui`/`gpui_component`. Inspect `src/main.rs` to see the lifecycle.

- Application lifecycle pattern (copy from `src/main.rs`):

```rust
let app = Application::new();
app.run(move |cx| {
    // This must be called before using any GPUI Component features.
    gpui_component::init(cx);

    cx.spawn(async move |cx| {
        cx.open_window(WindowOptions::default(), |window, cx| {
            let view = cx.new(|_| HelloWorld);
            // This first level on the window, should be a Root.
            cx.new(|cx| Root::new(view, window, cx))
        })?;

        Ok::<_, anyhow::Error>(())
    })
    .detach();
});
```

- Key constraints and expectations for modifications:
  - **Always call** `gpui_component::init(cx)` inside the `app.run(...)` closure before creating/using component types.
  - The top-level element placed on a window **must** be a `Root`. See the `Root::new(view, window, cx)` pattern.
  - Use `cx.new(|_| ComponentType)` to instantiate components and `cx.open_window(...)` for windows.
  - Use `cx.spawn(...).detach()` for background async tasks attached to the UI context.

- UI widget conventions (example from `HelloWorld`): chaining builder-style APIs (e.g., `Button::new("ok").primary().label("Let's Go!")`) and `.on_click(|_, _, _| ...)` closures.

---

## Files to inspect for context
- `src/main.rs` — core app lifecycle and example component (`HelloWorld`).
- `Cargo.toml` — dependencies (`gpui`, `gpui-component`, `anyhow`).

---

## What I looked for (and what’s missing)
- No `.github` workflows discovered — repo currently has no CI.  
- No tests or examples folder found.  
- No project-level README — this makes the `main.rs` comments the canonical quick reference.

---

## Guidance for an AI agent (specific, actionable)
- When changing UI initialization or window handling, update `src/main.rs` and **run** `cargo run` locally (desktop) to validate — GUI behavior can't be validated by `cargo test` alone.
- Follow the explicit patterns above: if you add components, ensure `gpui_component::init(cx)` is still called and that windows get a `Root` as the first-level element.
- Avoid adding tests that require a display unless you add a headless harness or mock abstractions.
- If adding a CI workflow, include these steps: `cargo fmt -- --check`, `cargo clippy -- -D warnings`, `cargo test`, and `cargo build` (with Xvfb if the job needs to execute the GUI binary).

---

## Examples for quick copy/paste
- Safe background task that opens a window (adapted from repo):

```rust
cx.spawn(async move |cx| {
    cx.open_window(WindowOptions::default(), |window, cx| {
        let view = cx.new(|_| MyComponent);
        cx.new(|cx| Root::new(view, window, cx))
    })?;
    Ok::<_, anyhow::Error>(())
}).detach();
```

---

If you'd like, I can:
- Add a short `README.md` that mirrors these instructions,
- Add a basic `.github/workflows/ci.yml` with lint/build/test steps, or
- Add a tests scaffold and a simple unit test.

Please review and tell me any missing details or preferred phrasing so I can iterate. 🔧