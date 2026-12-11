# Boolen Cafe

A responsive café ordering website with a customer menu and an authenticated staff dashboard.

## Files

- `index.html` - customer menu, cart, checkout, staff login, and live dashboard.
- `setup.sql` - creates the shared orders table and row-level security policies.
- `SETUP.txt` - Supabase and deployment instructions.

## Live setup

The site requires a Supabase project for shared, real-time orders. Add the Project URL and
public anon/publishable key to `index.html`, and run `setup.sql` in the Supabase SQL Editor.

Never place the Supabase service-role key or database password in frontend code.
