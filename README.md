# Clinical Forge

A private personal clinical-learning workspace built as a static site and backed by Supabase Auth and PostgreSQL.

## Features
- Email/password account registration and sign-in
- Personal clinical topic library with source/version/review metadata
- Structured case simulation records
- De-identified personal clinical logbook
- Guidelines reference library
- Personal study notes
- Search, create, edit and delete for each collection

## Privacy and safety
The repository contains only frontend source code. Clinical records are stored in Supabase, not in GitHub. Every record is scoped to the authenticated user's UUID and protected by row-level security (RLS). The frontend uses a Supabase publishable key only; never place a service-role or secret key in browser code.

Do not enter patient names, addresses, hospital numbers, photographs or other identifying details. This is a learning workspace, not a clinical decision-support system. Verify clinical information against current local protocols and use appropriate senior supervision.

## Deployment
A GitHub Actions workflow in `.github/workflows/pages.yml` deploys the repository to GitHub Pages on pushes to `main`. In the repository, enable **Settings → Pages → Build and deployment → Source: GitHub Actions** if Pages is not already enabled.

## Supabase setup
Project URL and publishable key are configured in `index.html`. In Supabase Authentication → URL Configuration, set the Site URL to the deployed GitHub Pages URL and add that URL (including its trailing slash) to the Redirect URLs allow-list. Configure email confirmation and SMTP according to your preferred security and delivery settings.

## Local preview
Open `index.html` from a local static server (for example, VS Code Live Server). Browser authentication redirects require the URL to be allowed in Supabase Auth settings.
