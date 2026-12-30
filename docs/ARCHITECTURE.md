# CineBook Architecture

## Document status

- Project phase: Product discovery and initial setup
- Status: Demo architecture approved in part. Only the initial Next.js files are in place.
- Last updated: 26 December 2026

## How the demo will work

The customer's browser talks to one Next.js application on Vercel. That application serves the website and handles booking requests. Its server uses PostgreSQL on Neon as the shared record of seat availability for each showtime.

CineBook manages its own sample movies, theatres, showtimes and seats. Delhi is the first confirmed city. The demo needs no live connection to a theatre or ticketing platform. Neon hosts the database. CineBook controls which demo seats can be held or booked.

### From browsing to a temporary hold

1. Guests choose a supported city and browse by movie or theatre. Both paths lead to a date, a showtime and its seat map.
2. Customers sign in with Google before selecting seats unless they are already signed in. They can choose seats from one section per booking.
3. Selecting seats does not reserve them. When the customer clicks **Continue**, the browser asks the Next.js server to hold the whole selection for that showtime.
4. The server uses PostgreSQL to check and claim the seats in one operation. The displayed map may already be out of date. If two customers request F7 for the same show, at most one can hold it. If the other customer requested F7 and F8 together, that attempt holds neither seat. The customer can revise the selection.

The hold duration, cancellation and release rules, and steps from a hold to a confirmed booking remain open. See the [product requirements](PRODUCT-REQUIREMENTS.md) for the approved journey and [progress](PROGRESS.md) for implementation status.

## Architecture principles

- Technology must be selected only after the product requirements are sufficiently clear.
- Prefer the simplest design that reliably satisfies the approved requirements.
- Explain important technical choices in plain language, including their benefits, drawbacks, cost, and future limitations.
- Consider security, privacy, performance, reliability, accessibility, and maintainability before finalizing the architecture.
- Do not add services or infrastructure without a clear product need.

## Areas to define

- Internal organization of the Next.js application
- Database tables and relationships
- Google sign-in implementation and user permissions
- Movie, cinema, auditorium, showtime, seat, booking, and payment data
- How PostgreSQL enforces competing holds and how holds expire or are released
- API design
- Payment processing
- Ticket generation and notifications
- Security and abuse prevention
- Error handling, recovery, and monitoring
- Deployment process, backups, and scaling
- Testing strategy

## Known technical constraint from product rules

### Authentication

- Customer authentication must use Google only in the current scope.
- The first successful Google authentication creates the CineBook customer account; later uses sign the customer in.
- CineBook must rely on Google's secure authentication flow and must never receive or store the customer's Google password.
- The specific authentication library and implementation approach have not yet been selected.

### Seat-category enforcement

The booking system must prevent one booking from containing seats from different seating sections. The exact enforcement points will be designed after the booking journey and system architecture are finalized.

## Technical decision record

### One application for the first version

CineBook will build and deploy the website and server-side booking logic together using the Next.js App Router, TypeScript and React. The website and booking logic can be organized separately within that application.

### PostgreSQL for booking data

PostgreSQL is the approved database for the first version. The Next.js server uses it to coordinate competing seat-hold requests and to save a group hold as one all-or-nothing operation.

### Theatre listings

For the first version, CineBook stores each theatre location as an independent record with its full display name. The name can include the chain name. There is no separate theatre chain table.

Each theatre has a custom ID based on its city, PIN code and locality. The exact format and how to distinguish theatres that share these details are still under discussion.

### One custom seating layout per screen

Each screen has one custom layout for all its shows. It can have aisles, gaps and rows of different lengths. The layout defines where seats are located and which section each seat belongs to. Seat availability is tracked separately for each showtime.

### Movie management design

The working schema uses `movies`, `genres`, `movie_genres`, `languages` and `movie_versions`. Movies store cast and crew as lists of names. Genres connect to movies through `movie_genres`. Each movie version references a movie and an audio language and records its 2D or 3D format. Screens record their technology separately, such as Standard, IMAX or 4DX.

Shows reference a movie version and a screen. The proposed optional `subtitle_language_id` on shows references languages. Validate version and screen compatibility before scheduling.

Customer visibility is calculated from active movies and eligible shows within the five-day IST window. Admin scheduling can extend beyond that window. Release date limits show dates, and eligible advance shows can be booked before release. Movie availability is city-specific.

Store certification on `movie_versions` so different versions can carry different certifications. Duration handling and exact compatibility rules remain open for discussion.

The working column proposal is listed below for continued review. IDs reference the corresponding tables where indicated.

| Table | Proposed columns |
|---|---|
| movies | id, title, description, release_date, original_language_id, cast_members, directors, producers, writers, poster_url, banner_url, trailer_url, is_active, created_at, updated_at |
| genres | id, name, is_active, created_at, updated_at |
| movie_genres | movie_id, genre_id |
| languages | id, name, language_code, is_active, created_at, updated_at |
| movie_versions | id, movie_id, language_id, format, certification, duration_minutes, is_active, created_at, updated_at |

Use text lists for cast and crew names. The movie and genre pair is unique. Movie version combinations are proposed to be unique by movie, language and format, subject to the decision on multiple cuts. Duration placement and supported certification values still need review.

### Online demo hosting

- Deploy the Next.js application on Vercel Hobby and run its server functions in Singapore (`sin1`).
- Host PostgreSQL on Neon Free in Singapore (`aws-ap-southeast-1`).
- A slower first request while the database wakes after inactivity is acceptable for the demo.
