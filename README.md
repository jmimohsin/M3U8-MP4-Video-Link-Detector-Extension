# M3U8 & MP4 Video Link Detector

See which playlists and video files a page loads as it plays. Copy a URL or open it in a Coders Hub media tool.

## Install M3U8 & MP4 Video Link Detector

Choose your browser to open its official store and confirm the installation.

| **[Add to Chrome](https://chromewebstore.google.com/detail/m3u8-mp4-video-link-detec/gklhencmhakjpenfakmopkooffnnngej)** | **[Get for Edge](https://microsoftedge.microsoft.com/addons/detail/m3u8-mp4-video-link-det/kanjcilkgdlhnapnabjlegdlpnbidooc)** | **[Add to Firefox](https://addons.mozilla.org/en-US/firefox/addon/m3u8-mp4-video-link-detector/)** |
| :---: | :---: | :---: |
| Chrome Web Store | Microsoft Edge Add-ons | Firefox Add-ons |

**Try it now.** Pin the extension to your toolbar for quick access. Start a video you own, open **Video Link Detector** and choose **Copy** beside a detected link.

[View the extension guide on Coders Hub](https://coders-hub.com/extensions/video-link-detector)

![An HLS playlist and two direct video files beside a sample film](assets/chrome-store/screenshot-1280x800.png)

## Read the results

Start playback, then open **Video Link Detector**. If you see several links, use the label to choose the resource you need.

| Label | Example | What it points to |
| --- | --- | --- |
| **HLS** | `master.m3u8` | A playlist that can reference multiple quality levels or segments |
| **DASH** | `manifest.mpd` | A manifest describing available media tracks |
| **FILE** | `trailer.mp4` | A direct file such as MP4, M4V, WebM or MOV |

**Copy** puts the URL on your clipboard. **Play** opens the [Online Video Player](https://coders-hub.com/tools/video/online-video-player). **Download** opens the [HLS Downloader](https://coders-hub.com/tools/video/m3u8-hls-downloader) for supported streams. Use only media you are authorized to access and save.

## Troubleshooting

- **Too many results** — Press **Clear**, then play the clip you want. The extension keeps up to 50 distinct URLs per tab and skips individual `.ts` segments.
- **No results** — The detector matches network requests with recognized file extensions. A `blob:` address or an extensionless endpoint may have no matching link.
- **A link stops playing** — A signed link can expire or require the original session. The extension does not bypass DRM or access controls.

## Permissions and privacy

The extension uses `webRequest` and site access to spot matching URLs as pages load. Tab access keeps results separate. The list lives in extension memory. **Clear** removes it, and closing the tab discards its results.

**Play** and **Download** include the selected URL in the destination tool address. Treat private links and query strings as sensitive. Remove them from screenshots and bug reports.

## Test from source

Clone the repository, open `chrome://extensions` in Chrome and enable **Developer mode**. Choose **Load unpacked** and select the folder containing `manifest.json`. Play a test video and check that the detected link appears in the popup.

## Project Structure

```text
M3U8-MP4-Video-Link-Detector-Extension/
├── assets/
│   └── chrome-store/
├── background.js
├── icon.png
├── manifest.json
├── popup.html
├── popup.js
└── README.md
```

[Store artwork](./assets/chrome-store) includes the screenshot and promotional tile. The screenshot uses sample data.

## Support the extension

If this extension saves you time, a star on GitHub or a review in your browser’s store helps others find it.

**[☕ Buy me a coffee](https://buymeacoffee.com/coders_hub)** · [Report an issue](https://github.com/jmimohsin/M3U8-MP4-Video-Link-Detector-Extension/issues) · [Support Coders Hub](https://coders-hub.com/support)

---

Built with ❤️ by [Coders Hub](https://coders-hub.com/)
