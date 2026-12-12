# MOJER ENGLISH

Free, mobile-first A1 English listening and dictation MVP for iPhone Safari.

## Included
- 10 beginner A1 sentences with Chinese meanings and learning tips
- US English voice synthesis using the device's built-in Web Speech API
- Normal-speed and slow playback
- Dictation input with word-match scoring
- Local progress, average accuracy and streak tracking via localStorage
- PWA manifest and service-worker offline cache

## Run locally
Open index.html in a modern browser. Speech synthesis and PWA installation work best over HTTPS or localhost.

## Publish with GitHub Pages
1. Open repository Settings → Pages.
2. Under Build and deployment, choose Deploy from a branch.
3. Select branch main and folder /(root), then Save.
4. When GitHub Pages displays a published URL, open it in iPhone Safari.
5. In Safari choose Share → Add to Home Screen.

**Repository visibility note:** this repository is currently private. GitHub Pages on private repositories depends on the GitHub plan. If Pages is unavailable, either make the repository public (only if you are comfortable publishing the source code) or deploy the static files to another free HTTPS host.

## Notes
- No paid API or API key is required.
- The app requests en-US. Actual voice names and availability depend on voices installed on the device.
- Progress is stored only in this browser on this device. Clearing Safari website data removes it.
- This MVP does not yet sync across devices, provide user accounts, or include a large curriculum / spaced-repetition system.
