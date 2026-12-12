# Project memory

## Product intent & audience

- **"OPEN"** — a research facilitation platform: helps students find research opportunities, competitions, programs, and manage their research workflow.
- Multi-page React app (Vite + React): Home, Explore, Opportunities, AI Assistant, Community, Workspace.
- Opportunities hub is the core value: 100+ real listings (competitions, summer programs, internships, journals, camps, fairs — e.g. Regeneron STS, ISEF, RSI, Simons, NASA SEES, USACO, MIT PRIMES, The Concord Review, Zooniverse) with search/filter (level, field, category), selectivity indicators, and bookmarkable shortlists.
- AI Assistant is a standalone page (chat, paper-check with reading-level stats and citation counter, quick prompts) — migrated from an earlier single-file version; keep its original tooling intact.
- Community should feel like Reddit + Instagram: upvote rails, Hot/New/Top sorting, topic tags (Question, Feedback wanted, Showcase, Resource, Opportunity), threaded comments, composer with colored avatars/usernames.
- Workspace: planner with overdue/due-soon highlighting, focus timer, bookmarked opportunities — persisted to account.
- User wants it to feel human-crafted, not "AI-made," and distinctly cool/energy-driven.

## Brand personality & voice

- Identity: sky-blue OPEN branding, carried over from the original site — keep it consistent.
- Voice implied by user: energetic, ambitious, student-researcher focused ("lock in"), authentic over generic.

## Visual design & UX direction

- Aesthetic direction per `.bolt/prompt`: beautiful, non-cookie-cutter, production-worthy — avoid template-feel layouts.
- Sticky top navigation with six sections; footer with quick links.
- Cards/list rows for opportunities with metadata (level, field, selectivity); filter bar patterns.
- Community: colored avatar circles per user; vote rails; tag chips.
- Lucide React for icons/logos (no other icon/UI packages unless necessary).

## Decisions, constraints & rationale

- Stack: Vite + React, Tailwind, lucide-react, `@/` path alias (per `.bolt/prompt`).
- Backend: Supabase — auth, community posts/votes/comments, planner tasks, saved opportunities.
- Full sign in/sign up required: username, research level, avatar color picked at signup; all user data syncs to account (no browser-only persistence for planner/bookmarks).
- Row-level security enforced in Supabase (users can only edit own posts, votes, tasks); verified zero security warnings.
- Single-file site was refactored into a proper multi-page app with a clean router structure.

## Open questions & assumptions

- Auth flow and community posting not yet verified in a live preview — user should test sign-up flow.
- Assumed audience is students at multiple levels (HS/UG) given filter-by-level design.
- Moderation/anti-spam for community not yet addressed.
- No content pipeline for keeping the 100+ opportunity listings current — may need periodic manual updates or user submissions.