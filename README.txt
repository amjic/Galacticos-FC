GALACTICOS FC - Vercel deployment package

This package contains the current static HTML prototype as index.html.

To deploy using Vercel:
1. Extract this ZIP on your computer.
2. In Vercel, choose Add New -> Project.
3. On the New Project page, use the "Deploy" flow for a folder upload if available, or create a GitHub repository and upload index.html and vercel.json.
4. Framework Preset: Other. Build Command: leave empty. Output Directory: leave empty or use ./ as prompted.
5. Deploy.
6. After deployment, add galacticosfc.se under Project -> Settings -> Domains.

Important: This is a static prototype package. Do not treat its admin/authentication features as production-ready until Supabase login, database writes, storage, and access controls have been independently tested. Never put Supabase service_role keys in browser code.
