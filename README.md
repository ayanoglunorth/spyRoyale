# SpyRoyale

A Turkish-language social-deduction party game. Players are secretly assigned roles, give clues, and then vote on who the spies are. Play on one shared phone, or create a room code and play online with friends, each on their own device.

The client is a single Expo (React Native) codebase that ships to Android, iOS and the web. Online rooms run on a separate Express and Socket.IO server that keeps game state in memory, so there is no database and no account to create.

## What is in it

- Local pass-the-phone mode and online rooms with a room code, role assignment and voting.
- Editable categories and word lists. A category can be exported as a versioned share code and imported on another device.
- One TypeScript client for Android, iOS and web.

## Run it

You need Node.js 22 LTS and npm 10 or newer. For a phone, use Expo Go or a native development setup.

```bash
git clone https://github.com/ayanoglunorth/spyRoyale.git
cd spyRoyale
npm ci
npm --prefix server ci
cp .env.example .env        # Windows: Copy-Item .env.example .env
```

Start the game server and the client in separate terminals:

```bash
npm run server
npm start
```

`npm run web` runs the web target and `npm run build:web` produces a static export.

## Configuration

Variables prefixed `EXPO_PUBLIC_` are embedded in the client build, so they must never hold secrets.

| Variable | Purpose |
| --- | --- |
| `EXPO_PUBLIC_SERVER_URL` | Socket.IO server URL, default `http://localhost:3001` |
| `EXPO_PUBLIC_SUPPORT_EMAIL` | Optional. Empty hides the in-app contact form |
| `SERVER_ALLOWED_ORIGINS` | Comma-separated browser origins the server accepts |
| `NODE_ENV` | `production` requires an origin allow-list |

## Deploying

`npm run deploy` publishes only the static web export to Firebase Hosting. Host the Socket.IO server separately on a Node.js environment with HTTPS, `NODE_ENV=production` and an explicit `SERVER_ALLOWED_ORIGINS`.

## Security notes

The server validates event payloads and game limits and does not use wildcard CORS in production. Room data lives in memory and disappears on restart. Category share codes are encoded, not encrypted, so they should never carry anything sensitive. To report a vulnerability, see [SECURITY.md](SECURITY.md).

## Checks

```bash
npm run lint
npm run typecheck
npm run test:server
npm run audit:prod
```

GitHub Actions runs these, plus dependency audits and secret scanning, on every push and pull request. Contribution notes are in [CONTRIBUTING.md](CONTRIBUTING.md). Licensed under [MIT](LICENSE).
