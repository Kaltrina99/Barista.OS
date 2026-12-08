# Barista.OS

Barista.OS is a café operations dashboard for inventory, sales and restock history, and supplier insights. It combines a React and Vite frontend with an Express API, Firebase Authentication and Firestore, and optional Gemini-powered image and market analysis.

## Requirements

- Node.js 20 or newer
- A Firebase project with Authentication and Cloud Firestore enabled
- Firebase Admin service-account credentials for protected server API routes
- A Gemini API key for AI analysis features

## Local development

1. Install dependencies:

   ```sh
   npm install
   ```

2. Copy `.env.example` to `.env.local` and fill in the server credentials. `GEMINI_API_KEY` enables AI features; the three `FIREBASE_*` values enable server-side Firebase token verification and admin operations. Keep `.env.local` private and never commit credentials.

3. Configure `firebase-applet-config.json` with the Firebase web app settings for the same project, and enable the desired sign-in providers in Firebase Authentication.

4. Start the development server:

   ```sh
   npm run dev
   ```

The app is served at `http://localhost:3000`. If the Firebase Admin credentials are absent, protected API routes return a configuration error rather than accepting unverified requests. AI routes also require a configured Gemini key.

## Production

Build the frontend and server bundle with `npm run build`, then run `npm start` with the required environment variables configured in the hosting environment. The server serves the built app and API on port `3000`.

## Project scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the API with Vite development middleware |
| `npm run build` | Create production bundles for the web app and API |
| `npm run lint` | Run the TypeScript compiler without emitting files |
| `npm start` | Start the production server |
| `npm run clean` | Remove the generated `dist` directory |
