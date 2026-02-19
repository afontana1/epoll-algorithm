# epoll / kqueue / event loop learning demo

This repo is a small, self-contained learning project that explains how modern
network servers wait on many sockets at once. It’s a React single-page app that
walks through:

- `epoll` + a Red-Black Tree interest set
- `kqueue` as a generalized event notification system
- A minimal user-space event loop (generators + selectors)

The UI renders the Python reference implementations and can execute them in the
browser using Pyodide.

## Project layout

- `frontend/`
- `frontend/src/`
- `frontend/src/pages/`
- `frontend/src/components/`
- `frontend/src/utils/`
- `frontend/algorithms/`

Highlights:

- `frontend/src/App.jsx` wires the tabbed navigation and page routing.
- `frontend/src/pages/EpollPage.jsx`, `KqueuePage.jsx`, `EventLoopPage.jsx` are the
  three narrative/teaching pages.
- `frontend/src/components/common/CodeBlock.jsx` runs Python snippets in-browser
  via Pyodide and shows stdout/stderr.
- `frontend/algorithms/` contains the Python “toy” models that mirror the UI:
  - `epoll-rbtree/` — `rbtree.py` and `epoll_rbtree.py`
  - `kqueue/` — `kqueue.py`
  - `event-loop/` — `event_loop.py`

## How it works

- The React UI renders the Python files using Vite’s `?raw` import to load source
  text at build time.
- `CodeBlock` injects the Pyodide runtime from a CDN, writes the selected files
  into a temporary in-memory filesystem, and executes the snippet.
- Each page pairs a conceptual explanation with an executable Python demo.

## Run the web app

Prereqs:

- Node.js + npm

Commands:

```bash
cd frontend
npm install
npm run dev
```

Then open the local dev server URL printed by Vite.

Build and preview:

```bash
cd frontend
npm run build
npm run preview
```

## Run the Python demos locally (optional)

You can run the toy implementations directly with Python 3. For the epoll model,
run from its directory so the local `rbtree` import resolves:

```bash
cd frontend/algorithms/epoll-rbtree
python epoll_rbtree.py
```

Other demos:

```bash
cd frontend/algorithms/kqueue
python kqueue.py
```

```bash
cd frontend/algorithms/event-loop
python event_loop.py
```

Each script has a `__main__` demo and prints a short trace showing how events
flow through the model.
