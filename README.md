# SkyBridge Ticketing Platform — Case Study

High-traffic event ticketing system that handled **28,000+ bookings** at **99.9% uptime** during peak hours.

## Context
Facilities Services needed a ticketing engine capable of absorbing sharp traffic spikes for large events while maintaining real-time seat/row availability and secure payment processing.

## Challenge
- Ticket inventory must be accurate in real time across concurrent buyers.
- Peak-hour traffic could exhaust database connections and degrade UX.
- Payment flow required reliable, auditable transaction handling.

## Architecture & Stack
- **Backend:** Laravel 13, PHP 8.5, RESTful APIs
- **Database:** MySQL 9.7 with normalized schema, query tuning, and row-level consistency
- **Caching/Queue:** Redis for session/cache and queue workers
- **Payments:** Secure gateway integration
- **Deployment:** Docker, Linux/Nginx, CI/CD with GitHub Actions

## Outcomes
- 28,000+ bookings processed
- 99.9% uptime during peak hours
- Real-time ticket availability with sub-second consistency
- Audit-ready transaction and booking logs

## Live Product
[https://facilitiesservices.sa/welcome](https://facilitiesservices.sa/welcome)

---
*Client project. Source code is proprietary and not publicly available.*
