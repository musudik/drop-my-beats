# DropMyBeats

Live song requests for DJ events. Guests scan a QR code, type their name (no sign-up), search for a song, and request it. They can also like other guests' requests and tip to boost a song. The DJ sees a ranked queue on a laptop or phone that updates live.

## Run it (Windows, macOS, Linux)

Requires **Node.js 18+** (https://nodejs.org).

```bash
cd DropMyBeatV2
npm install
npm start
```

Open **http://localhost:3000** and click **Host an event**. The console prints the address phones should use, e.g. `http://192.168.1.20:3000`.

* Phones must be on the **same Wi-Fi** as the computer running the app. If Windows asks, allow Node.js through the firewall on Private networks.
* `npm run mock` runs with built-in demo songs (no internet needed for search).
* The port can be changed with `PORT=8080`. Data is saved to `data/events.json`.

## Pages

| URL | Who | What |
|---|---|---|
| `/` | Everyone | Join with an event code, or host a new event |
| `/e/CODE` | Guests | Enter a name, search and request songs, like, tip/boost, see Now Playing |
| `/dj/CODE` | Admin / Manager | Live ranked queue, Play now / Played / Pin / Defuse / Remove, QR code, announcements, settings |
| `/screen/CODE` | Projector / TV | Big QR code, event code, Now Playing and the next 8 songs |

## Roles

* **Participant**: no login, just a name. A random ID kept on the phone stops duplicate likes.
* **Admin**: whoever creates the event. Their browser keeps a secret admin key. Use **Copy admin link** to open the console on another device. Only the admin can change settings.
* **Manager**: the admin sets a Manager PIN (4–8 digits). Managers open `/dj/CODE`, enter the PIN, and can run the queue but cannot change settings. Changing or clearing the PIN signs managers out.

## Features

* **Song search** uses the iTunes Search API (India store) and falls back to Deezer. Neither needs an API key. Results show the exact title, artist, album, year, length and a 30-second preview. If a song isn't found, guests can type it in by hand.
* **Duplicates and +1**: search marks songs already in the queue ("#3 in the queue, 12 +1s") with a one-tap **+1** button. Picking a song that's already requested opens a pop-up offering a +1 instead. Title variants count as the same song, e.g. "Kesariya (From "Brahmastra")" and "Kesariya", or "feat." versions.
* **Played songs**: everyone sees the Played list. Search shows "Played 20 min ago", and the DJ can block repeats for X minutes (60 by default; 0 allows them). The DJ console flags waiting songs that were already played.
* **Look and motion**: Now Playing is a spinning record with the album art as its label and a progress ring. The page background takes the colour of the cover. Up next is a swipeable card carousel, rows glide when their rank changes, and +1s burst. A glass dock holds the request button. The big screen shows a wheel of covers, a turntable with tonearm, and the QR code. All motion respects the phone's "reduce motion" setting.
* **Ranking**: likes ×10, tips ×15 per boost step (the smallest quick-pick amount, or e.g. ₹100 / €5 if none are set), plus an urgency boost in the last 5 minutes of a TimeBomb. Pinned songs stay on top.
* **TimeBomb** 💣: each request counts down (30 minutes by default). If it isn't played in time, it explodes and drops off the queue. A tip, a DJ pin or defuse, or reaching the like threshold (10 by default) defuses it. Exploded songs can be restored from the **Removed** tab.
* **Event logo, poster & DJ logo**: the admin uploads the event logo and poster when creating the event, or later in *Event settings*. The **DJ logo** (the DJ's own brand) appears in a "Your DJ tonight" strip on the guest page, beside the DJ's name on the big screen, and on the event info page. The logo appears in the guest header, the DJ console and the big screen. The poster appears as a tappable banner for guests, alternates with the queue on the big screen every 15 seconds, and is the preview image when the event link is shared on WhatsApp. Images are resized in the browser before upload and stored in `data/uploads/`.
* **Event info page** (`/e/CODE/info`): the admin fills it in the DJ console under *Event info*. It has four sections, each taking typed text and up to 8 photos:
  * **Details**: when, venue address (opens Google Maps), dress code, contacts. Links and phone numbers become tappable.
  * **Schedule**: time slots and/or a schedule JPG. While the event is on, the current slot is marked "Now".
  * **Food menu**: dishes with prices and Veg / Non-veg / Vegan / Drink marks, and/or a menu photo.
  * **Parking**: location (an address or a pasted Google Maps link), directions text, and/or a parking map photo.
  Every address gets **Get directions** (Apple Maps on iPhone, Google Maps on Android), **Google Maps** and **Apple Maps** buttons, and **Copy address**.
  Guests open it from the ⓘ button or the quick chips under Now Playing. Photos open full screen for zooming.
* **Tips**: the admin picks the **currency** from a dropdown (INR, USD, EUR, GBP, AED and more). Guests type any amount they like. The admin can optionally add one-tap quick-pick amounts. With INR, the admin can add a **UPI ID**, and the tip button then opens the guest's UPI app (GPay, PhonePe, Paytm…) with the amount filled in. Tips are recorded as *pledged*. The DJ taps a tip to mark it as received. The app does not verify payments itself.
* **Controls**: pause or open requests, a per-person limit on waiting requests, an explicit-content filter, announcements shown to everyone, and end or re-open the event.
* Guests can add the app to their home screen, since it ships a web app manifest.

## Using requests in DJ Console

DJ Console (github.com/musudik/DJ-Console) can show this event's live queue as a **Requests** crate: Settings → DropMyBeats,
enter this server's address and the event code, plus the admin key or manager PIN if the console should mark songs as playing.
The `/api/events/...` routes send CORS headers so the console can call them from its own domain. Auth is the `x-dmb-key`
header, never cookies.

## Deploy to Vercel

The app runs on Vercel with two differences from running it locally:

* **Storage**: Vercel's disk is read-only, so events, logos and posters are kept in **Upstash Redis** (free tier: 500K commands/month, 256 MB).
* **Live updates**: Vercel can't hold WebSocket connections, so phones check for changes every 2.5–3 seconds. The shared queue is served from Vercel's CDN cache, so hundreds of guests polling cost almost nothing.

Steps:

1. Push this repo to GitHub, including `vercel.json`, `lib/` and `public/js/live.js`.
2. On vercel.com, go to **Add New → Project** and import the repo.
   * **Framework Preset**: Express (`vercel.json` sets this; if the dashboard shows "Other", change it to Express).
   * Leave Root Directory, Build Command and Output Directory empty or at their defaults.
3. Click **Deploy**. The first deploy works, but creating an event will say storage isn't set up yet.
4. In the project, open **Storage → Create Database → Upstash for Redis** (Marketplace), pick the free plan and a region near your guests (e.g. Mumbai `ap-south-1`), then **Connect** it to the project for all environments. This adds `KV_REST_API_URL` and `KV_REST_API_TOKEN`.
5. Go to **Deployments → ⋯ → Redeploy** so the new variables are picked up.
6. Optional: add your domain under **Settings → Domains**. QR codes use whatever address the DJ console is opened on. Set `PUBLIC_URL=https://your-domain` in **Settings → Environment Variables** to always use one fixed address.
7. Optional: to let guests find songs that are only on YouTube, add `YOUTUBE_API_KEY` (a YouTube Data API v3 key from console.cloud.google.com) under **Settings → Environment Variables** and redeploy. When running locally next to DJ Console's backend, `YT_SEARCH_URL=http://127.0.0.1:8080/api` does the same without a key.

Check it works: open `https://your-app.vercel.app/api/config`. It should show `{"realtime":"poll","storage":"redis"}`.

Data in Redis expires 60 days after an event's last change.

## Hosting on Render / Railway / a VPS (alternative)

Any host that runs a long-lived Node server gets instant Socket.IO updates and stores data in `data/`. Use `npm install` / `npm start` and attach a persistent disk with `DATA_FILE=/your/disk/events.json`. You can also set the Upstash variables to use Redis there.

## Project layout

```
server.js            Entry point: starts the local server with Socket.IO; on Vercel exports the Express app
lib/core.js          Event logic: requests, likes, tips, TimeBomb, roles, settings
lib/store.js         Storage: data/events.json locally, Upstash Redis when its variables are set
lib/app.js           HTTP routes (pages, API, uploads, search, QR codes)
vercel.json          Tells Vercel this is an Express app
public/index.html    Landing (join / host)
public/event.html    Guest view          → public/js/event.js
public/dj.html       DJ / admin console  → public/js/dj.js
public/screen.html   Projector view
public/js/live.js    Live connection (Socket.IO locally, polling on Vercel)
public/js/common.js  Shared helpers
public/css/app.css   Styles (mobile-first, brand orange #F68712 on black)
public/img/          Logo (PNG + animated GIF) and app icons
```
