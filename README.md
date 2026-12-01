# Text-to-Screen Web

The public web app for DJ SLICK's text-to-screen show. One link, four views:

- **Guest** (`https://djslickofficial.github.io/text-to-screen-web/`) — guests send a name, a shout-out, and an optional photo. No app, no account, no phone number. A Tip DJ Slick section links Cash App, Apple Pay, and PayPal.
- **DJ console** (`#/dj`) — the live waiting queue: Approve / Reject, approved list with Show now / Remove, auto-rotate timing, on-screen strip, End night clear-all. **Keep this URL for the DJ only.**
- **Big Screen** (`#/screen`) — Jammtext-style venue screen: a live feed of approved shout-outs (newest first, photo thumbnails, names in color), a full-screen Picture Rewind spotlight for photos, and a QR slide pointing the crowd at the guest link. Website only, no phone number. The screen name, invite line, QR headline, and spotlight/QR timings are editable from the DJ console ("Big Screen — what it says") and save to Firebase, so the screen picks them up live. The big screen is PIN-locked, so guests can't open it from the link. Pictures never stick: the spotlight shows each photo for 6 seconds, then moves to a different one — a pinned picture gets its 6 seconds, then rotation resumes. Photo opacity (10–100%) is on the same console card.
- **Overlay** (`#/overlay`) — transparent lower-third for capture into MixEmergency via a Syphon browser. Text-only messages show the lower-third; a message with a photo takes over big, full-frame with a caption bar (same as the Big Screen spotlight). The overlay mirrors the screen's cycle, so a picture is big on the video for 6 seconds at most.

## How it works

- Hosted free on GitHub Pages (this repo, `main` branch, root).
- Live queue in Firebase Realtime Database, project `text-to-screen` (`text-to-screen-a5f01`):
  `https://text-to-screen-a5f01-default-rtdb.firebaseio.com`
- The page talks to the database directly over its REST API — no server code, no login.
- The Mac app takes this same base link in Setup → "Guest link (web)"; its QR code then points guests here.

## Notes

- The database is in test mode (open read/write) until **Dec 30, 2026**. Before then, set rules that fit a public guest book (open writes for submissions, DJ approval gates what shows on screen).
- The DJ console, the big screen, and the overlay are all PIN-locked with the same PIN — change it from the console's toolbar. Guests get only the base guest link. Guests who open `#/dj` see only the sign-in screen. Give guests only the base link anyway.
- Photos are compressed in the browser (max 1024px JPEG) before upload.
