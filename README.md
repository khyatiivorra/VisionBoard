# The Art of Becoming

**A life intentionally designed, one beautiful step at a time.**

A personal life vision board, growth journal, goal tracker, and gentle habit sanctuary — with private cross-device **Supabase Cloud Sync** and offline **IndexedDB** caching.

## Live Website
https://khyatiivorra.github.io/VisionBoard/

## Cloud Sync Across Laptop & Phone
Click **Cloud Sign In** in the top navigation bar (or **Settings → Cloud Sync**) to create a private email/password account or sign in:
- All entries, goals, rituals, journal reflections, financial logs, and uploaded photos sync automatically to a private **Supabase Postgres** database (sanctuary_state) and **private Storage bucket** (sanctuary-media).
- Strict **Row-Level Security (RLS)** locks every row and image folder to your signed-in account (uth.uid()). Nobody else visiting the public page can see your data or photos.
- **IndexedDB** acts as an instant offline cache while travelling.
- Manual **Export / Import Full Backup (.json)** remains available anytime inside **Settings**.
