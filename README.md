<p align="center">
  <img src="docs/assets/ddfile-logo.png" alt="DDFile logo" width="160">
</p>

# DDFile Viewer

Stuck on a part of a map? Open **Esc → Viewer** to see how someone else got through it while you stay connected to the server. When Viewer finds a match, playback starts near your tee or camera.

On a 0.6 server, you can also open a local recording from **Esc → Demos** without disconnecting.

[Download a preview build](https://github.com/ddfile/ddfile-viewer/releases)

## Install

| Platform | Builds |
| --- | --- |
| Windows x64 | DDNet, TClient and BestClient ZIPs |
| Android ARM64 | DDNet APK |

On Windows, extract the ZIP into a fresh folder and run `DDNet.exe`. Get new preview builds from Releases. On Android, install the DDNet APK.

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
