# yosi break. Alpha

Android alpha APKs are available in [Releases](https://github.com/volve1337/yosi-break-alpha/releases). This repository contains release artifacts, update metadata and the watch party invitation page.

Playback and picture-in-picture alpha. Fixed false source stops caused by strict bitrate budgets, stale browser speed estimates, missing HLS resolution metadata, and downshifts below the lowest available rendition. Prefer 360p/480p startup and up to 720p on phones, with the lightest screen-sized fallback when needed (never above 1080p on mobile). Larger bounded buffers preserve adaptive streaming without speculative proxy downloads. Watch party no longer propagates source-switch pauses or repeatedly seeks buffering guests into unbuffered media; explicit host pause/seek remains synchronized. Added native Android 8+ picture-in-picture: use the PiP button or press Home during playback; closing PiP stops hidden playback. Themes and preferences are preserved. Catalog key included with owner approval. Same signing certificate as previous alpha APKs. Physical-phone testing requested.

The app was created by volve and adapts Vyla Frontend and Player under CC BY-NC 4.0. Movie metadata and artwork are from TMDB; this app is not endorsed by TMDB. See the in-app credits for attribution.
