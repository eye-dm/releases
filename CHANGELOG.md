# Changelog

What changed in each version of eye-dm, newest first. eye-dm updates itself: it offers each new version when it starts and every few hours.

## Next release

## v0.1.45 (2027-01-01)

- **Videos from public Telegram channels:** paste a post link (like t.me/channel/123) into Add URL, or right-click it and choose Download video with eye-dm, to pick a quality and download it. Private chats, invite links and posts without a video get a clear message instead.
- **Telegram downloads stay in the browser:** the extension no longer takes downloads from Telegram (web.telegram.org, t.me and its other addresses). Those files only exist inside Telegram's own page, so eye-dm could never fetch them.
- **Sites that don't describe their video now offer Best available:** the quality picker used to say there was nothing to download when a site listed a file without its resolution.

## v0.1.44 (2026-12-31)

- **Faster category in Download File Info:** the category and folder (Compressed, Video, ...) are picked from the address right away instead of after the server answers. Start Download no longer waits either, and the server names the file when it was started before answering.

## v0.1.43 (2026-12-27)

- **A download never starts over from 0 on its own:** resuming used to throw away what was already downloaded when a link had expired (the server sent a web page), when the server wouldn't continue right then (busy, or limiting downloads, as Pixeldrain does), when it reported another size, or when its file date or tag changed although the file was the same. Now a same-size file continues, with the bytes checked where pieces meet, and in every other case the downloaded part is kept and eye-dm asks: Refresh Download Address (opens the page it came from), Start Over, or Later.
- **The final check no longer deletes a finished-but-mismatched download:** if the pieces don't match at the end, the data is kept and eye-dm asks what to do, instead of deleting it all.
- **Changing an unfinished download's folder keeps its progress:** the part already downloaded moves along instead of the download starting over.
- **Pausing asks first when the server can't resume:** for those servers, resuming means starting over, so eye-dm says so before pausing.

## v0.1.42 (2026-12-24)

- **Error reports (optional, off by default):** turn on "Send error reports to help fix bugs" in Options > General and eye-dm sends the error when a download fails because of eye-dm, or when it crashes, with the eye-dm version, system and processor type. Web addresses, file and folder names are removed first, and no IP address or location is kept. "Show Reports Waiting to Be Sent" shows exactly what would go.

## v0.1.41 (2026-12-24)

- **Downloads to another drive:** if copying the finished file to an external or network drive fails partway (disk full, drive unplugged), no cut-short file is left under the real name any more. The download stays resumable and the next try saves under the right name.
- **Video cleanup:** deleting an unfinished video also removes the finished video part waiting in eye-dm's Temp folder (often hundreds of MB), and no longer touches the files of another video whose title starts the same way.
- **Streams:** an HLS or DASH video piece that comes back as a web page (an expired link) now fails the download instead of being saved as part of the video.

## v0.1.40 (2026-12-23)

- **Seedr and other on-the-fly zips:** resuming no longer throws the download away with "the file changed on the server". These sites write the current time into a few bytes of the zip on every request; eye-dm now tells that apart from a real new version of the file, which is still refused.

## v0.1.39 (2026-12-23)

- **Mac:** deleting downloads no longer asks for your login keychain password over and over. The browser cookies eye-dm keeps for each download now live in its own data folder, readable only by you, instead of the Keychain (which asked again after every update).

## v0.1.38 (2026-12-23)

- **Pause works everywhere:** Pause now holds a queued download that was waiting to retry (it used to start again by itself), and pausing while a slow server is still answering takes effect right away instead of after up to 30 seconds.

## v0.1.37 (2026-12-21)

- **Turn off when done:** a download's progress window has "Turn off the computer (Mac) when done". It waits for the last ticked download to complete, with a 30-second warning you can cancel.
- **Fewer Mac prompts:** deleting a file no longer asks to control Finder. Options › General shows whether Full Disk Access is on and opens the right System Settings page, so macOS stops asking about each folder and drive.
- **More reliable starts:** a connection dropped right as a download starts is retried instead of failing the download.

## v0.1.36 (2026-12-21)

- **Mac:** the "eye-dm" label from the menu bar icon no longer stays stuck on screen.

## v0.1.35 (2026-12-20)

