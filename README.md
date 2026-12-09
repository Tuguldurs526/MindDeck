<div align="center">

# MindDeck

**Your personal deck of knowledge.**

Turn study materials into flashcards. Remember more with spaced repetition.

[Overview](#overview) · [Get started](#getting-started) · [API](#api-at-a-glance) · [Architecture](#architecture)

</div>

---

## Overview

MindDeck is a web and mobile learning project that combines AI-assisted flashcard creation with SM-2 spaced repetition. Create decks, generate questions from text or documents, and work through cards when they are due.

**What it does**

- **Generate flashcards** from text, PDF, or DOCX study materials.
- **Review intelligently** with an SM-2-inspired due-card queue.
- **Organize knowledge** using decks and editable question/answer cards.
- **Keep progress** using authenticated accounts and MongoDB storage.
- **Study across platforms** with a Next.js web app and Expo-based mobile app.

> **Deployment:** The web app and API are separate services. AI features require a configured API key on the backend. Availability depends on the active deployments and provider quota.

## Architecture

```text
Next.js web app          Expo / React Native app
        \                      /
         \                    /
           Express + TypeScript API
             |             |
       MongoDB Atlas    AI provider
             |
         Decks, cards, reviews

Shared packages: types + API client
```

| Layer | Technology |
| --- | --- |
| Web | Next.js, React, Tailwind CSS |
| Mobile | Expo, React Native |
| API | Express, TypeScript, JWT |
| Persistence | MongoDB, Mongoose |
| Learning | SM-2-style spaced repetition |
| AI | Configurable backend model API |

## Getting started

**Requirements:** Node.js, npm, and MongoDB (local or Atlas).

```bash
git clone https://github.com/Tuguldurs526/MindDeck.git
cd MindDeck
npm install
```

Configure the server environment:

```powershell
Copy-Item apps/server/.env.example apps/server/.env
```

Set `MONGO_URI`, a strong `JWT_SECRET`, and `CORS_ORIGINS` in `apps/server/.env`. For AI generation, set the provider variables specified in the [current environment template](apps/server/.env.example). Never commit secrets.

Configure the web app:

```powershell
Copy-Item apps/web/.env.local.example apps/web/.env.local
```

Set `NEXT_PUBLIC_API_URL=http://localhost:5000` in the web environment, then start the services:

```bash
npm run dev:server
npm run dev:web
```

The server typically runs on port **5000** and the web app on **3000**. To start the mobile app, run `npm run dev:mobile` and set its API URL to a reachable host (use your computer's LAN IP when testing on a physical device).

## API at a glance

| Area | Endpoints |
| --- | --- |
| Authentication | `POST /auth/register`, `POST /auth/login` |
| Decks | `GET /decks`, `POST /decks`, `GET /decks/:id`, `DELETE /decks/:id` |
| Cards | `POST /cards`, `GET /cards/:deckId`, `PUT /cards/:id`, `DELETE /cards/:id` |
| Reviews | `GET /reviews/queue`, `POST /reviews/answer` |
| AI | `POST /ai/generate`, `POST /ai/upload` |
| Health | `GET /api/health` |

Protected routes require `Authorization: Bearer <token>`. Document uploads use multipart form data. See the server source for request validation and the latest response contract.

## Repository layout

```text
apps/
  web/              Next.js frontend
  server/           Express API
  mobile/           Expo application
packages/
  shared-types/     Shared schemas and types
  shared-api/       Shared HTTP client
docs/               Project documentation
```

## Development

```bash
npm run dev:server
npm run dev:web
npm run dev:mobile
npm run test -w apps/server
npm run build -w apps/server
```

### Troubleshooting

- **Database unavailable:** verify `MONGO_URI`, database credentials, and Atlas network access.
- **401 responses:** send a valid JWT in the Authorization header.
- **CORS errors:** include the frontend origin in `CORS_ORIGINS`.
- **AI errors:** check the API key, provider quota, and backend logs.
- **Mobile network errors:** use a LAN-accessible backend URL rather than `localhost` on a physical phone.

## Credits

MindDeck was developed as a team project. Initial milestone contributions documented in the original project notes include **Rony** (server infrastructure), **Aisha** (authentication models and routes), **Davor** (authentication controller), **Sandra** (deck and card models), and **Tugo** (deck and card functionality). Additional work and contributions remain represented in the Git history.

## License

[MIT](LICENSE). Contributions and bug reports are welcome via [GitHub Issues](https://github.com/Tuguldurs526/MindDeck/issues).

---

<div align="center"><sub>Learn deliberately. Remember longer.</sub></div>
