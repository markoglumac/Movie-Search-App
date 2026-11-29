# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary: recruiters, hiring managers and engineers reviewing Marko Glumac's frontend work. They usually open the public demo (https://movie-search-app-iota-five.vercel.app/) from a CV, portfolio or GitHub link, spend a few minutes clicking through, and may then read the source. Their job is to judge whether the author can build a polished, well-structured, accessible frontend.

Secondary: anyone who uses the demo as a real tool to look up a movie and keep a short list. The app must work properly for them too, because a reviewer will try it the same way.

## Product Purpose

A client-side movie search app: browse what's trending this week, search TMDB by title, open a movie's details, and save favorites. It exists as a portfolio piece and was the author's first Vue 3 + TypeScript project.

Success means a reviewer finishes a session believing the work is production quality: fast, bug-free, consistent and accessible, with code that holds up when they read it.

## Positioning

It does not compete with TMDB, Letterboxd or IMDb on catalog depth, community or features. What sets it apart is the quality of execution: clean composable architecture, strict typing, careful states (loading, empty, error) and accessibility. New features are worth adding only if they show that craft, not to catch up with those sites.

## Operating Context

- Usually seen as a short demo session on desktop, sometimes on a phone from a shared link.
- Reviewers often read the GitHub repository and README alongside the live app.
- Deployed on Vercel from the `master` branch through pull requests.

## Capabilities and Constraints

- Routes: Discover (`/`, trending plus search with pagination), movie detail (`/movie/:id`), Favorites (`/favorites`) and a 404 page.
- Search is debounced. Pagination is capped at TMDB's 500-page limit.
- Favorites are stored in `localStorage`. There are no accounts and no sync.
- **Client-only:** no backend and no user accounts. All data comes straight from the TMDB API (`VITE_TMDB_API_KEY`).
- **Fixed stack:** Vue 3 (Composition API, `<script setup>`), TypeScript strict mode, SCSS, Pinia, Vue Router, VueUse and Vite. No UI component framework and no Tailwind.
- **Dark theme only.** No light theme is planned.
- TMDB's API terms (§3 Attribution) require two things, both currently in the footer: the official TMDB logo (`public/tmdb-logo.svg`, unmodified, less prominent than the app's own branding) and the notice "This website uses TMDB and the TMDB APIs but is not endorsed, certified, or otherwise approved by TMDB." placed prominently.

## Brand Commitments

- The name is "Movie Search", and the author credit is "Marko Glumac".
- The copy is plain and functional: no puns or themed wordplay.

## Evidence on Hand

- The live demo on Vercel, the public GitHub repository and the README, which includes a "What I Learned" section.
- All movie content, posters and backdrops come from TMDB at runtime. The project has no imagery of its own beyond `public/favicon.ico`.
- There are no testimonials, usage numbers or press. Never make any up.

## Product Principles

1. **Craft is the feature.** Every state, edge case and interaction should hold up when a reviewer pokes at it.
2. **Read the code too.** UI quality and code quality are judged together, so any change must stay idiomatic, typed and easy to follow.
3. **Focused scope.** Do a small set of things very well rather than adding features that dilute the work.
4. **Honest and plain.** Clear language and real data only, with nothing that pretends to be more than it is.

## Accessibility & Inclusion

WCAG 2.2 AA is a requirement: 4.5:1 text contrast, full keyboard operation with visible focus, correct semantics and labels for screen readers, and support for reduced-motion preferences.
