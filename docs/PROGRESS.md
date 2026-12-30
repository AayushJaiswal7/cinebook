# CineBook Progress

## Current status

- Project phase: Product discovery and initial setup
- Implementation status: Next.js project files restored. Dependency installation pending.
- Last updated: 26 December 2026

## Completed

- Selected separate movie formats and auditorium technologies.
- Selected subtitles per show.
- Selected certification per movie version.
- Agreed on names only for cast and crew, a unified movie catalogue, and a rolling five-day customer booking window with advance booking inside it.

- Established the CineBook project name and its purpose as a movie ticket booking web application.
- Agreed on the collaboration and documentation rules.
- Finalized the rule that one booking may contain seats from only one seating section or class.
- Finalized manual city selection, with an initial focus on major Indian cities and no exact-location or GPS features.
- Finalized remembering the selected city on the same browser or device and allowing it to be changed from the header.
- Finalized choosing a city from CineBook's predefined supported-city list.
- Confirmed Delhi as CineBook's first launch city.
- Confirmed that CineBook will manage its own sample data for the first version.
- Agreed to store each theatre location under its full name without a separate theatre chain table for the first version.
- Agreed to use one custom seating layout per screen, with availability tracked per showtime.
- Agreed to base theatre IDs on city, PIN code and locality.
- Documented how the [demo architecture](ARCHITECTURE.md) uses CineBook's Next.js server and PostgreSQL to coordinate seat holds for each showtime.
- Agreed to build and deploy the website and booking logic together as one application for the first version.
- Selected Next.js as the web framework.
- Selected PostgreSQL as the database.
- Selected Vercel Hobby for Next.js and Neon Free for PostgreSQL, both in Singapore. A slower first request after inactivity is acceptable for the demo.
- Approved all-or-nothing seat holds when the customer clicks Continue, with one successful claim per contested seat and showtime.
- Finalized browsing by Movies or Theatres, followed by date, showtime, seat-map, and seat selection.
- Finalized Google as the only customer sign-up and login method in the current scope.
- Finalized guest browsing through showtime selection, with Google sign-in required before seat selection begins.
- Created the six approved project documentation files.
- Restored the Next.js App Router setup with TypeScript, React, and a CineBook placeholder page.

## In progress

- Exploring and defining the product vision and requirements.
- Discussing Movie Management database design.

## Pending

- Confirm remaining movie decisions, starting with duration.
- Design show scheduling, pricing, subtitle validation and screen compatibility.
- Design customer accounts, seat holds and bookings, admission tracking, payments and billing.
- Resolve checkout, cancellation, refund, ticket delivery and failure rules.

- Product vision and objectives
- Target users and roles
- Sample Delhi theatre listings
- Product scope and feature priorities
- User journeys and business rules
- Decide what checkout behaviour to measure in the demo. Keep the seat-hold duration open until demo data is available.
- Edge cases and failure scenarios
- Design system
- Remaining architecture decisions, including the database layout, Google sign-in implementation and seat release rules
- Security, performance, and testing requirements
- Detailed implementation roadmap
- Recover or regenerate the npm lockfile and install dependencies before running the application.

## Blockers

None. Product discovery is intentionally ongoing.

## Next step

Discuss movie duration, then continue through the remaining database modules before implementation approval.
