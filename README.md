# meridian-cdn

Public hosting for the Meridian Gantt bundle.

`meridian.cdn.js` is a self-contained, **gated** build: it renders only when the
loading page presents a valid signed handshake token via `window.MERIDIAN_LICENSE`.
It contains no secrets (public verify key only) and reads all data through the
viewing user's own Quickbase session. Source lives in a separate private repo.

- Bundle: `https://smadison81.github.io/meridian-cdn/meridian.cdn.js`
- Stub template: `stub-template.html`
