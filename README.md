# Blender Bridge

Give your AI coding agent direct access to your live Blender scene.

Blender Bridge is a lightweight Blender addon that opens a local HTTP server so any coding agent can execute Python in your running Blender session. No MCP server, no Node.js, no helper scripts. Install the addon, toggle it on, and your agent has full `bpy` API access.

## Install

1. Download the zip from [Releases](https://github.com/wlk-r/blender-bridge/releases)
2. In Blender: **Edit > Preferences > Add-ons > Install** — select the zip
3. Enable **Blender Bridge** in the addon list

## Usage

1. Click the bridge icon in the top-right of the top bar to start the server. Its active port appears beside the icon.
2. **Ctrl+Click** the same icon to copy the agent instructions to your clipboard
3. Paste those instructions into your coding agent's context (chat, project docs, etc.)
4. Your agent can now talk to Blender

Or skip the paste and tell the agent the port: "Blender Bridge is on port 9797" is enough. A plain `GET http://127.0.0.1:<port>` returns the same instructions, filled in for that Blender.

Open each file in a separate Blender process and enable its bridge to work with multiple files simultaneously. Each bridge binds its own available port, starting at the preferred port and skipping occupied ports. Ctrl-click copies the actual port, current file, and timeout; the bridge must be active. Loading another file in an active process moves the bridge to a new port, so an agent working on the old file cannot edit the new one by mistake: copy fresh instructions or give the agent the new port afterward. Saving or renaming the current file keeps its port.

**Ctrl+Alt+Click** the icon to activate Bridge if needed and open a terminal in the current file's folder (or `~/Documents/blender-bridge-sessions` if the file is unsaved), ready to launch your agent. Bridge stays active if it is already running.

On macOS the terminal is Rex when installed, then Ghostty, then Terminal; the **Terminal** setting picks which one comes first. In Rex, the terminal is a tab named after the file, in a session named `Blender Bridge`: the first click creates the session, other files add their own tabs to it, and clicking again for a file that already has a tab returns to that tab. The first time, macOS asks whether Blender may control Rex; that permission is what lets Rex switch to the session. Windows opens PowerShell; Linux tries Ghostty, then common terminal emulators.

The agent instructions tell your coding agent everything it needs to know about the HTTP protocol, safety rules, and Blender-specific gotchas.

### Quick test

Replace `9797` with the port displayed in Blender.

```bash
curl http://127.0.0.1:9797 --data-binary 'print(bpy.data.objects.keys())'
```

### Starting from the command line

An agent can start its own Blender and read the URL from its output:

```bash
blender --python-expr "import bpy; bpy.ops.bridge.toggle()"
# Blender Bridge listening for HTTP POST on http://127.0.0.1:9797
```

Blender needs its window: the bridge runs on a timer, and timers do not fire with `--background`.

## Agent Instructions

The addon ships with two instruction files that get copied to the agent's context:

| File | Purpose |
|---|---|
| `agent_instructions.md` | Global instructions shared with every agent. Covers the HTTP protocol, safety rules, tips, and gotchas. Edit with care — changes affect all agents. |
| `agent_instructions.local.md` | Optional. Your personal preferences, project-specific prompts, or extra context. Create this file in the addon folder to append to the global instructions. Not tracked by git. |

Both files can use the placeholders `{{URL}}`, `{{PORT}}`, `{{FILE}}`, `{{TIMEOUT}}` and `{{VERSION}}` (the Blender version), which are filled in when the instructions are copied or fetched.

## Protocol

| Request | What it does |
|---|---|
| `POST <url>` with Python source as the body | Runs it on Blender's main thread and replies with its output |
| `GET <url>` | Returns the agent instructions for this bridge |
| `GET <url>/status` | Status as JSON: whether Blender is busy, the running request, the queue length. Answered even while Blender is blocked |
| `GET <url>/result/<id>` | Waits for that request and returns its reply. The last 16 requests are kept |

The reply to a request is plain text: whatever the script printed, then the traceback if it failed. Lines starting with `[bridge]` are added by the bridge. The HTTP status tells you how it went:

| Status | Meaning |
|---|---|
| `200` | The script finished |
| `500` | The script raised an error |
| `504` | The script is still running or queued after the timeout. It was not cancelled; the reply has the output so far and the id to collect it with |
| `403` | The request came from a web page |

Send `Accept: application/json` for one JSON object instead (`ok`, `id`, `state`, `stdout`, `stderr`, `error` on failure, `undo` when the request became an undo step, `url` when a file load moved the bridge), or `Accept: application/x-ndjson` to stream output while the script runs: one JSON line per printed line (`channel`, `data`), then a final `result` line.

Each request runs as `__main__` in a fresh namespace with `bpy` and the `bridge` helpers. Tracebacks show the request's own source lines. `sys.exit()` ends the request, not Blender.

## Undo

A request that changes the scene becomes one undo step, so **Ctrl+Z** takes back exactly what the agent just did and **Ctrl+Shift+Z** brings it back. The step is named after the request's first comment line, for example `Bridge: add table legs`, and shows up in **Edit > Undo History**. Read-only requests add no step, so they do not use up your undo history.

Without this, edits made from a script are not undo steps at all: your next undo would remove them together with your own last action, and redo would not restore them.

## Several agents on one port

More than one agent can use the same port. Requests share one queue and Blender runs them one at a time, each one whole, so they cannot corrupt each other; a request stuck behind a long one gets a `504` and collects its reply from `/result/<id>`. What agents share is everything between requests: selection, mode, the current frame, and a single undo history. The agent instructions tell agents to make each request complete in itself, to name their own work, and not to undo unless their step is the latest. Blender still does one thing at a time, so for real parallel work give each agent its own Blender and file.

## Visual feedback

Requests get a `bridge` helper for looking at the scene. Its image functions save a PNG, return the path, and leave the scene, your viewport and the undo history untouched. The agent then opens the file with its own image tool.

| Helper | What it does |
|---|---|
| `bridge.look(objects)` | Saves one labelled image of the objects from the front, right, top and a perspective angle, framed to fit; the flat views share one scale so proportions compare. Geometry in front of and behind the objects is clipped away, so a room's walls do not hide what is inside. Takes objects or names; defaults to everything visible |
| `bridge.view()` | Saves what your 3D viewport shows now, at up to 960 px |
| `bridge.override('VIEW_3D')` | A context for operators that need an editor, since requests run without one: `with bridge.override(): bpy.ops.view3d.view_selected()` |

`bridge.look("Chair", views=("front", "left"), size=512)` picks the directions and the tile size. Images are drawn offscreen in the viewport's current shading mode, so they need Blender's window. Each call writes a new file in Blender's session temp folder, which Blender empties when it quits; the newest 32 are kept.

The agent instructions ask agents to use scene data for facts and an image for judgments, and to look at milestones rather than after every edit.

## Settings

In **Edit > Preferences > Add-ons > Blender Bridge**:

| Setting | Default | Description |
|---|---|---|
| Port | `9797` | Preferred starting port; skips occupied ports (restart to apply) |
| Undo Step per Request | on | Adds an undo step after each request that changes the scene. Turn it off if undo steps are slow in a very heavy file |
| Timeout | `60s` | How long a reply waits. Slower requests keep running and can be collected with `GET <url>/result/<id>` |
| Terminal | Rex | The terminal that Ctrl+Alt+Click opens: Rex, Ghostty, or the system's own. When it is not installed, the others are tried in that order |

## Limitations

- **Localhost only** — not designed for remote access
- **Sequential** — one command at a time
- **Blocking code freezes Blender** — time-intensive scripts or operations may temporarily freeze Blender's UI until completion. A "Not Responding" window title often just indicates a background process is still running
- **Security** — runs `exec()` on received code. Requests from web pages are refused, but there is no password: any program on your machine can run code as you through the bridge. Only use on trusted machines

---

Created by [Walker Nosworthy](https://github.com/wlk-r) | [MIT License](LICENSE)
