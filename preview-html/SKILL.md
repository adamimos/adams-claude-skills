---
name: preview-html
description: Serve a local HTML directory over HTTP on a free port and open it in a cmux browser pane on the user's laptop. Falls back to printing the URL when not in cmux. Use this whenever the user wants to view a static HTML artifact from a remote SSH'd session — e.g. "preview the viewer", "open the dashboard", "let me see the HTML", "serve paper/viewer", "show me the report". Don't use this for arbitrary URLs (use a direct `cmux browser open` for those) — this skill is for serving a *local directory* and opening it.
---

# /preview-html — Serve and open a local HTML directory

When invoked, do all of the following in one go. Keep the user-facing output short: a single URL line and one PID/cleanup line are enough.

## 1 — pick the directory to serve

Use, in priority order:

1. The path the user named in their prompt, if any. Accept either a directory or a single `.html` file (in the latter case, serve the file's parent dir and direct the user to `http://localhost:PORT/<filename>`).
2. The first existing dir among: `paper/viewer/`, `viewer/`, `docs/site/`, `docs/`, `public/`, `dist/`, `build/`, `site/`.
3. The current working directory.

Warn (don't error) if the chosen directory has no `index.html` — Python's `http.server` will still serve other files via a directory listing.

## 2 — pick a free port

Default to **8765**. If it's already in use (`ss -tln 2>/dev/null | grep -q ":$PORT "`, or `lsof -iTCP:$PORT -sTCP:LISTEN -t 2>/dev/null`), step up through 8766..8775. If all 11 are taken, ask the user which port to use instead of forcing.

If a previous `/preview`-style server is already on the chosen port (PID file `/tmp/preview_$PORT.pid` exists and the PID is alive), reuse it instead of spawning a duplicate — just re-run the cmux step.

## 3 — start the server in the background

```bash
( cd "$DIR" && nohup python3 -m http.server "$PORT" \
    > "/tmp/preview_${PORT}.log" 2>&1 & echo $! > "/tmp/preview_${PORT}.pid" )
sleep 1
curl -sf "http://localhost:${PORT}/" -o /dev/null && echo "server up" \
    || { echo "server failed to start"; tail -5 "/tmp/preview_${PORT}.log"; }
```

Use `python3` (or `python`) — don't assume a venv.

## 4 — open it in cmux (or fall back)

If both `CMUX_SOCKET_PATH` and `CMUX_BUNDLED_CLI_PATH` are set in the env:

```bash
"$CMUX_BUNDLED_CLI_PATH" browser open "http://localhost:${PORT}/"
```

This pops a browser pane in cmux on the user's laptop (rendered locally, but HTTP traffic routes through the remote box's loopback — that's how cmux remote workspaces handle localhost URLs).

If those env vars aren't set, you're not in a cmux remote workspace. Print the URL and tell the user the appropriate manual step:

- "From your laptop, run `ssh -N -L ${PORT}:localhost:${PORT} <this-host>` then open `http://localhost:${PORT}/` in any browser."

## 5 — report to the user

Output (concise):

```
http://localhost:${PORT}/   (serving ${DIR})
stop: kill $(cat /tmp/preview_${PORT}.pid)
```

Add a note ONLY if something surprising happened (different port than default, no index.html, reused existing server, etc.).

## Stopping / cleanup

If the user says "stop the preview" / "kill the server" / similar, kill the PID files:

```bash
for f in /tmp/preview_*.pid; do
  [ -f "$f" ] || continue
  PID=$(cat "$f"); kill "$PID" 2>/dev/null && echo "killed $PID ($(basename $f))"
  rm -f "$f"
done
```

## Things to avoid

- Don't `kill` an existing server on the target port unless the user asked — pick a different port instead.
- Don't run `xdg-open`. On a headless remote box it'll fail noisily; cmux's browser-pane route is the only thing that works.
- Don't serve a directory containing secrets or `.env` files without asking first. Python's `http.server` lists everything that's not behind an explicit `index.html`.
- Don't add backgrounded servers to the task list; they're ephemeral and managed via PID files.

## Why cmux's browser pane and not a regular tab

The cmux browser pane on the user's laptop transparently routes HTTP/WebSocket through the SSH connection to the remote box's loopback. So `http://localhost:PORT/` from inside a cmux pane = `http://localhost:PORT/` on the remote host. The user's normal browser (Safari/Chrome outside cmux) cannot reach the URL without a manual `ssh -L` forward.
