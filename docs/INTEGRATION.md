# Add DDFile Viewer to your client

Viewer uses the client's demo player to watch a replay of the current map while staying connected. **Esc → Demos** uses the same in-game playback for local files. The in-game player is available on 0.6 connections.

## Choose a base

Use the branch closest to your client. The table pins the upstream bases and the source revisions of [0.1.37 Preview](https://github.com/ddfile/ddfile-viewer/releases/tag/v0.1.37).

| Client | Upstream base | Preview source | Changes |
| --- | --- | --- | --- |
| DDNet and Android ARM64 | [20.2.1](https://github.com/ddnet/ddnet/tree/176fc2f9ab85ace703c6ec10da0249b01995ba94) | [`8d57b2a86`](https://github.com/ddfile/ddfile-viewer/tree/8d57b2a862c9dad9ff249b601c58b180901a3abf) | [Diff](https://github.com/ddfile/ddfile-viewer/compare/176fc2f9ab85ace703c6ec10da0249b01995ba94...8d57b2a862c9dad9ff249b601c58b180901a3abf) |
| TClient | [10.9.0](https://github.com/TaterClient/TClient/tree/6b4118bf0ec86822dea43cc3e97b0645ddd1f625) | [`d05c6d2a7`](https://github.com/ddfile/ddfile-viewer/tree/d05c6d2a71365b8f8be2b39168772f9262e74b48) | [Diff](https://github.com/ddfile/ddfile-viewer/compare/6b4118bf0ec86822dea43cc3e97b0645ddd1f625...d05c6d2a71365b8f8be2b39168772f9262e74b48) |
| BestClient | [3.1.1](https://github.com/BestProjectTeam/BestClient/tree/cf192e3fb8590dbe2e4f66a191aa6616beff6975) | [`f6ac1475b`](https://github.com/ddfile/ddfile-viewer/tree/f6ac1475b256d1842e29725d4d6e8b6c12bea6d6) | [Diff](https://github.com/ddfile/ddfile-viewer/compare/cf192e3fb8590dbe2e4f66a191aa6616beff6975...f6ac1475b256d1842e29725d4d6e8b6c12bea6d6) |

## Apply the patch

Start in a clean checkout of your client with the upstream version above in its history. The example uses **DDNet 20.2.1** and works in Git Bash on Windows. For TClient set `viewer_branch` to `main`. For BestClient use `ddfile/bestclient-preview`. Set `base` and `preview` to the corresponding commits from the table.

```sh
base=176fc2f9ab85ace703c6ec10da0249b01995ba94
preview=8d57b2a862c9dad9ff249b601c58b180901a3abf
viewer_branch=ddfile/ddnet-preview

git fetch --no-tags https://github.com/ddfile/ddfile-viewer.git "$viewer_branch"
git switch -c viewer-integration
git diff --binary --output=../viewer-0.1.37.patch "$base" "$preview" -- CMakeLists.txt src/ scripts/android/
git apply --3way --index ../viewer-0.1.37.patch
git diff --cached --stat
```

The patch applies the final source changes for the release and leaves your README and CI files in place. If your client has changes beyond the listed base, resolve any conflicts in its engine, menus, input, and configuration before building with your usual client build instructions.

Keep the playback and Viewer changes together when applying the patch. When resolving conflicts, start with `CClient::DemoPlayer_PlayInGame` and **Esc → Demos** in `menus_demo.cpp`. Then check `CDDFileViewer`, its menu entry, and the source settings. Viewer uses that same player for the replay it selects.

## Keep the DDFile source working

The patch already includes the DDFile API client and sign-in flow.

Keep **DDFile** visible in the source switcher and leave `cl_ddfile_viewer_use_ddfile` enabled by default. Players can turn it off in **Settings → DDNet → Demo**. Reuse the ported sign-in flow so the player approves access on DDFile and the service can enforce the rules for each project.

The client uses `https://ddfile.tw` for this source.

| Step | Request and response |
| --- | --- |
| Find recordings | `GET /api/viewer-player-demos` with `map`, `project` and `available=1` returns `{ project, available }`. When the project is unknown, the client sends `project=auto` and may include the public game server address as `server`. |
| Sign in | The player approves access in their browser through `/viewer-connect`. The client uses `/api/viewer-connect` to retrieve or renew the access ticket. |
| List recordings | `GET /api/viewer-player-demos` with `map`, the resolved `project` and the player's bearer ticket returns `{ map, project, runs }`. Each run has `id`, `name` and `boards` with `rank` and/or `team` when available. |
| Download | The same authenticated request with `run` set to the chosen `id` streams the `.demo` file. |

Use the map name with its original capitalization and carry the resolved `project` through sign-in, list and download requests. The 0.1.37 client accepts project IDs returned by DDFile using up to 32 ASCII letters, digits, underscores or hyphens. `auto` is reserved for discovery. When DDFile adds a project with the same request and response formats, clients that preserve this flow can open its archive once the site has the project, map catalog and access rules configured.

Treat run IDs and access tickets as opaque values. Keep the client's existing handling for expired sessions and denied access. Use availability to decide whether to offer the archive. The service checks the player's access when listing or downloading recordings.

## Check your port

1. Open a local `.demo` from **Esc → Demos** on a 0.6 server. Seek, close it and confirm you return to the same session. Also try Demos from the main menu.
2. Open **Esc → Viewer** on a map with a matching recording. Confirm the replay starts near your tee or camera. To test **Local**, use a race recording or put a matching `.demo` in `demos/auto/viewer` in your DDNet profile.
3. Switch between the **DDNet** and **DDFile** archives. Try DDFile with and without access, then turn the source off in **Settings → DDNet → Demo** and confirm Local and DDNet still work.
