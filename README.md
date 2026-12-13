# Parallax Projection Studio 1.0.0

[Download Parallax.exe for Windows x64](https://github.com/djahriman/Parallax/releases/latest/download/Parallax.exe) · [Licence](LICENSE.txt) · [Third-party notices](NOTICES.txt)

Map video onto physical surfaces, adjust corners, draw projector masks and mix local files with live inputs. Parallax supports Spout, [NDI®](https://ndi.video/), HLS, camera and screen capture. NDI® is a registered trademark of Vizrt NDI AB.

## Start and activate

1. Download Parallax.exe from Releases. Review the licence terms. Open the executable on 64-bit Windows with Edge or Chrome. No Python installation is needed. This release is unsigned. Compare the SHA-256 hash with SHA256SUMS.txt before running.
2. Try the editor and projector. In demo mode the projector displays **PARALLAX · DEMO**.
3. Select **Demo · Activate**. Click [ahrimanrules@hotmail.com](mailto:ahrimanrules@hotmail.com) inside the app to start an email with your PLX1 request code, or copy the code into an email yourself. Review the message and send it privately. Do not post your code or unlock key in a public issue.
4. Paste the PLXK1 key you receive and select **Activate this PC**. The watermark disappears immediately. Verification is offline. The licence is perpetual for the Windows installation that generated the request. If you reinstall Windows, contact the seller for a replacement.

The editor runs on this PC at http://127.0.0.1:48172. Close the editor after saving. Its local helper exits about 90 seconds later.

## Before sending to a projector

1. Use an extended desktop. Switch **Blackout** on, then choose **Open output**. Allow the popup if prompted.
2. Move the output window to the projector. Double-click for fullscreen. Turn blackout off when ready. Press **B** to blank the projector while keeping the editor visible.
3. Use **Test grid** to align panels. Turn it off to restore the source. **Cursor** or **C** toggles the yellow crosshair in both windows. Move over either image to see X and Y on the 1920 × 1080 stage, measured from the top left. Turn the cursor off before the show. It draws above masks.

## Live input

Select a surface first. **Import media** accepts local files. **Live input** replaces the source on just that surface once a feed connects.

- **NDI®** — Start a video sender on the same PC or local network. Under NDI, select the source and click Receive. If the list is empty, wait a few seconds and click Refresh. Check that the sender is publishing and both devices can discover each other on the network. Parallax uses automatic discovery. Video is converted to JPEG for the editor and output. Audio and alpha are omitted. Device names can be visible on the NDI network. Parallax does not save the source name or address in projects.
- **Spout** — Start a sender on the same Windows PC, choose Refresh, select the sender and click Receive. The bridge converts frames to JPEG at up to 30 fps. It does not preserve alpha. If no sender appears, check that both applications use the same GPU.
- **Stream** — Paste a direct HTTP(S) video or HLS .m3u8 link and click Open link. HLS needs browser-compatible codecs and cross-origin access to the playlist and segments. The executable includes HLS support.
- **YouTube** — Open the link in Live input. Start playback in the new tab. Return to Parallax, click Share tab / window, then choose that tab. Fullscreen the source player to remove surrounding page content. Protected content may appear black.
- **Other players** — Open the feed in your normal player and share that window. Use this for RTSP or RTMP feeds. Avoid capturing the editor or output itself.
- **Cameras** — Select a webcam, capture card or virtual camera and click Connect. Allow access in your browser. Some device names only appear after the first permission grant.

Parallax is visual-only. Shared apps may play audio independently. Disconnect stops a live source for all panels using that feed. Pausing a live preview does not stop the sender. Saved projects include local files and masks. Live inputs reopen black and require reconnection. Undo cannot restart a closed capture.

## Black masks

Click **Masks**, then **＋ Mask**. Drag inside to move the shape or drag orange points to reshape it. Double-click near an edge to insert a vertex. Right-click a point to remove it, down to three points. Select individual masks in the list to disable, enable or delete them. **Done** hides handles and keeps enabled masks active. Masks stay fixed to the stage when media or panels move. Save the project after aligning them.

