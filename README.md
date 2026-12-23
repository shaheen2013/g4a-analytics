# GA4 Analytics Dashboard

A Next.js dashboard that signs in with Google and shows the last 7 days of a Google Analytics 4 property.

## Features

- Google sign-in with read-only Analytics access
- Totals for users, sessions and page views
- Charts for daily traffic, top pages and visitor countries

## Tech stack

Next.js 14, React 18, TypeScript, NextAuth 4, Google Analytics Data API, Recharts and Tailwind CSS.

## Getting started

1. In Google Cloud, enable the **Google Analytics Data API**.
2. Create an OAuth client (web application) with the redirect URI `http://localhost:3000/api/auth/callback/google`.
3. Create `.env.local`:

```
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GA_PROPERTY_ID=properties/123456789
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=replace-with-a-long-random-string
```

4. Run it:

```bash
npm install
npm run dev
```

## Known limitations

- The access token is not refreshed, so you need to sign in again when it expires.
- The token object is printed to the server log. Remove that line in `lib/auth.ts` before real use.
- The date range is fixed at 7 days.
