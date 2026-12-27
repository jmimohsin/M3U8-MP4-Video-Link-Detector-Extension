# M3U8 & MP4 Video Link Detector

Find HLS (M3U8), DASH and direct video links as videos play. Copy a detected link or open it in Coders Hub's free video player or HLS downloader.

## Detect and open

Play a video on a page, then open the extension popup to view detected streams for the active tab. Choose **Play**, **Download**, or **Copy** for any detected URL.

## Permissions

- `webRequest` — listens for video manifest and file requests (`.m3u8`, `.mpd`, `.mp4`, `.webm`, `.mov`, `.m4v`) as media plays in a tab.
- `tabs` — opens the selected video URL in Coders Hub's player or HLS downloader.
- `activeTab` — identifies the active tab when the popup opens.
- `host_permissions` (`<all_urls>`) — required so `webRequest` can observe video stream URLs served from arbitrary third-party video CDNs while a video plays.

## Data and limits

Individual `.ts` segments are ignored. Up to 50 unique links are kept per tab in memory and cleared when the tab navigates, closes, or when **Clear** is clicked. Browser suspension of the extension worker can also clear this temporary list; play the video again to detect links. No storage permission is requested.

Detection does not bypass DRM, sign-in, expiring links or a website's download restrictions. Use only media you have permission to access. The extension does not upload detected links automatically; **Play** or **Download** opens the selected link in a Coders Hub tool.
