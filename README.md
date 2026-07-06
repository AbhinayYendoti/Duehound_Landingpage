# Duehound — Landing Page

Waitlist landing page for Duehound: automated, polite invoice chasing for freelancers.

**Live goal:** validate demand and collect early-access signups. No payments in this phase.

## Stack

- Single static `index.html` — no build step, no framework. Deploy anywhere (Vercel, Netlify, GitHub Pages).
- **Supabase** backend: `waitlist_signups` table (RLS locked) + `subscribe` Edge Function.
- **Resend** for the welcome email, sent by the Edge Function.

## How signups work

The waitlist forms POST to the Supabase Edge Function `subscribe`, which validates the email, stores it in `waitlist_signups`, and sends a branded welcome email via Resend. Duplicates are treated as success. An email-send failure never loses the signup.

The payload also carries a `plan` field (`free` / `pro` / `founding`, or `null`): the last pricing-card CTA the visitor clicked before signing up. It's an interest signal inferred from the click, not an explicit choice — visitors who scroll straight to the form have `plan = null`.

The Supabase URL and anon key are embedded in `index.html` — the anon key is safe to expose by design (RLS blocks all direct table access).

## Deploy (Vercel)

Import this repo in Vercel — no configuration needed; it serves `index.html` as a static site.

## Edge Function secrets (Supabase → Edge Functions → Secrets)

| Secret | Purpose |
|---|---|
| `RESEND_API_KEY` | Required for welcome emails; without it signups are stored but no email sends |
| `RESEND_FROM` | Sender, e.g. `Duehound <hello@yourdomain.com>` — defaults to `onboarding@resend.dev` (test mode: only delivers to the Resend account owner) |
| `RESEND_REPLY_TO` | Reply-to address — defaults to abhinayyendoti@gmail.com |

## Viewing signups

Supabase Dashboard → Table Editor → `waitlist_signups`. The `plan` column shows which pricing card each signup clicked (`free` / `pro` / `founding`, empty if they went straight to the form).
