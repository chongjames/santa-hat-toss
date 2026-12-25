# Santa Hat Toss

A two-player webcam Christmas game. A Santa hat sits on each player's head; touch it to grab it, then fling your hand to throw it at the flying reindeer.

- Runs entirely in the browser. The camera video is processed on the player's own computer and is never recorded or sent anywhere.
- No accounts, no cookies, no analytics, and no third-party hosts: every file the page loads is in this folder.
- Needs a webcam and a recent Chrome or Edge, and must be served over HTTPS (or `localhost`) for the camera to work.
- Add `?demo` to the address to preview it without a camera.

## Third-party components

- [three.js](https://threejs.org) — MIT licence (`lib/LICENSE-three.txt`)
- [MediaPipe Tasks Vision](https://github.com/google-ai-edge/mediapipe) and the Pose Landmarker (lite) model — Apache License 2.0
- Fonts: Mountains of Christmas (Apache License 2.0) and Nunito (SIL Open Font License 1.1)
