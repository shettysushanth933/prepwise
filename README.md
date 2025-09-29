# PrepWise — AI-Powered Mock Interviews

PrepWise is a Next.js 15 app that lets users practice mock interviews via real-time voice calls and receive automated, structured feedback. It uses Vapi for voice, Google AI (Gemini) for question generation and feedback analysis, and Firebase for auth and data storage.

## Tech Stack
- Next.js 15 (App Router) + React 19
- TypeScript, Tailwind CSS v4, Sonner
- Vapi Web SDK for voice calls
- Google AI SDK (Gemini) via `ai` + `@ai-sdk/google`
- Firebase Admin (server) + Firebase Web SDK (client)

## Features
- Email/password auth with Firebase
- Generate interview questions with Gemini
- Conduct voice interviews via Vapi
- Auto-generate structured feedback with Gemini
- Dashboard with your interviews and latest interviews

## Prerequisites
- Node.js 18+ and npm
- Firebase project with Admin credentials
- Google Generative AI API key (Gemini)
- Vapi account with a Web Token and an optional Workflow ID

## Environment Variables
Create a `.env.local` file in the project root with the following variables.

```bash
# Firebase Admin (server-side)
FIREBASE_PROJECT_ID=your_firebase_project_id
FIREBASE_CLIENT_EMAIL=your_firebase_admin_client_email
# Use escaped newlines (\\n) for multiline private keys
FIREBASE_PRIVATE_KEY=-----BEGIN PRIVATE KEY-----\nABC...\n-----END PRIVATE KEY-----\n
# Google AI (Gemini) used by `ai` + `@ai-sdk/google`
GOOGLE_GENERATIVE_AI_API_KEY=your_gemini_api_key

# Vapi Web SDK
NEXT_PUBLIC_VAPI_WEB_TOKEN=your_vapi_web_token
# For the "generate" flow (optional if you won’t use workflow-based generation)
NEXT_PUBLIC_VAPI_WORKFLOW_ID=your_vapi_workflow_id
```

Firebase Client SDK config is already embedded in `firebase/client.ts`. For production, you may externalize it if desired.

## Install & Run
```bash
# Install deps
npm install

# Dev server
npm run dev
# Build & start
npm run build && npm start
```

App runs at `http://localhost:3000`.

## How It Works
- Auth: `components/AuthForm.tsx` calls Firebase Web Auth, server session is set via `lib/actions/auth.action.ts`.
- Generate questions: `app/api/vapi/generate/route.ts` prompts Gemini and stores an `interviews` document in Firestore.
- Take interview: `components/Agent.tsx` starts a Vapi call (either workflow for generation or `interviewer` assistant for taking an interview).
- Feedback: After call ends, transcripts are sent to `createFeedback` in `lib/actions/general.action.ts`, which uses Gemini to generate structured feedback and saves it in Firestore.

## Important Files
- App layouts and pages: `app/`
- Components: `components/`
- Server actions: `lib/actions/`
- Firebase admin/client: `firebase/`
- Vapi SDK init: `lib/vapi.sdk.ts`
- Constants (interviewer config, zod schema, mappings): `constants/index.ts`

## Firestore Collections
- `users/{uid}`: `{ name, email }`
- `interviews/{id}`: `{ role, type, level, techstack, questions, userId, finalized, coverImage, createdAt }`
- `feedback/{id}`: `{ interviewId, userId, totalScore, categoryScores[], strengths[], areasForImprovement[], finalAssessment, createdAt }`

## Notes & Gotchas
- `next.config.ts` ignores TypeScript and ESLint errors during builds.
- Ensure Firestore indexes for queries in `lib/actions/general.action.ts` (e.g., `orderBy(createdAt)` with `where` filters).
- `FIREBASE_PRIVATE_KEY` must retain line breaks as escaped `\n` in `.env.local`.
- The feedback schema in `constants/index.ts` defines literal category names—keep prompt output consistent.

## License
MIT
