# CineBook Architecture

## Document status

- Project phase: Product discovery and initial setup
- Status: Next.js, PostgreSQL, and demo hosting selected
- Last updated: 16 December 2026

Next.js is the approved web framework for the first version.

The initial project uses the Next.js App Router with TypeScript and React.

## Architecture principles

- Technology must be selected only after the product requirements are sufficiently clear.
- Prefer the simplest design that reliably satisfies the approved requirements.
- Explain important technical choices in plain language, including their benefits, drawbacks, cost, and future limitations.
- Consider security, privacy, performance, reliability, accessibility, and maintainability before finalizing the architecture.
- Do not add services or infrastructure without a clear product need.

## Areas to define

- Application structure and major system parts
- Frontend and backend technologies
- Database and data model
- User authentication and authorization
- Movie, cinema, auditorium, showtime, seat, booking, and payment data
- Seat availability and temporary seat-hold behaviour
- API design
- Payment processing
- Ticket generation and notifications
- Security and abuse prevention
- Error handling, recovery, and monitoring
- Hosting, deployment, backups, and scaling
- Testing strategy

## Known technical constraint from product rules

### Authentication

- Customer authentication must use Google only in the current scope.
- The first successful Google authentication creates the CineBook customer account; later uses sign the customer in.
- CineBook must rely on Google's secure authentication flow and must never receive or store the customer's Google password.
- The specific authentication library and implementation approach have not yet been selected.

### Seat-category enforcement

The booking system must prevent one booking from containing seats from different seating sections. The exact enforcement points will be designed after the booking journey and system architecture are finalized.

### Booking data

CineBook manages the sample listings and seat availability for the first version. The storage and seat reservation design are open decisions.

## Technical decision record

### One application for the first version

CineBook will build and deploy the website and server-side booking logic together as one application. The website and booking logic can be organized separately within that application.

### PostgreSQL for booking data

PostgreSQL is the approved database for the first version. The Next.js server uses it to coordinate competing seat-hold requests and to save a group hold as one all-or-nothing operation.

### Online demo hosting

- Deploy the Next.js application on Vercel Hobby and run its server functions in Singapore (`sin1`).
- Host PostgreSQL on Neon Free in Singapore (`aws-ap-southeast-1`).
- A slower first request while the database wakes after inactivity is acceptable for the demo.
