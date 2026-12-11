# Movie Reviewer

An early-stage Next.js app for searching movies and, eventually, posting and reading reviews. Authentication and movie search work today; reviewing is not built yet.

## What works today

- **Sign up** with username, email, and password. Passwords are hashed with bcrypt before being stored in MongoDB.
- **Sign in** with email and password, or with Google or GitHub (NextAuth).
- **Form validation** with Formik: valid email format, password 8–20 characters with no spaces, username 4–30 characters with no spaces, and password confirmation on sign-up. Server-side sign-in errors (unknown user, wrong password) are shown on the form.
- **Protected pages.** The home and profile pages redirect to the login page when there is no session.
- **Movie search API route** (`/api/movie-db-api`) that validates query parameters and proxies the [MoviesDatabase API on RapidAPI](https://rapidapi.com/SAdrian/api/moviesdatabase), dropping results that have no poster image.
- **Home page** that renders movie poster cards. The query is currently hard-coded to a sample title search.

## Not built yet

- Writing, storing, or displaying reviews
- A search box (the search term is hard-coded)
- Profile page content (placeholder only)
- Movie plot text (placeholder on the cards)
- Automated tests

## Tech stack

Next.js 13 (Pages Router) · React 18 · TypeScript · Tailwind CSS · NextAuth.js · Mongoose / MongoDB · Formik · bcryptjs

## Running locally

Requires Node.js 18+ and a MongoDB database.

```bash
npm install
```

Create `.env.local` in the project root:

```bash
MONGODB_URI=<your MongoDB connection string>
NEXTAUTH_SECRET=<random secret string>
NEXTAUTH_URL=http://localhost:3000
GOOGLE_ID=<Google OAuth client ID>
GOOGLE_SECRET=<Google OAuth client secret>
GITHUB_ID=<GitHub OAuth app client ID>
GITHUB_SECRET=<GitHub OAuth app client secret>
RAPID_API_KEY=<RapidAPI key with access to the MoviesDatabase API>
```

Then start the dev server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Other scripts: `npm run build`, `npm run start`, `npm run lint`.

## Project layout

```
src/
  components/   Navbar, layouts, MovieSearch
  pages/        index, login, register, profile
  pages/api/    auth (NextAuth, signup) and movie-db-api
  model/        Mongoose user schema
  database/     MongoDB connection
  lib/          form validation
```
