# CineBook Product Requirements

## Document status

- Project phase: Brainstorming and product discovery
- Status: Living document
- Last updated: 26 December 2026

This document records only approved product decisions. Ideas under discussion must not be treated as requirements until the product owner approves them.

## Product overview

CineBook is a movie ticket booking web application.

The detailed product vision, target users, business objectives, and complete feature set have not yet been finalized.

## Finalized first-version data scope

CineBook manages its own sample movies, theatre listings, showtimes, and seat availability. Bookings in the first version are for demonstration.

## Finalized discovery and booking journey

### City selection

- Customers manually select a city before browsing movies or theatres.
- Customers choose from a predefined list of cities supported by CineBook; only cities in this list are available for browsing.
- CineBook remembers the selected city for future visits on the same browser or device.
- The selected city remains visible in the application header, where the customer can change it at any time.
- If no saved city is available, CineBook asks the customer to select one before showing city-specific movies or theatres.
- CineBook will focus on selected major cities in India.
- Delhi is CineBook's first launch city and the only confirmed entry on the launch city list.
- Exact-location features are outside the planned scope. CineBook will not request a customer's GPS location, find theatres based on proximity, or calculate the distance to a theatre.

### Browse by movie

1. The customer selects the Movies browsing option.
2. CineBook shows movies available in the selected city.
3. The customer selects a movie and date.
4. CineBook shows theatres and showtimes for that movie.
5. The customer selects a showtime.
6. CineBook displays the seat map for that specific show.
7. The customer selects seats from one seating section and continues with the booking.

### Browse by theatre

1. The customer selects the Theatres browsing option.
2. CineBook shows theatres available in the selected city.
3. The customer selects a theatre and date.
4. CineBook shows movies and showtimes at that theatre.
5. The customer selects a showtime.
6. CineBook displays the seat map for that specific show.
7. The customer selects seats from one seating section and continues with the booking.

### Seat-map requirement

Each screen has one custom seating layout for all its shows. The layout can include aisles, gaps and rows of different lengths.

The seat map must show the seating sections or categories, such as Standard, Premium, and VIP, and allow the customer to select seats in one section. Seat availability is tied to the selected showtime.

## Finalized account access

### Google authentication only

- Google is the only approved customer sign-up and login method in the current scope.
- CineBook uses one Google authentication action: it creates a CineBook account on the customer's first successful use and signs the customer in on later visits.
- CineBook will not provide email-and-password registration, phone-number or OTP login, or other social-login providers in the current scope.
- CineBook must never ask for or store the customer's Google password.

### Guest browsing and sign-in point

- Customers may select a city and browse movies, theatres, dates, and showtimes without signing in.
- Google sign-in is required immediately before a customer begins selecting seats.
- A customer who is already signed in proceeds directly to seat selection.

## Finalized business rules

### Temporary seat holds

- CineBook attempts to hold the selected seats when the customer clicks **Continue**.
- A hold covers all selected seats together. If any seat is unavailable, the attempt holds none of them and the customer can revise the selection.
- If customers compete for the same seat at the same showtime, at most one hold succeeds for that seat.

### One seating section per booking

A single booking may contain seats from only one seating section or class, such as Standard, Premium, or VIP.

Examples:

- Four Standard seats in one booking: Allowed
- Three Premium seats in one booking: Allowed
- Two Standard seats and one Premium seat in one booking: Not allowed

If a customer wants seats in different sections, they must make separate bookings and complete separate payments.

When a customer has already selected seats in one section and attempts to select a seat in another section, CineBook should not silently remove the existing selection. The recommended interaction is to explain the restriction and let the customer either keep the current seats or clear them and switch sections. The exact wording and interaction remain to be finalized as part of the user journey and design work.

### Movie catalogue and booking window

- Show movies on one page. Movies with eligible shows in the selected city appear first. Active upcoming movies without eligible shows appear at the bottom.
- Customers can search for upcoming movies. Released movies without eligible shows in the selected city are hidden from the catalogue and search. Administratively inactive movies are hidden.
- Show all active upcoming movies without a fixed look-ahead limit.
- Customers can see and book eligible shows for five calendar dates, including today, using IST. The window moves forward at midnight IST.
- Advance booking is allowed when a show falls within the window, even before the movie's release date. Shows cannot be scheduled before the movie's release date. Admins can schedule shows beyond the customer window.
- Sold-out scheduled shows remain visible with a sold-out message.
- Cast and crew are displayed as names only.

### Screening information

- Movie presentation format and auditorium technology are tracked separately. Subtitles are specified per show.
- Display the certification applicable to the selected movie version.

## Product decisions still required

- Product vision and objectives
- Target customers and which sample Delhi theatre listings to include
- User roles
- Core features and boundaries
- Complete booking journey
- Seat-hold duration and how to evaluate a shorter timer using observed checkout behaviour
- Payment, cancellation, and refund rules
- Cinema, movie, show, and seat-management rules
- Notifications and ticket delivery
- Edge cases and failure behaviour
- Legal, privacy, and accessibility requirements

## Change rule

Add a requirement to this document only after the product owner has approved it. Keep unapproved ideas in the conversation until they are accepted or rejected.
