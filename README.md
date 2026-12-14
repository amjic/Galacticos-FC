# GALACTICOS FC – Website Redesign v2

This version keeps the existing Supabase-connected club data and administration flows while refining the public experience.

## Deployment
- Vercel Root Directory: `galacticosfc-redesign-v2`
- Framework Preset: `Other`
- Build Command: leave empty
- Output Directory: leave empty (or `.` if Vercel requires a value)
- Install Command: leave empty

## Included
- `index.html` – public site and administration UI
- `assets/galacticos-official-crest.png` – official club crest
- `vercel.json` – static-site routing configuration

Sponsor records now support `opening_hours`. The Supabase migration `add_sponsor_opening_hours` adds this nullable text column to `public.sponsors`. Populate each sponsor's website, address, opening hours, phone and email through the admin sponsor form. Unknown opening hours are intentionally not invented.

The language switcher supports Swedish, English, Arabic (RTL) and Somali. Dynamic content is retranslated after render; the previous option-update observer loop has been removed.
