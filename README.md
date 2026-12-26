# FIGHT IQ Europe MVP v2

## What's new
- European pilot product direction and club workspace
- English, German and Albanian interface labels
- Club profile with country and timezone settings
- Coach session management and session history
- Athlete roster with role and discipline
- Training program templates
- Illustrative monthly subscription tiers in EUR
- Local browser persistence and responsive mobile navigation

## Run
Extract the ZIP and open `index.html` in a modern browser. On Android Chrome, use **Add to Home screen**.

## Demo-only limitations
This build stores data in the current browser/device only. It has no live authentication, shared cloud database, secure invitations, Stripe payments, video hosting or production multi-user access. Pricing is illustrative and not a live offer. Do not enter sensitive or health data.

## Next engineering tasks
1. Provision Supabase development project and configure secrets outside the client.
2. Apply reviewed migrations and add automated Row Level Security tests for cross-club isolation.
3. Implement verified invitations and role management.
4. Implement Stripe Checkout, Billing Portal and verified idempotent webhooks.
5. Add GDPR workflows: privacy notice, consent, export, deletion, retention and processor agreements.
6. Conduct security, accessibility and localization QA before pilot launch.
