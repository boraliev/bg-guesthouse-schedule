# Guest House Schedule

A simple, single-file web app for managing guest house room reservations.
Designed for an elderly user: large buttons, high contrast, on-screen
keyboard, numeric dial pad, and Bulgarian voice input.

**Live app:** your-username.github.io/guesthouse-schedule (once published)

## Features

- Rooms grouped by floors (add, rename, move, delete)
- Month calendar per room (green = free, red = occupied)
- Reservations with guest name, phone, check-in, check-out,
  price per day (€), deposit (€), and notes
- Automatic total (`price × nights`) and remaining balance
- On-screen keyboard (Cyrillic, Latin, numbers)
- Dial pad for the phone, price, and deposit fields
- Voice booking in Bulgarian (`bg-BG`) via the Web Speech API
- Permanent storage in the browser's IndexedDB (persists across reloads)
- Automatic hourly archives kept for 7 days
- Export / import of all data as a JSON file
- Responsive layout: phone, tablet, laptop
- Interface language: Bulgarian

## Requirements

- A modern browser (Chrome, Edge, Firefox, Safari)
- Served over **HTTPS** (required for microphone access and
  persistent storage)
- **Voice input:** works in Chrome and Edge on desktop and Android.
  Firefox for Android does not support the Web Speech API — use the
  manual form there.

## Installation

### Option A — Open locally
Download `index.html` and open it in a browser. Most features work,
but voice input and persistent storage need HTTPS.

### Option B — Publish on GitHub Pages
1. Push `index.html` to a public repository.
2. Settings → Pages → Source: `main` branch, `/` folder.
3. The site is served at `https://your-username.github.io/<repo>/`.

### Option C — Deploy with password protection
Connect a private GitHub repository to Netlify or Cloudflare Pages.
Both support access control on free tiers.

## Usage

1. Open the **Стаи** (Rooms) tab to create floors and rooms.
2. Open the **Календар** (Calendar) tab, pick a room, tap a day.
3. Click **＋ Добави резервация** or **Добави тук** to add a booking.
4. Fill in the form — use the **⌨ Клавиатура** and **📞 Набиране**
   buttons if typing on the phone keyboard is hard.
5. Click **Запази резервацията** to save.
6. Data is saved automatically in the browser. Use **Експорт на архив**
   to keep an off-device backup.

## Data storage

All data (floors, rooms, reservations, archives) is stored in IndexedDB
under the database name `guesthouseDB`. Nothing is sent to any server.
Clearing the browser's site data will erase everything — export regularly.

## Tech stack

- Plain HTML, CSS, and JavaScript — no build step, no dependencies
- IndexedDB for storage
- Web Speech API for voice input and speech synthesis

## License

MIT — see [LICENSE](LICENSE).
