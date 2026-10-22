# Development

Use Node.js 22 or 24.

```bash
npm ci
npm run build
npx firebase emulators:start --only hosting
npm test
npm run test:firebase   # needs Java 21+
```

## Layout

- `src/ts`, `src/html`, `src/css`, `src/data`: sources
- `docs/`: built site, committed, Firebase Hosting public dir
- `firestore.rules`: Firestore security rules
- `tests/`: unit and emulator tests

There is no backend: grading, search and bank tools run in the browser.

## Deploying (maintainers)

```bash
npm run build
npx firebase deploy --only hosting
```

Site: https://atombowl.web.app (Firebase project `nsbatombowl`). Add `atombowl.web.app` and `atombowl.firebaseapp.com` to Firebase Auth authorized domains.

## Contributing

Always open a pull request. Never push to `main`. See [CONTRIBUTING](https://github.com/shankar-sachin/atombowl/blob/main/CONTRIBUTING.md). Security problems: open an issue labeled `security` and `urgent` ([SECURITY](https://github.com/shankar-sachin/atombowl/blob/main/SECURITY.md)).
