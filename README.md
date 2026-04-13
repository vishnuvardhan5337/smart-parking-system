# Parking Management System

A small, beginner-friendly **parking management** website built with **HTML, CSS, and JavaScript**.

It lets you:
- **Book an entry slot** by selecting an available slot and entering user + vehicle details
- **Exit a vehicle** and free up the slot
- **Check slot status** and view details for booked slots

## Quick note about saving data

This project uses **`sessionStorage`** in the browser. In simple terms:
- Bookings will stay while you keep the same browser session open (and usually after refresh)
- If you close the tab/browser (or clear site data), bookings reset

## How to run it

You *can* open `index.html` directly, but running it through a local server is more reliable.

### Run with Python (recommended)

```bash
cd "/Users/annareddyvishnuvardhanreddy/Downloads/parking system"
python3 -m http.server 8000
```

Then open:
- `http://localhost:8000/index.html`

### Run with Node (alternative)

```bash
cd "/Users/annareddyvishnuvardhanreddy/Downloads/parking system"
npx serve .
```

## What’s inside this repo

```text
parking system/
  index.html            # Home page + navigation
  entry.html            # Entry booking page
  exit.html             # Exit page (free a booked slot)
  status.html           # Slot status page (available/booked + details)
  script.js             # Main logic shared by all pages
  entrystyles.css       # Entry page styles
  exitstyle.css         # Exit page styles
  statustyle.css        # Status page styles
  images/               # Images used in the UI
```

## How it works (in simple words)

- The app manages **20 parking slots**
- Each page shows the right UI by checking for specific elements on that page (entry/exit/status)
- Slot data is saved under the key **`parkingSlots`** in `sessionStorage`

## Ideas to improve it (optional)

- Save data with `localStorage` (so it survives browser restarts) or connect a backend/database
- Add stronger validation (user id rules, vehicle number format, etc.)
- Let the user choose how many slots to manage

