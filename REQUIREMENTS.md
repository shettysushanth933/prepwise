# Requirements

## Prerequisites
- Node.js 18+ and npm
- A Firebase project
- Google Generative AI API key (Gemini)
- Vapi account and Web Token (and optional Workflow ID)

## Environment Variables (.env.local)
Create `.env.local` in the project root:

```bash
# Firebase Admin (server-side)
FIREBASE_PROJECT_ID=your_firebase_project_id
FIREBASE_CLIENT_EMAIL=your_firebase_admin_client_email
# Use escaped newlines (\\n) for multiline private keys
FIREBASE_PRIVATE_KEY=-----BEGIN PRIVATE KEY-----\nABC...\n-----END PRIVATE KEY-----\n
# Google AI (Gemini) via ai/@ai-sdk/google
GOOGLE_GENERATIVE_AI_API_KEY=your_gemini_api_key

# Vapi Web SDK
NEXT_PUBLIC_VAPI_WEB_TOKEN=your_vapi_web_token
# Optional: used by generate flow in Agent
NEXT_PUBLIC_VAPI_WORKFLOW_ID=your_vapi_workflow_id
```

## Install & Run
```bash
npm install
npm run dev
# build & serve
npm run build && npm start
```
