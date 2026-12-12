# Wild Gorillas – Meta Quest app

This folder is the whole game, ready to host and package as a Meta Quest app.

1. Upload everything in this folder (including `.nojekyll` and `.well-known`) to a GitHub repository and turn on GitHub Pages.
2. Open `https://YOURNAME.github.io/REPO/` in the Quest Browser and check that Play in VR works.
3. On a computer, package it with Meta's Bubblewrap tool:
   - `npm install --global @meta-quest/bubblewrap-cli`
   - `bubblewrap init --manifest https://YOURNAME.github.io/REPO/manifest.webmanifest` (choose **immersive** app mode)
   - `bubblewrap build`
4. Copy the SHA-256 fingerprint Bubblewrap prints into `.well-known/assetlinks.json`, put the same package name there, and upload it again.
5. Install the APK on your Quest (Developer Mode on) with Meta Quest Developer Hub, or submit it in the Meta Horizon developer dashboard.

When the app is launched from its icon it goes straight into VR. Photos and videos are saved to the headset's Downloads folder from the pause screen.

Uses three.js (MIT license, see THREE-LICENSE.txt).
