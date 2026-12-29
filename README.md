# M3U8 & MP4 Video Link Detector

See which playlists and video files a page loads as it plays. Copy a URL or open it in a Coders Hub media tool.

**Install** &nbsp; [Chrome Web Store](https://chromewebstore.google.com/detail/m3u8-mp4-video-link-detec/gklhencmhakjpenfakmopkooffnnngej) · [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/m3u8-mp4-video-link-det/kanjcilkgdlhnapnabjlegdlpnbidooc) · [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/m3u8-mp4-video-link-detector/) · [Coders Hub guide](https://coders-hub.com/extensions/video-link-detector)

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

## Installation from Source

You can also run the extension from the source code.

### Chrome, Edge, Brave, Arc or Opera

1. Clone the repository:

```bash
git clone https://github.com/jmimohsin/M3U8-MP4-Video-Link-Detector-Extension.git
```

2. Open your browser's extensions page. For Chromium-based browsers, open:

```text
chrome://extensions
```

3. Enable **Developer mode**.
4. Click **Load unpacked**.
5. Select the cloned extension directory.
6. Open a webpage containing a video.
7. Play or load the video.
8. Click the **Coders Hub** extension icon to view detected links.

### Firefox

The extension is also available through [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/m3u8-mp4-video-link-detector/).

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

The project structure may change as development continues.

## Support

If you find the extension useful, you can support the project by starring the repository, reporting issues, contributing improvements, or supporting Coders Hub.

- [GitHub Repository](https://github.com/jmimohsin/M3U8-MP4-Video-Link-Detector-Extension)
- [Support Coders Hub](https://coders-hub.com/support)
- [Coders Hub](https://coders-hub.com)

---

<p align="center">
  Built with ❤️ by <a href="https://coders-hub.com">Coders Hub</a>
</p>

## Store artwork

[Popup screenshot · 1280 × 800](assets/chrome-store/screenshot-1280x800.png) · [Promotional tile · 440 × 280](assets/chrome-store/promo-440x280.png)

The screenshot shows the extension popup rendered with sample data on an illustrative page.

[Report an issue](https://github.com/jmimohsin/M3U8-MP4-Video-Link-Detector-Extension/issues) · [Support Coders Hub](https://coders-hub.com/support)
