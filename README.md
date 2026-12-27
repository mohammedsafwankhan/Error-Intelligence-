# Tracewise — Error Intelligence

Tracewise is a privacy-first, browser-based error intelligence tool. Paste or drop a stack trace to receive a clear diagnosis, detected runtime, likely source location, evidence, and a copyable suggested fix.

## Highlights

- Analyzes common JavaScript/Node, React, and Python error patterns
- Supports pasting traces or dropping `.txt` and `.log` files
- Identifies the likely application source frame and runtime
- Provides focused diagnostics and copyable fix snippets
- Stores the three most recent diagnoses locally in the browser
- Exports an analysis as a Markdown report
- Runs entirely in the browser: no backend, account, API key, or network request

## Run it

No installation is required. Open [`outputs/index.html`](outputs/index.html) directly in a browser, or serve this folder locally:

```powershell
cd outputs
python -m http.server 8080
```

Visit `http://localhost:8080`.

## Test it

Paste this sample trace and choose **Analyze trace**:

```text
TypeError: Cannot read properties of undefined (reading 'map')
    at renderItems (src/components/ItemList.jsx:18:23)
    at ItemList (src/components/ItemList.jsx:31:3)
    at renderWithHooks (node_modules/react-dom/cjs/react-dom.development.js:15486:18)
```

Tracewise should explain that `.map()` is being called before the data exists and suggest initializing or guarding the array.

## Project structure

```text
outputs/
  index.html      # Self-contained application: HTML, CSS, and JavaScript
README.md         # Project overview and usage
```

## Privacy

Trace data is processed in the page itself. Recent history is kept only in the browser's `localStorage`; it is never transmitted by Tracewise.

## Built for

Fast hackathon demos, developer support workflows, and approachable debugging practice.
