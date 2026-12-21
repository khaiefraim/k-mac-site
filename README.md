# Khai Efraim | Mac (Vercel build)

Situs statis (`public/`), tanpa build. Pesan dari app Mail dan Messages dikirim ke email lewat **Web3Forms** (paket gratis: 250 pesan per bulan, harus dikirim dari browser).

## Setup

1. Buka https://web3forms.com, buat Access Key dengan email penerima.
2. Key sudah terpasang di `public/index.html` (`window.WEB3FORMS_KEY`). Ganti di situ kalau key berubah.
3. Deploy: push ke GitHub lalu import di vercel.com, atau jalankan `npx vercel --prod` di folder ini.
4. Kirim pesan tes, cek inbox dan folder spam.

Field yang dikirim: `subject`, `from_name`, `name`, `topic`, `channel`, `message` (`botcheck` hanya kalau honeypot terisi).

## Notes

- A harmless "Minified React error #418" shows in the browser console. It comes from rendering in the browser instead of hydrating server HTML, and the page recovers on its own.
- This folder is compiled output. To change the app itself you still need the original TanStack Start source project.

## Later edits (made directly in the compiled files)

- **Desktop view only.** Phones and computers both get the MacBook page; there is no mobile/desktop picker.
- **Photo Booth** uses `public/img/photobooth-me.jpg` everywhere (live view, Effects grid, captures and the Photos app), flipped so it is not mirrored. The old `photobooth-khai.jpg` was removed.
- **Lock screen:** the name was white (now black, see the last section), and the "?" circle next to "Click to open" has a liquid glass effect (CSS at the end of `assets/index-*.css`).
- Asset filenames got new hashes so browsers do not serve the old files from the one-year `immutable` cache.

## More edits (made directly in the compiled files)

- **Dock:** added **Maps** and **Weather** (icons in `public/img/icons/maps.png` and `weather.png`) and a new **Trash** icon (`public/img/icons/trash.png`, cut out of the supplied photo with a transparent background).
  - **Maps** shows an OpenStreetMap embed. Favorites are Caltech, NUS and Apple Park; the search box uses Nominatim.
  - **Weather** uses Open-Meteo (no API key). Saved cities are Pasadena, Singapore and Cupertino; the search box adds more, and the toolbar button switches °C/°F.
  - Both run in the visitor's browser, so they need an internet connection.
- **Photo Booth:** a **Change Photo** button next to Effects. Choose any photo already on the site, upload one from the device, or switch on the real camera (the browser asks permission; nothing is uploaded). Captures keep the picture that was on screen and show up in Photos → Photo Booth.
- **Draggable windows:** windows already dragged by their title bar with a mouse, but touch screens cancelled the drag. The CSS at the end of `assets/index-*.css` now sets `touch-action` on the title bar so phones and tablets can drag too.
- Asset filenames got new hashes again (`routes-*.js`, `index-*.js`, `index-*.css`); `index.html` points at them.

## Wallpapers, lock screen name and Photo Booth icon (made directly in the compiled files)

- **Wallpapers swapped.** Lock screen = `img/wallpaper-eyes.png`, home screen = `img/wallpaper-lego.jpg` (the `st={lock,home}` object in `assets/routes-*.js`). The CSS that positions each wallpaper was swapped with them (end of `assets/index-*.css`), so each picture looks the way it did before, just on the other screen.
- **Lock screen name** ("Khai Efraim") is black with no text shadow, because the lock screen is now the white Baymax-eyes wallpaper.
- **Photo Booth dock icon** is now `img/icons/photobooth.png` (the supplied picture with its white background removed). It is not clipped to a rounded square like the other icons, so the camera lens overhangs the corner as in the original artwork (`.app-icon-free` in the CSS).
- Asset filenames got new hashes again (`routes-*.js`, `index-*.js`, `index-*.css`); `index.html` points at them.

## Photo Booth cleanup and new app icons (made directly in the compiled files)

