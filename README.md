# DERIV PRO AI — v1.0 starter

A mobile-friendly Vite dashboard with six market-analysis categories, monitor-only strategy controls, a manual approval interface, public tick sampling, and a server-side Deriv OAuth 2.0 + PKCE starter.

## Important status

This release is a deployable starter, **not a production trading bot**:
- It can subscribe to public Deriv ticks when `VITE_DERIV_APP_ID` is configured.
- It calculates descriptive sample statistics for Even/Odd, Rise/Fall, Under/Over, Matches and Differs.
- Accumulator analysis is deliberately marked as requiring contract-specific barrier and payout information.
- Bots only monitor/arm; they do not buy contracts.
- The approval panel does not execute orders.
- The OAuth callback exchanges a code and stores the token in an encrypted, HttpOnly, Secure cookie. The starter does not yet expose trade endpoints or account balance data.

Do not advertise or assume a 90% win rate. Historical frequencies do not guarantee future outcomes.

## Deploy to Vercel

1. Import this GitHub repository into Vercel.
2. Framework preset: Vite (or Other); Build command `npm run build`; Output directory `dist`.
3. Deploy once to obtain the Vercel domain.
4. In Vercel > Project > Settings > Environment Variables, add:
   - `VITE_DERIV_APP_ID` — Deriv App ID used for public tick feed.
   - `DERIV_CLIENT_ID` — OAuth client ID / app ID shown in your Deriv developer registration.
   - `DERIV_REDIRECT_URI` — exact callback URL: `https://YOUR-VERCEL-DOMAIN.vercel.app/api/oauth/callback`
   - `SESSION_SECRET` — a long random secret (at least 32 characters).
5. Redeploy after adding variables.
6. In Deriv developer settings, register the exact callback URL above. Select only the scopes the app needs. The current starter requests `trade` only; do not enable payments.
7. Set the Deriv Website URL to the deployed homepage if the portal asks for it.

## OAuth notes

This starter uses Deriv's OAuth 2.0 Authorization Code flow with PKCE:
- Authorization endpoint: `https://auth.deriv.com/oauth2/auth`
- Token endpoint: `https://auth.deriv.com/oauth2/token`
- Callback: `/api/oauth/callback`
- PKCE verifier and state are stored in a short-lived HttpOnly cookie.
- Token exchange happens server-side.
- Access token is stored in an encrypted HttpOnly Secure cookie; it is not returned to JavaScript.
- Deriv access tokens expire; this starter does not implement automatic renewal. Re-authorize when needed.

Use the exact redirect URI in both Vercel and Deriv. A mismatch causes OAuth failure.

## Local development

Requires Node.js 20+.

```bash
npm install
npm run dev
```

The Vercel API routes require Vercel's runtime; for local API testing use `vercel dev` after installing the Vercel CLI. Never commit `.env` files.

## Next production milestones

Before enabling any order placement:
1. Add a server-side account/session endpoint using the encrypted token cookie.
2. Fetch and display account details from Deriv's authenticated API.
3. Implement proposal retrieval and verify contract terms, payout, stake, barriers, duration and currency.
4. Add a server-side purchase endpoint with CSRF protection, idempotency and strict risk checks.
5. Require a fresh, explicit user confirmation for every order, especially on live accounts.
6. Add persistent audit logs, rate limits, session logout/revocation and security review.
7. Backtest each strategy and run extensive demo testing. No win-rate guarantee.

## Security

Never commit access tokens, passwords, client secrets, or session secrets. Use Vercel environment variables. Keep the repository private if you do not want the source code publicly visible.
