# ShoutBooth Pro — commercial release

Keep main and the live personal installation unchanged. Build and test in a separate Firebase project before migration.

## Critical release gate
The current README describes open read/write Firebase test rules expiring December 30, 2026, and a shared UI PIN. Neither is sufficient for commercial access control. Verify deployed rules, back up the existing database privately, and migrate both Mac and web clients together before enforcing new production rules. Never copy live guest photos into staging.

## Architecture
Firebase Auth for DJ accounts; organization membership and event-level authorization enforced by backend. Use separate event IDs and revocable public guest/display tokens. Server-side guest submission endpoint validates event status, rate limits, file size/type, and moderation state. Store private uploads separately; serve approved media through scoped access. Public display receives approved content only; requests remain private. No direct client writes to approval, billing or membership data.

## Billing
Stripe hosted Checkout and customer portal; verified webhook signatures, idempotent event processing, server-owned entitlements. Proposed plans: Starter $9.99/month, Professional $19.99/month, Business $39.99/month, single event $4.99. Pricing subject to approval and cost testing. Never collect card details directly.

## Event features
Create event, unique QR, configurable branding/logo/background, guest forms, request toggle, approval/reject/pin, photo rotation, screen and transparent Syphon overlay, event end/revoke, wedding templates, optional tips and consent-based contacts. Guest privacy notice and deletion/retention controls. Keep Mac app supported and add authenticated scoped sync.

## Release acceptance
Test cross-tenant isolation, expired links, unauthorized approval attempts, malicious uploads, spam, webhook replay, reconnect, queue ordering, screen rotation, Mac/Syphon output, mobile accessibility, slow venue networks and long-running events. Require signed/notarized Mac installer, rollback, monitoring, support and privacy/terms before paid launch.

Status: specification only; no production deployment, billing activation or database changes.
