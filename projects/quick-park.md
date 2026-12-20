[← Venkatesan’s projects](https://github.com/Venkat-3010#selected-projects)

# Quick Park

**How do you keep two drivers from booking the last space?**

Quick Park is a parking backend for drivers and facility operators. I built the booking API, pricing rules and background processing. The service is in testing, with payments in test mode. The source is private.

**Tech stack** · TypeScript, Node.js, Fastify, PostgreSQL, PostGIS, Azure Service Bus, Docker Compose, GitHub Actions

![Quick Park verification report showing the results of the backend build and tests](../assets/quick-park.png)

*Report compiled from a successful GitHub Actions run and the test cases at that revision.*

## One space, two requests

Both drivers can see the same available space before either taps Reserve. A check on the phone goes stale almost immediately. Even the server can make the same mistake if two requests count available spaces before either saves a booking.

I moved the decision into a PostgreSQL transaction. The API locks the facility row, counts overlapping bookings for the requested vehicle category and checks the facility’s reserved capacity. The count includes unexpired holds, confirmed bookings and vehicles already checked in.

If capacity remains, the API creates a hold and records the tariff used to price it. The second request waits for the first transaction to finish. When it gets the lock, it sees the new hold.

## A retry is a different problem

A driver can lose their connection after the server saves a booking. Sending the same request again should recover the first result. I store a request fingerprint and the response under an idempotency key scoped to the user.

| What the API receives | What happens |
| --- | --- |
| A second driver requests the last space for the same period | The existing hold counts against capacity. The API returns a conflict. |
| The first driver retries with the same key and request | The API returns the saved response. |
| The first driver reuses the key with different details | The API rejects the changed request. |

## What I tested

The integration test sends two overlapping requests in parallel for a single available space. It checks for **one HTTP 200 and one HTTP 409** regardless of which request finishes first. Separate tests cover changed tariffs, refunds and retries for background jobs.

The facility lock makes the booking rule easy to reason about. It also makes unrelated reservations at a busy facility wait for each other. I’d measure lock wait times before considering a narrower lock per vehicle category.

[Next project · ConstructaIQ](constructaiq.md)
