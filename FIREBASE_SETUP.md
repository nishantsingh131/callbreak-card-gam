# Firebase setup for Callbreak rooms

The offline game works without Firebase. Online rooms use Firebase Realtime Database; the room creator is the host and approves each invited player before the hand starts. The host's browser validates and deals moves. Keep the host tab open for the duration of a room.

## Current project

The `Callbreak Online` Firebase project is set up on the Spark plan, with Anonymous Authentication enabled and Realtime Database in Singapore (`asia-southeast1`). The database rules are published, and [`firebase-config.js`](./firebase-config.js) contains the public Web app configuration. The project is on the no-cost plan; do not choose **Upgrade** if you want to remain on Spark.

## Keep the project free

The app's only online services are Firebase Anonymous Authentication and Realtime Database, with the Firebase browser SDK loaded from Google's public SDK CDN. There are no payment integrations, ads, analytics, AI APIs, Cloud Functions, or other paid-service integrations in the app. Offline play and saved settings use the browser only.

The offline game includes five local computer difficulty levels: Beginner, Easy, Medium, Hard, and Expert. Dealt hands are recorded in browser storage, and the game refuses a new deal if it cannot save history or find an unused deal. Restart deliberately replays the current deal. The no-repeat history applies only to that browser's storage; clearing browser data or switching browsers/devices clears or changes the history.

The Firebase console currently shows **Spark — No-cost ($0/month)**. Keep the project on Spark and do not attach a billing account or choose **Upgrade**. Spark has usage limits; if the app reaches them, online play may be limited or stop until usage is available again, rather than automatically charging while the project remains on Spark.

For free deployment, use GitHub Pages with a public repository and the default `github.io` address. A custom domain is optional and its registration may cost money.

The GitHub Pages site is published at `https://nishantsingh131.github.io/callbreak-card-gam/`. In Firebase, open **Authentication → Settings → Authorized domains** and add `nishantsingh131.github.io` (hostname only—no `https://` or repository path). If you later use a custom domain, add its hostname too; domain registration is outside the free Firebase and GitHub Pages setup and may cost money.

The site includes a canonical URL, crawler rules, a sitemap, Open Graph/Twitter share metadata, and structured WebApplication data. After publishing updates, submit `https://nishantsingh131.github.io/callbreak-card-gam/sitemap.xml` in Google Search Console and Bing Webmaster Tools. Search indexing and ranking are controlled by those search engines and are not guaranteed.

## Create the Firebase project

1. In the Firebase console, create a project and register a **Web app**.
2. In **Build → Authentication → Sign-in method**, enable **Anonymous**.
3. In **Build → Realtime Database**, create a database. Choose a location and start in locked mode.
4. Open **Realtime Database → Rules**, replace the rules with the contents of [`database.rules.json`](./database.rules.json), and publish them.
5. In **Project settings → General → Your apps**, copy the Web app config into [`firebase-config.js`](./firebase-config.js). Keep the exact database URL shown by Firebase (it may end in `firebasedatabase.app` or `firebaseio.com`).
6. Publish the whole folder to GitHub Pages. Online rooms need HTTPS and an internet connection; the single-player game remains offline-capable.

The Web app config is designed to be public. Never put a service-account JSON, private key, or Admin SDK credential in this website. The database rules keep hands private to the host and their owner, allow only the host to publish game state, and require host approval before a guest becomes a player.

## How rooms work

Choose **Online room → Create invite room** to get an eight-character code. A friend chooses **Online room**, enters their display name and code, and waits in the lobby. The host approves the request; then the host deals and starts play. One invited human can join the host, with two local opponents filling the other seats. Keep the host tab open while playing; it is the authoritative game session.
