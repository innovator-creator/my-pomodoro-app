# 🍅 Pomodoro Timer

A focus timer that saves every completed 25-minute session to a Postgres database and displays your last 10 sessions.

## Stack
- Next.js 16 (App Router)
- PostgreSQL (Supabase)
- Tailwind CSS

## How to Run Locally
1. Clone the repo: `git clone https://github.com/innovator-creator/my-pomodoro-app`
2. Run `npm install`
3. Create `.env.local` and add your Supabase URL and anon key
4. Run `npm run dev`
5. Open http://localhost:3000

## What the AI Got Wrong
The AI generated the database connection using the pg library with a direct connection string, but Supabase blocked it due to IPv4 incompatibility. I had to switch to the supabase-js client library instead.