- **Change Photo removed.** The button, its picture/upload/camera menu and the code behind them are gone from `assets/routes-*.js`. Photo Booth is back to using `img/photobooth-me.jpg` for the live view, the Effects grid and captures. The "Change Photo" bullet under "More edits" above no longer applies.
- **New app icons** (256 px, cropped to the icon body so the dock's rounded corners stay clean): Photos, Safari, Messages, Mail, Music and Notes replaced in `public/img/icons/`. **Finder** now uses `img/icons/finder.png` instead of the drawn SVG.
- Calendar, Maps, Weather, Photo Booth and Trash were not part of the new set, so they keep their old icons.
- Bundles got new names again (`routes-Ilcu1t2R.js`, `index-fp2giX92.js`); `index.html` points at them.

## Wi-Fi icon, iOS emoji and no em dashes (made directly in the compiled files)

- **Wi-Fi icon redrawn.** The menu bar icon (component `kt` in `assets/routes-*.js`) is now two evenly spaced round-capped arcs and a rounded wedge, instead of the uneven hand-drawn shapes. Same size and colours as before.
- **iOS (Apple) emoji everywhere.** At the top of `assets/routes-*.js`, `__iosEmoji` wraps the app's React element factory. Any emoji in the text of a normal HTML element becomes an Apple emoji image, so it looks the same on Windows, Android and Linux as on an iPhone. This covers Mail, Messages (including emoji that visitors type), Notes, Calendar, Weather and the documents.
  - Images come from jsDelivr: `https://cdn.jsdelivr.net/npm/emoji-datasource-apple@16.0.0/img/apple/64/`. The file name is tried with `-fe0f` first (for example `2600-fe0f.png`), then without it. If both fail, the plain emoji character is shown instead.
  - To host the images yourself, put the PNGs in `public/img/emoji/` and change `__EMO_CDN` to `/img/emoji/`. The files the site uses are `1f393`, `1f44b`, `1f37f`, `1f4e8`, `1f604`, `1f64f`, `1f647-1f3fb`, `270c-1f3fb`, `1f319`, `26c5` and, for the weather, `2600`, `2601`, `2744`, `26c8`, `1f321`, `1f324`, `1f326`, `1f327`, `1f328`, `1f32b` (each with and without `-fe0f`).
  - The emoji artwork belongs to Apple. It is fine for a personal portfolio, but keep that in mind if the site ever becomes commercial.
  - `☑︎`, `☐` and `♪` are text symbols, not emoji, so they stay as they were. Emoji inside attributes and text boxes stay plain characters.
  - CSS for the images is at the end of `assets/index-*.css` (`img.ios-emoji`). `index.html` also preconnects to jsDelivr.
- **No em dashes.** Every em dash was replaced with a comma, colon or full stop depending on the sentence. Other changes: the page title is now `Khai Efraim | Mac`, the file is `Resume - Khai Efraim.docx`, and the empty "modified" cell for folders shows `--`. En dashes in number ranges (the school years on the resume) were left alone.
- Asset filenames got new hashes again (`routes-xRzcqxj5.js`, `index-hjos3yhP.js`, `index-GunrIgrG.css`); `index.html` points at them.

## Welcome page and iMessage redesign (made directly in the compiled files)

- **New first page.** The site now opens on a welcome page before the MacBook: a Mail icon, "Hello, welcome! 👋", the line "Once you're inside, kindly open the Mail app to learn how to explore this site." and an **Enter** button (a click, tap or the Enter key). It fades out and reveals the MacBook lock screen. It shows on every visit. The code is `__Welcome` and `On` at the end of `assets/routes-*.js`; the styles are `.welcome*` at the end of `assets/index-*.css`. The MacBook is already loaded underneath but cannot be reached (it is `inert`) until the page is dismissed. To change the wording, edit the text in `__Welcome`.
- **Messages looks like iMessage.** The window is a little larger (820 x 580) and has:
  - a sidebar with a working Search box, a pinned chat tile (Khai) and a conversation row with the time of the last message;
  - a header chip (avatar and name) with a compose button that focuses the text box;
  - bubbles that are grouped when they come from the same sender, a "Today 6:55 PM" stamp, a "Delivered" receipt under your latest message and a "Not Delivered · Tap to retry" state;
  - a rounded composer that grows while you type, with an emoji picker (the 😊 button) and a Send arrow.
- **Nothing about sending changed.** Messages now go to Web3Forms (see Setup), the anonymous / "Use my name" toggle works as before, and the auto-reply is the same. The visitor's name is still required when "Use my name" is on.
- Shared window component `Nt` got an optional `winClass` prop (Messages passes `win-imsg`) so the new CSS only affects this window. All Messages styles are `.imsg-*` and `.win-imsg *` at the end of the CSS file.
- Bundles got new names again (`routes-Qm7dXk2R.js`, `index-Bw4nZc8T.js`, `index-Jf6sPa3Y.css`); `index.html` points at them.

## Finn on the welcome page, new iMessage photo and no wave emoji (made directly in the compiled files)

- **Welcome page icon.** The Mail app icon is replaced by Finn the Human (`public/img/finn.png`, the supplied picture cropped to the figure with its transparent background). It is shown without a rounded square, 132 px tall, with a soft shadow and the same floating animation (`.welcome-finn` at the end of `assets/index-*.css`, the `<img>` is in `__Welcome` in `assets/routes-*.js`). The line under the title still says to open the **Mail** app, because that points at the Mail app in the dock.
- **iMessage profile picture.** The Messages window now uses `public/img/imessage-pfp.jpg` (the supplied photo, 512 x 512) for the pinned chat tile, the conversation row and the header chip. The other places that show Khai's picture (Mail, the About window, the lock screen) still use `img/profile-avatar.jpg`.
- **No 👋.** Removed from the welcome title ("Hello, welcome!"), from the first iMessage bubble ("hey! it's Khai") and from the Notes note title ("Say hi"). This replaces the wording of the welcome bullet under "Welcome page and iMessage redesign" above.
- Bundles got new names again (`routes-Hf3Lw8Zt.js`, `index-Vd6Rq1Nk.js`, `index-Ws4Pj9Ey.css`); `index.html` points at them.
