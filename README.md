# TechNav

TechNav is an AI-assisted learning and career platform for exploring technology domains, building personalized roadmaps, and tracking learning progress.

## Features

- Explore technology domains, learning roadmaps, resources, projects, and tools
- Generate a personalized career roadmap based on interests and experience
- Summarize articles and educational content
- Create flashcards and mind maps from topics or source content
- Generate quizzes and track quiz scores
- Receive project ideas and career guidance
- Sign in with Supabase and view user analytics
- Chat with an AI assistant for learning support

## Tech Stack

- Next.js 15 and React 18
- TypeScript
- Tailwind CSS and Radix UI
- Supabase authentication and database
- Genkit and Google Gemini
- LangChain, Hugging Face, and PDF.js

## Getting Started

### Prerequisites

- Node.js 20 or later
- npm
- A Supabase project
- API keys for the AI and optional integrations you plan to use

### Installation

```bash
npm install
npm run dev
```

Open [http://localhost:9002](http://localhost:9002).

## Environment Variables

Create `.env.local` with the variables required by the features you enable:

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_KEY=your_supabase_service_role_key
GEMINI_API_KEY=your_gemini_api_key
HUGGINGFACEHUB_API_KEY=your_huggingface_api_key
NEWS_API_KEY=your_news_api_key
NEXT_PUBLIC_LANDING_MEDIA_URL=https://example.com/landing.mp4
VECTOR_EMBEDDING_DIMENSIONS=1536
```

Keep server-only keys out of client-side code and do not expose `SUPABASE_SERVICE_KEY`.

## Supabase Setup

1. Create a Supabase project.
2. Run the SQL files in `supabase/migrations/` through the Supabase SQL Editor.
3. Configure Google OAuth and the redirect URL `http://localhost:9002/auth/callback`.
4. Set the Supabase environment variables in `.env.local`.

See [DATABASE_SETUP.md](DATABASE_SETUP.md) and [PRODUCTION_SETUP.md](PRODUCTION_SETUP.md) for database, authentication, and deployment details.

## Scripts

```bash
npm run dev          # Start the Next.js development server
npm run build        # Create a production build
npm run start        # Start the production server
npm run typecheck    # Run TypeScript type checking
npm run lint         # Run the configured linter
npm run genkit:dev   # Start Genkit flows locally
npm run genkit:watch # Watch and restart Genkit flows
```

## Project Structure

```text
src/
  ai/          Genkit flows and AI configuration
  app/         Next.js routes, pages, and API handlers
  components/  Reusable application components
  lib/         Authentication, database, RAG, and utility services
supabase/
  migrations/  Database setup migrations
docs/
  blueprint.md Product and design blueprint
```

## Deployment

Configure the environment variables in your hosting provider, then deploy with Next.js-compatible infrastructure. For Vercel or Firebase App Hosting, review [PRODUCTION_SETUP.md](PRODUCTION_SETUP.md) and update the OAuth callback URL for the deployed domain.

## Documentation

- [Database setup](DATABASE_SETUP.md)
- [Production setup](PRODUCTION_SETUP.md)
- [RAG setup](RAG_SETUP.md)
- [Quiz score setup](QUIZ_SCORES_SETUP.md)
- [Retrieval pipeline improvements](RETRIEVAL_PIPELINE_IMPROVEMENTS.md)
