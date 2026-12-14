# Galacticos FC – website redesign

This package is a visual redesign of the existing Galacticos FC website. It retains the existing page IDs, legacy interactions, Supabase client configuration, database-connected modules, player/match/statistics rendering and admin forms.

## Included
- Official Galacticos FC crest supplied for this redesign (`assets/galacticos-official-crest.png`).
- Responsive black / ivory / gold visual system with motion, hover states, scroll reveals and a progress indicator.
- Existing public areas: home, Galacticos TV, matches, squad, player profile, statistics, sponsors and about.
- Existing admin area and data-entry workflows.
- Password reset request and password-update UI using Supabase Auth.

## Deploy
Upload the contents of this folder to the connected GitHub repository's production branch (replace the current `index.html` and add the `assets` folder). Vercel should build a new deployment automatically.

## Important configuration
In Supabase Authentication → URL Configuration, set the Site URL to `https://galacticosfc.se` and allow `https://galacticosfc.se/**` as a Redirect URL (and `https://www.galacticosfc.se/**` if that hostname is also used). The reset flow depends on these allow-list entries and a working HTTPS certificate.

No service-role key is included. The browser continues to use the project's publishable key and relies on database RLS/admin policies.
