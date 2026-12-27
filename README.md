# Tracewise — Error Intelligence

Tracewise is a privacy-first, browser-based error intelligence tool that turns raw stack traces into clear, actionable next steps. Paste an error or drop a log file to identify the likely cause, source location, and a focused fix—without sending code anywhere.

## Why Tracewise?

Debugging often starts with a noisy trace, a vague error message, and a blank search tab. Tracewise creates a faster first debugging loop: it classifies the failure, surfaces the useful application frame, explains the issue in plain language, and provides a safe next move.

## Features

- **Rule-based diagnosis** for common JavaScript/Node, React, and Python failures
- **Runtime and source detection** from familiar stack-trace formats
- **Paste or drop** `.txt` and `.log` files directly into the workspace
- **Focused fix snippets** that can be copied into an editor or ticket
- **Local analysis history** for the three most recent diagnoses
- **Markdown report export** for sharing a debugging summary with a teammate
- **Zero backend and zero API keys** — all processing stays in the browser

## Supported patterns

| Runtime | Example signals | What Tracewise helps identify |
| --- | --- | --- |
| JavaScript / Node | `TypeError`, `Cannot find module`, `SyntaxError` | Missing values, unresolved imports, parser failures |
| React | `Too many re-renders`, component stack frames | Render loops and state-update mistakes |
| Python | `Traceback`, `NoneType` | Empty lookup results and invalid dictionary access |

## How it works

1. Paste a stack trace or drop a log file.
2. Tracewise detects the likely runtime and scans for known error patterns.
3. The app surfaces the most relevant source frame and explains the failure in plain language.
4. Copy the suggested fix or export a Markdown report for a bug ticket, pull request, or teammate.

## Run locally

No installation is required. Open [`index.html`](index.html) in any modern browser.

For the most reliable local experience, serve the repository folder:

```powershell
python -m http.server 8080
```

Then visit [http://localhost:8080](http://localhost:8080).

## Quick demo trace

Paste this example, then select **Analyze trace**:

```text
TypeError: Cannot read properties of undefined (reading 'map')
    at renderItems (src/components/ItemList.jsx:18:23)
    at ItemList (src/components/ItemList.jsx:31:3)
    at renderWithHooks (node_modules/react-dom/cjs/react-dom.development.js:15486:18)
```

Tracewise will explain that `.map()` is being called before the list data exists and will recommend initializing or guarding the array.

## Privacy

Tracewise does not send traces to a server. Analysis happens inside the page, and recent history is stored only in the current browser’s `localStorage`. Users can clear that history at any time.

## Tech notes

The project is a self-contained HTML application with CSS and vanilla JavaScript. It is intentionally dependency-free, making it ideal for a hackathon demo, a static host, or an internal developer-support prototype.

## Future directions

- Expand rule packs for Java, Go, and database errors
- Add user-defined diagnostic rules
- Support saved, shareable error reports
- Add optional AI-powered explanation as a separate, opt-in step

## Built for

Fast hackathon demos, developer support workflows, and approachable debugging practice.
