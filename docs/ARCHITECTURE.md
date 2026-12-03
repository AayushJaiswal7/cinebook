# CineBook Architecture

## Document status

- Project phase: Brainstorming and product discovery
- Status: Technology choices not yet made
- Last updated: 2 December 2026

No programming language, framework, database, hosting provider, payment provider, or other technology has been selected.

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

Framework, database, and hosting choices are open.
