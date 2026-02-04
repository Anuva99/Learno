
## Getting Started
Learno is a full-stack web app that helps learners find compatible study partners using AI-based goal matching, with chat and subscription tiers.


Features

- AI-powered partner matching based on learning goals

- Community + goal tracking system

- 1:1 chat with AI-generated conversation summaries

- Free vs Pro tier access using Clerk billing

- Responsive UI built with modern Next.js App Router


Tech Stack

Next.js, TypeScript, PostgreSQL (Drizzle), Clerk Auth/Billing, OpenAI API, Hono


Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Create a .env.local file:
```
DATABASE_URL=
CLERK_SECRET_KEY=
OPENAI_API_KEY=
```

Run database migrations:
```
bun db:push
bun db:seed
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.





Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
