# Movie Ticket Booking

A Pega-based application for browsing movies, selecting showtimes, choosing seats, and requesting/booking movie tickets.

## Application Details

- **Application Name:** Movie Ticket Booking
- **Application URL:** https://aoccbmzs.pegacea.net/prweb/app/Movie-ticket-request/
- **Platform:** Pega Platform (App Studio / Blueprint)

## Overview

This application allows users to:
- Browse currently showing movies
- View showtimes and theater locations
- Check seat availability and select seats
- Submit a ticket booking request
- Track the status of their booking through to fulfillment

## Core Case Types

| Case Type | Purpose |
|---|---|
| Movie Exploration | Browse and search available movies (by title, genre, etc.) |
| Showtime Browsing | View available showtimes for a selected movie |
| Showtime Selection | Choose a specific showtime and theater |
| Seat Viewing | View real-time seat availability for the selected showtime |
| Selection | Select specific seat(s) |
| Ticket Booking | Submit the ticket request for the selected movie/showtime/seats |
| Booking Intake | Capture and validate booking request details |
| Booking Management | Track and manage the lifecycle of a booking |
| Fulfillment Monitoring | Monitor ticket confirmation and delivery status |
| Notification | Send booking confirmation / status updates to the user |
| Resolution | Handle and close out any booking-related issues |

## Typical User Flow

1. **Movie Exploration** — User browses/searches for a movie.
2. **Showtime Browsing & Selection** — User views and picks a showtime/theater.
3. **Seat Viewing & Selection** — User checks seat map and picks seat(s).
4. **Ticket Booking / Booking Intake** — User submits the booking request.
5. **Booking Management / Fulfillment Monitoring** — System processes and tracks the booking.
6. **Notification** — User receives confirmation of their booked tickets.

## Getting Started

1. Log in to the application at the URL above.
2. From the App Studio case type list, select **Ticket Booking** (or **Movie Exploration** if starting from browsing).
3. Click **Create** to start a new case.
4. Follow the guided flow: select movie → showtime → seats → confirm booking.

## Notes

- This application was originally scaffolded from a generic template (previously named "Fraud Investigation") and has since been renamed and repurposed for movie ticket booking.
- Review case types periodically to remove any leftover/unused stages from the original template.
- Duplicate-looking case types (e.g., multiple "Resolution" or "Booking" entries) should be reviewed and consolidated as the app is refined.

## Support

For issues or enhancements, contact your Pega application administrator or the project owner.
