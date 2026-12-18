# JC's Elite Lead Generator

Mobile-friendly PWA starter for JC's Elite Property Maintenance. It searches public web results for likely requests for handyman/property-maintenance help, assigns a simple transparent score, deduplicates results per account, and stores leads in Supabase.

## What works in this starter
- Mobile-friendly dashboard and add-to-home-screen manifest.
- Supabase email magic-link sign-in UI.
- Manual searches using Brave Search API through a Supabase Edge Function (API key stays server-side).
- Heuristic lead scoring and saved lead status pipeline.
- Owner-scoped database policies (`user_id = auth.uid()`).

## Not yet included
- Scheduled daily searches / push or email notifications. Those are the next deployment steps after the accounts and credentials are created.
- Automatic extraction of phone numbers or private contact details. The app stores public source links and snippets; verify the original post and use the contact method the poster provides.
- This is a source package, not a deployed/live website. It cannot search until configured with your own keys and hosted.

## Accounts and setup
1. Create a Supabase project at https://supabase.com and verify your email-auth provider is enabled.
2. Run `supabase/schema.sql` in the Supabase SQL Editor.
3. In Supabase project settings, copy the Project URL and anon/publishable key. Put them in `SUPABASE_URL` and `SUPABASE_ANON_KEY` in `public/index.html`.
4. Create a Brave Search API account at https://api-dashboard.search.brave.com and create an API key. Brave's current Search API pricing page lists $5 per 1,000 requests and $5 monthly Search credits; API activation requires a payment method. Verify current terms before adding funds.
5. Install the Supabase CLI, link your project, then deploy the Edge Function:
   `supabase functions deploy search-leads`
6. Set server secrets (never put the service-role key or Brave key in the browser):
   `supabase secrets set BRAVE_SEARCH_API_KEY=YOUR_KEY SUPABASE_URL=YOUR_PROJECT_URL SUPABASE_SERVICE_ROLE_KEY=YOUR_SERVICE_ROLE_KEY`
7. Host the contents of `public/` on a static host using HTTPS. Open the URL on iPhone and choose Share → Add to Home Screen.
8. Sign in with the email address you use for the business. Supabase will send a magic link.

## Search behavior
Searches use phrases such as “looking for a handyman”, “need a handyman”, “recommend a handyman”, “need drywall repair”, and local property-maintenance requests. Results are candidates, not verified customers. The scoring rules reward request language and North Alabama references while penalizing job listings, contractor directories, and service-provider advertisements.

## Daily automation and notifications
After the manual version is connected and tested, schedule the Edge Function with Supabase Cron and add an email/push provider. The scheduled function must be protected with a dedicated cron secret and an owner user ID; do not expose either in the browser. Supabase Cron supports recurring jobs and can invoke Edge Functions over HTTP: https://supabase.com/docs/guides/cron
