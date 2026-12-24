<p align="center">
  <img src="docs/assets/ddfile-logo.png" alt="DDFile logo" width="160">
</p>

# DDFile Viewer

Stuck on a part? Press **Esc → ▶ Viewer** to see how another player got through it. Viewer looks for your tee or camera position in the replay and starts near that spot when it finds a match. Close the replay and you’re right back on the server.

**[Download a preview build](https://github.com/ddfile/ddfile-viewer/releases)** · [Watch the 90-second demo on YouTube](https://youtu.be/OMgcEsTiVJQ)

[![Watch Viewer in action on YouTube](docs/assets/viewer.jpg)](https://youtu.be/OMgcEsTiVJQ)

[Team replay](https://youtu.be/OMgcEsTiVJQ?t=0) · [6-hour run on Springlobe 4](https://youtu.be/OMgcEsTiVJQ?t=20) · [Compare runs](https://youtu.be/OMgcEsTiVJQ?t=39) · [KoG Free-View](https://youtu.be/OMgcEsTiVJQ?t=64) · [DDROCK](https://youtu.be/OMgcEsTiVJQ?t=77)

We built Viewer as a feature for existing DDNet clients. The builds below are unofficial previews. Our [proposal for the official DDNet client](https://github.com/ddnet/ddnet/pull/13202) is still a draft.

## Install

| Platform | Builds |
| --- | --- |
| Windows x64 | DDNet, TClient and BestClient ZIPs |
| Android ARM64 | DDNet APK |

On Windows, extract the ZIP into a fresh folder and run `DDNet.exe`. Get new preview builds from Releases. On Android, install the DDNet APK.

## Using Viewer

- **Compare runs.** Left-click the replay name for the next run or right-click for the previous one. Viewer looks for the same spot in each run, even when the timestamps differ.
- **Look ahead.** In Free-View, move the camera to the part you want to see, then open Viewer.
- **Use local demos only.** Turn off both archives under **Settings → DDNet → Demo**. On a 0.6 server you can also open a local recording from **Esc → Demos** without disconnecting.

## Replay sources

Viewer can open local recordings, public replays from DDNet Watch, and player-uploaded replays from DDFile. Public DDNet replays are available without an account. DDFile replays follow the archive's sign-in and community access rules.

## Source code

| Build | Branch |
| --- | --- |
| TClient | [`main`](https://github.com/ddfile/ddfile-viewer/tree/main) |
| DDNet and Android | [`ddfile/ddnet-preview`](https://github.com/ddfile/ddfile-viewer/tree/ddfile/ddnet-preview) |
| BestClient | [`ddfile/bestclient-preview`](https://github.com/ddfile/ddfile-viewer/tree/ddfile/bestclient-preview) |

## Integration

Adding Viewer to a DDNet-based client? The [integration guide](docs/INTEGRATION.md) lists the upstream versions, shows how to apply the patch, and explains how to keep the DDFile source working.

If you port Viewer to another client, we'd appreciate a link back to this repository and keeping DDFile available as a replay source.

Thanks to the [DDNet](https://ddnet.org/), [TClient](https://tclient.app/) and [BestClient](https://bestclient.fun/) contributors whose work these builds are based on. See the [license](license.txt) for details.
