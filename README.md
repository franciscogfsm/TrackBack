<div align="center">

<img src="public/web-app-manifest-192x192.png" width="88" alt="TrackBack logo">

# TrackBack

**Performance tracking and feedback for coaches and athletes.**

Athletes log how they feel and how they trained. Coaches see the whole team at a glance,<br>
send feedback, and get AI insights on who needs attention.

[![Stars](https://img.shields.io/github/stars/franciscogfsm/TrackBack?style=flat&color=E3B341)](https://github.com/franciscogfsm/TrackBack/stargazers)
[![Licence](https://img.shields.io/github/license/franciscogfsm/TrackBack?style=flat&label=licence&color=A42E2B)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/franciscogfsm/TrackBack?style=flat&label=updated&color=2EA043)](https://github.com/franciscogfsm/TrackBack/commits)
[![Top language](https://img.shields.io/github/languages/top/franciscogfsm/TrackBack?style=flat&color=0969DA)](https://github.com/franciscogfsm/TrackBack)
[![Website](https://img.shields.io/badge/thetrackback.com-live-2563EB?style=flat)](https://www.thetrackback.com)

### [Open TrackBack](https://www.thetrackback.com)

<sub>For coaches, teams and athletes · Works on phone and desktop</sub>

<br>

<img src="docs/assets/banner.svg" width="820" alt="TrackBack">

</div>

## How it works

| 1. Build your team | 2. Athletes check in | 3. Coach with data |
| --- | --- | --- |
| Create a team and invite athletes with a join link. | Each athlete fills in a short daily response: training, wellness, how they feel. | The manager dashboard shows trends, records and statistics, and AI insights point out what changed. |

## What you get

- **Coach dashboard.** Every athlete, their latest responses and their progress in one place.
- **Athlete dashboard.** Daily responses, personal records and history.
- **Statistics.** Charts over time for performance and wellness.
- **AI insights.** Highlights and suggestions generated from each athlete's data (Pro and Elite).
- **Feedback.** Structured feedback and templates, kept with the athlete's history.

## Plans

| Plan | Athletes | Includes | Monthly |
| --- | --- | --- | --- |
| Starter | 5 | Basic analytics and feedback tools | €19 |
| Pro | 20 | Full history, templates, **AI insights** | €39 |
| Elite | Unlimited | Reports, branding, priority support | €79 |

Annual plans save about 20%.

## Run it

```bash
npm install
cat > .env.local <<'ENV'
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
VITE_OPENAI_API_KEY=your-openai-key
ENV
npm run dev
```

The database schema is in [`supabase/migrations`](supabase/migrations) and the edge functions in
[`supabase/functions`](supabase/functions).

## Built with

React · TypeScript · Vite · Tailwind CSS · Supabase (auth, database, edge functions) · Chart.js · OpenAI · Vercel

## Licence

[MIT](LICENSE) © Francisco Martins
