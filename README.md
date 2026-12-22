# Bite-Club

Bite-Club is a restaurant ordering platform built as an ITI graduation project by a team of five. This repository is my fork of the team's codebase; the original lives at [ramadanmohamedramadan111-ai/Bite-Club](https://github.com/ramadanmohamedramadan111-ai/Bite-Club).

## The team

Five of us built it together:

- Ramadan Mohamed - [@ramadanmohamedramadan111-ai](https://github.com/ramadanmohamedramadan111-ai)
- Amr Shoukry - [@AmrShoukry](https://github.com/AmrShoukry)
- Kareem Kadry - [@Kadry333](https://github.com/Kadry333)
- [@ahmed-elemam7](https://github.com/ahmed-elemam7)
- Mawadah Elmashad - [@mawadaelmeshad](https://github.com/mawadaelmeshad)

## What I built

Most of my work was the Laravel API:

- Authentication: registration and login, email and phone verification, OTP codes, password reset, and guest browsing.
- User profiles and user search.
- Social feed: posts, likes and post images, plus the admin endpoints for moderating posts.
- Friends and groups: friend requests, friendships, groups and group members.
- Wallet, and loyalty points: point transactions, weekly streaks, badges, referrals, point gifts and redemptions.
- Leaderboard, and the admin side of it: dashboard stats, admin orders and user management with bans.
- Restaurant side: profile and settings, opening hours, dashboard analytics and reviews.
- General settings, and the middleware that authenticates internal calls between the API and the AI service.

I also wrote the Django AI service in `apps/ai`:

- `ai_assistant`: an OpenAI-backed agent with a prompt builder, a tool executor, a conversation manager, and a client that calls back into the Laravel API.
- `review_rag`: review embeddings and vector search.

The API Dockerfile and the compose wiring for the API were mine as well.

The rest of the platform - the Next.js web app, the React dashboards, the Expo mobile app, the smart waiter service and the payment webhooks - was built by the other four.

## Stack

- API: Laravel (PHP 8.3), MySQL 8, Laravel Reverb for websockets
- AI service: Django (Python 3.12) with the OpenAI API
- Front ends: Next.js and React (Vite) apps, plus an Expo mobile app
- Infrastructure: Docker Compose, with nginx as a reverse proxy routing each app to its own subdomain

## Running it locally

Requires Docker and Docker Compose.

1. Add the subdomains to your hosts file:

   ```
   127.0.0.1 api.localhost dashboard.localhost web.localhost admin.localhost ai.localhost
   ```

2. First run only, build the images and scaffold the apps:

   ```bash
   chmod +x scripts/init.sh
   ./scripts/init.sh
   ```

3. Start everything:

   ```bash
   ./scripts/start.sh
   ```

   or `docker compose up -d`.

4. Fill in the environment files (`apps/backend/api/.env`, `apps/ai/.env`, and each front end's `.env`), then run the migrations:

   ```bash
   docker compose exec api php artisan migrate
   ```

The apps then answer on `api.localhost:8080`, `dashboard.localhost:8080`, `web.localhost:8080`, `admin.localhost:8080` and `ai.localhost:8080`. `SETUP.md` in the repo has the same steps in Arabic, in more detail.

## Note

This was coursework, not a product. The credit for the platform belongs to the whole team, and the original repository above is the canonical one.
