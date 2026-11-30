# Yngsjö Open 2027 — Live Scoring

A single-page golf scoring app for Yngsjö Open 2027: **Team HHH vs Team HGC** at Casa Serena Golf outside Prague, 21–23 May 2027. Built on the same engine as the Team Cup 2026 app.

Everything is in one file, `index.html`. There is no build step, no framework and no npm install. The app text is in Swedish.

---

## How the app works

- **Computer and mobile:** one page that adapts to the screen. Phones get a single column; screens 900 px and wider get a wide layout (trophy next to the title, both teams side by side, the three programme days in columns, match cards in two columns, the standings in three columns, four photos per row).
- **Tabs:** Start (countdown), Lagen (squads and team photos), Program (the weekend agenda and the course), Fyrboll, Greensome, Singlar, Ställning (standings), Foton (shared photo wall). ⚙ opens settings.
- **Formats:** three sessions of 9 holes each: Fyrboll (session 1), Greensome (session 2) and Singlar (session 3). Which nine each session plays is set under ⚙.
- **Scoring:** each match card is marked hole by hole. Tap the winning team's cell once for **V** (1 hole point), tap again for **D** (halved, ½ each), and tap a third time to clear. The other team's cell shows F automatically.
- **Standings:** once all 9 holes of a match are marked, the team with more hole points wins the match and gets **1 point**, whatever the margin. A match level on hole points gives ½ each. Matches in progress show their live hole score but add nothing yet. Half the matches plus ½ wins the trophy.
- **Handicaps:** fourball and singles cards take each player's strokes in the match. Greensome cards take each pair's 9-hole team handicap, and the higher pair receives the difference. A gold dot marks the holes where strokes fall, based on the stroke index set under ⚙.
- **Players:** the 21 players are listed in `PLAYERS` in `index.html`, and the name fields suggest them as you type. Matches are added in the app with "+ Lägg till …" once the draw is made.
- **Team photos:** on the Lagen tab, tap "Ladda upp lagbild" on each team's card. Once Firebase is connected, the photo is shared with everyone.
- **All-time tally:** the Start and Ställning tabs show trophies won over the years (HGC 2, HHH 0). This year's winner is added automatically once decided. The earlier titles are set in `PAST_TITLES` in `index.html`.
- **Photo albums:** the Foton tab has three albums, one per event: Prag 2027, Hudiksvall 2026 and Yngsjö 2025 (set in `ALBUMS` in `index.html`). Photos are added to the open album and can be moved with the "Flytta…" dropdown.
- **Trophy photo:** put a file called `Trophy.jpeg` next to `index.html` and it appears on the Start tab.

---

## Setting it up

### 1. GitHub

Create an empty repository called `yngsjo-open-2027` at https://github.com/new. Don't tick "Add a README". Push this folder to it.

### 2. Vercel

On https://vercel.com, choose **Add New… → Project**, then import `yngsjo-open-2027`. Leave every setting as it is (Framework Preset: **Other**, no build command) and click **Deploy**. The site goes live at an address like `https://yngsjo-open-2027.vercel.app`, and every push to `main` redeploys it.

### 3. Firebase, so all scorers share one scorecard

Until this is done, each phone keeps its own separate scores and the app shows an orange warning.

1. At https://console.firebase.google.com, click **Create a project**, name it `yngsjo-open-2027` and turn Google Analytics off.
2. Go to **Build → Firestore Database → Create database**. Pick `eur3 (europe-west)` and **Start in test mode**.
3. Open ⚙ **Project settings → Your apps → Web (`</>`)**. Register an app called `scoring` without Hosting, and copy the values from `firebaseConfig`.
4. Paste them into `FIREBASE_CONFIG` near the top of `index.html`, then commit and push.
5. Before test mode runs out after 30 days, replace the rules under **Firestore Database → Rules** with:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

With these rules, anyone who has the link can change scores. For a private golf weekend that's usually fine.

---

## Before the event — checklist

- [ ] Firebase connected (the orange "bara på den här enheten" warning is gone).
- [ ] Casa Serena stroke index entered under ⚙ for both nines.
- [ ] The nine for each session set under ⚙.
- [ ] Matches added for all three sessions, with strokes for each player or pair.
- [ ] Test scores cleared ("Rensa hål" on each match).
