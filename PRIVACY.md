# Privacy policy — Void Motion

Void Motion is a free, open-source video and motion-graphics editor for Android. It is a fork of
[AbsentMotion](https://github.com/Comett1225/AbsentMotion); this policy describes Void Motion itself,
including the places where it still downloads from upstream AbsentMotion hosting (listed explicitly
below — Void Motion does not yet mirror those files on its own hosting).

Void Motion does not collect, store or share personal data. There is no account, no advertising, no
analytics, no tracking and no crash upload. Nothing phones home at startup: there is no update check
(the upstream update check is disabled in Void Motion, and the app cannot install updates itself).

## Your projects and media

Projects, imported pictures, videos and audio, and everything you export stay on your device. The
photo, video and audio permissions let the app show your library and use the files you pick, on the
device. Nothing is uploaded.

The camera and microphone permissions are used only by the in-app camera, while it is open, to take
the photos and videos you add to a project, and the camera to scan the pairing code in Send between
devices / Edit from phone. Recordings are saved on the device.

Backups you make in the app are written to `Documents/VoidMotion` on the device and stay there,
unless you upload one to your own WebDAV server (below). Android's own cloud/device-transfer backup
may copy your projects and presets, but it is configured to exclude paired-device keys
(`live-link-peers.json`), all app settings/preferences, custom-tool data, the video-downloader
add-on, downloaded models/fonts and crash logs.

While an export runs, the app shows its progress in a notification, so the export can continue when
you switch to another app. On Android 13 and newer it asks for the notification permission at the
first export; exports work the same if you say no.

If the app closes unexpectedly, it keeps a crash log in its own storage on the device: when it
happened, the reason in one sentence, the app and Android versions, the phone model, what you were
doing and the technical error, with file paths, media addresses and email addresses redacted. Only
the last 20 are kept, they are not included in phone backups and they are never sent anywhere. The
report sheet copies the details to your clipboard only if you tap Copy.

## When the app uses the internet

Every network flow is started by you, or by a feature you switched on. As with any web request, the
server you connect to sees your IP address.

- **AI models, community items and open fonts — upstream AbsentMotion hosting on GitHub.** The first
  time you use an AI feature (AI Enhance, AI Smooth, Reduce Noise, Split Voice and Music, Split into
  layers, Depth Map, background removal, Remove Object), the app tells you the size of the model it
  needs and downloads it from the upstream AbsentMotion GitHub repository
  (`github.com/Comett1225/AbsentMotion`, served via `raw.githubusercontent.com` /
  release-asset hosts). Model files are pinned by SHA-256 checksum, so upstream cannot silently swap
  a model your copy will accept, but upstream does control whether those files stay available.
  The same upstream hosting serves the Community list of shared presets, bundles, effect packs and
  tools and their pictures when you open Community, an item when you tap Add, and the **Open fonts**
  list and its font files. If you have added community effect packs, the app checks
  `raw.githubusercontent.com` at most once a day for changes to those packs. Nothing is uploaded.
  The AI work itself runs on the device.
- **Auto captions.** The first time you generate captions, the app tells you the size of the speech
  model (about 264 MB, or about 874 MB for Higher precision) and downloads it from Hugging Face
  (`huggingface.co`), pinned to a fixed revision and SHA-256 checksum. Speech recognition itself
  runs on the device.
- **Google Fonts.** When you pick a downloadable font, the app downloads it from Google Fonts
  (`fonts.googleapis.com`, `fonts.gstatic.com`). Searching fonts loads the list of Google Fonts
  families from `fonts.google.com` (kept for 7 days); the search runs on the device and nothing you
  type is sent.
- **DaFont.** If you search DaFont in the app, your search words are sent to `dafont.com`, and a font
  you add is downloaded from there (`dl.dafont.com`). DaFont's own terms apply to that use.
- **Custom tools.** A custom tool you add runs its own JavaScript/WebAssembly code inside the app. It
  can only use the internet if it lists the addresses it connects to, and the app shows those
  addresses before you add the tool; connections are limited to the declared hosts over HTTPS. If a
  tool brings its own AI model, the app shows the model's name, size, host and licence and asks
  before downloading it once from that host; the model runs on the device. Tools must carry a valid
  signature from the trusted tool-signing key before they can be added — that key is currently the
  upstream AbsentMotion tool key, not a Void Motion key, and the app says so where it shows the
  signature. A signed tool can still do what its declared permissions allow, so only add tools you
  trust.
- **Video Downloader (downloaded code).** Only if you use Tools > Video Downloader and agree to get
  the add-on: the app downloads Python from `python.org` (pinned SHA-256) and yt-dlp from GitHub
  (`github.com/yt-dlp/yt-dlp`, verified against its published SHA2-256SUMS), then runs that
  downloaded code on your device to fetch links you paste. While the add-on is installed, it asks
  GitHub at most once a day whether there is a newer yt-dlp and downloads it if there is. When you
  paste a link, the add-on contacts that website (for example YouTube, Instagram or TikTok) to read
  the video's details and download the parts you choose, the same as a web browser would; the files
  are saved on the device. Only download what you have the right to use; the sites' own terms apply.
- **Links you give the app.** When you paste a link to a project, picture or video, or use Import
  project from link, the app downloads that file from the address you gave, following redirects over
  HTTPS. Addresses on your local network (private, loopback, link-local, `localhost`, `.local`) are
  refused, for the address you paste and for every redirect. A public name that resolves to a local
  address cannot be fully pinned down, so only paste links you trust. Alight Motion share links
  (`alight.link`, `alight.page.link`, `alightcreative.com/am/share/…`) are resolved to the shared
  project file on Alight's storage (`firebasestorage.googleapis.com`) and downloaded from there.
- **Backup to your own server (WebDAV).** Only if you enter the address of a WebDAV server and tap
  Upload, the app sends that backup to your server. A user name or password is only ever sent over
  an `https://` address; a plain `http://` address (no credentials) sends the backup unencrypted,
  and the app warns about that before you upload. The password is not stored.
- **Send between devices / Edit from phone (local network only).** These connect two of your devices
  directly over your own Wi-Fi, only while the feature screen/session is open; nothing goes through
  the internet. The connection is encrypted (AES-GCM with keys derived from a one-time pairing code,
  or from the long-term key created when you paired the devices). Prefer scanning the QR code over
  typing the short code. Failed pairing attempts are rate-limited. Paired-device keys stay on the
  device and are excluded from phone backups (above).

Nothing else is sent anywhere. Text to speech uses the voices already installed on your device and
works offline. There is no Discord status, no MCP/AI-assistant server and no account sign-in in
Void Motion for Android.

## Permissions, in short

Internet and local-network access (the flows above), media access (your library), camera and
microphone (in-app camera and code scanning), notifications (export/download progress), wake lock
and foreground service (finishing exports and downloads you started). Void Motion does not ask for
location, contacts, SMS, all-files access, advertising ID, or permission to install other apps.

## Children

The app is not directed at children and collects nothing from anyone.

## Changes and contact

If this policy changes, the new text appears in this file with the release that changes it.
Questions can be asked through the issues page of the repository you got Void Motion from. For the
upstream AbsentMotion project that Void Motion is based on, see
https://github.com/Comett1225/AbsentMotion — note that Void Motion is a separate fork and upstream
cannot answer for it.
