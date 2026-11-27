# Clinical Quiz setup

## Publish
Open repository Settings → Pages. Select Deploy from a branch, main, / (root), then Save. Solo practice works without Firebase.

## Multiplayer
1. Create a Firebase project at https://console.firebase.google.com/.
2. Enable Anonymous sign-in under Authentication. Add the GitHub Pages hostname to authorised domains if required.
3. Create a Realtime Database in locked mode. In the Rules tab paste and publish database.rules.json from this repository.
4. Register a Web app in Project settings. Copy the public web configuration as JSON with quoted keys and values, including databaseURL. Never use a service-account key or secret.
5. On the quiz site, open Live setup and paste the JSON. Host a game and share the full QR/join link. The public web configuration is included in its URL fragment; a bare PIN only works on an already configured device.
6. Test with two independent devices: join, answer once, wait for reveal, advance, finish and export. Check timeout rejection and access isolation. Run a full rehearsal with the expected group size before the course.

## Limitations and privacy
Initial implementation, not load-tested or clinically validated. Host controls the reveal and calculates scores; 100 points per correct answer, with no speed bonus. Default answers are public in the static website source. Edited questions are stored locally on the host. Anonymous login and PINs are suitable for teaching, not secure examinations. Use nicknames, never patient information. Delete room data in Firebase Console when no longer needed. External Firebase and QR libraries require internet. Rules need emulator or real-project validation before use.

The initial bank references the Malaysian Consensus Statement on Brain Death 2024. Review all questions and answers against the full guideline and local policy before the course.
