CloudPainter is a browser-based sketch workspace for drawing over reference photos or a blank canvas. Editing, autosaving, and PNG/PDF exports run locally in the browser; optional account and AI features use a separate API server.

**Stack:** React 19 and Vite for the web app, Express 5 for the API, Node.js 24, and PostgreSQL 16. The project uses pnpm workspaces.

The editable sketches are stored in browser-local storage, not synced to an account or backed up in the cloud. The provided information lists no deployed URL; it does not establish whether the optional server-backed features are configured in any live environment.