- **Hash checks:** paste the SHA-256 or MD5 a site lists (in the File Info window or a download's Properties) and eye-dm checks the finished file, showing Verified or Damaged in the list. Servers that send a hash of the file get checked automatically. Properties also has Copy SHA-256 for comparing by hand.

## v0.1.34 (2026-12-20)

- **No mixed files:** whenever a download continues (after a pause, a crash, an update or Refresh Download Address), eye-dm first re-downloads a few KB it already has and compares them. Before it calls a file complete, it also checks with the server every place where pieces from different connections meet. If anything differs, it never saves a mixed file: a wrong new link is refused and your partial download is kept, and a file that changed on the server is downloaded again from the start.
- **Refresh Download Address:** a new link for the same file from another server now continues the download instead of starting over.

## v0.1.33 (2026-12-20)

- **Refresh Download Address:** choosing Refresh for another download while the window is open now switches the window to that download. Before, the link you clicked could go to the first one.

## v0.1.32 (2026-12-20)

- **Refresh Download Address:** now opens the page the file came from in your browser, like IDM. Click the download link there and eye-dm continues where it stopped. An Open Download Page button reopens it if you closed the tab.

## v0.1.31 (2026-12-14)

- **Expired links:** when a server sends a web page (an error or sign-in page) instead of the file, eye-dm now stops with a clear message instead of saving that page as your file and marking it complete. Use Refresh Download Address to give it a working link.
- **Options:** setting Retries to 0 now keeps 0 (it used to save 5).
- **Saved cookies:** a long cookie that the system's password store only partly accepts is no longer kept cut short.
- **Browser extension:** it no longer slowly gathers memory from remembered link clicks.

## v0.1.30 (2026-12-14)

- **Windows:** sites using Let's Encrypt's short-lived certificates (some file hosts) failed with "SSL peer certificate or SSH remote key was not OK". They now download. A certificate that has actually been revoked is still refused.
- **Browser extension:** if you took longer than 30 seconds to decide in the File Info window, Chrome, Edge and Brave could finish the download themselves too, so you got it twice. The browser now waits for your answer.

## v0.1.29 (2026-12-12)

- **Updates:** downloads that were running when eye-dm updated itself now continue after the restart, and so do running queues. Downloads cut off by a crash continue too.
- **Browser hand-off:** leaving the File Info window open for 10 minutes no longer risks losing the download or getting it twice; the browser keeps it.
- **Browser extension:** a failed update of the extension's files can no longer leave it broken. Two browsers starting at once both show as connected. The video count on the toolbar no longer misses streams.

## v0.1.28 (2026-12-12)

- **Big lists:** selecting downloads is instant with thousands in the list (it took over half a second per click with 5,000).
- **Windows:** clicking a menu item twice quickly no longer tries to open the same window twice.
- **Downloads:** a file that changes on the server partway through now stops with a clear message instead of mixing old and new parts.
- **Speed limit:** low limits now hold (they used to bottom out near 128 KB/s).
- **Settings:** Options, Scheduler and Site Grabber show an error and keep your changes if saving fails.
- **Private windows:** downloads from private windows and Firefox containers use that window's sign-in, not your normal one.
- Category names containing "/" work, and saving to the root of a drive (C:\) works.

## v0.1.27 (2026-12-12)

- **Tidier folders:** unfinished downloads now live in eye-dm's own Temp folder, so your download folders only show finished files. Downloads started earlier finish where they are.
- **Windows:** files named like CON or NUL, or with ":" or a trailing dot, are renamed to something Windows accepts.
- **Queues:** schedules stay right across daylight-saving changes; sync queues no longer download the same video again and again.
- **Video:** stopping a video download also stops its converter; a broken video-downloader update is rejected and the working one kept.
- Fewer double adds from double-clicks, and Delete or Enter no longer act on the list behind an open dialog.

## v0.1.26 (2026-12-12)

- **Your list is safer:** saving the download list can no longer corrupt it (which could empty the list on the next start).
- **Failing links** stop after their retries instead of retrying forever.
- **Same file names:** two downloads with the same name no longer share or delete each other's partial data.
- **Windows:** long cookies (common on file hosts) are stored properly, so sign-in-only downloads keep working.
- **Browser hand-off:** the browser holds its own download until eye-dm (or you, in File Info) decides, so nothing is lost.

## v0.1.25 (2026-12-12)

- **Windows:** windows no longer open blank (white).
- A hidden sidebar can be shown again from the toolbar.
