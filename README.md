# Boolen Cafe

A responsive café ordering website with a customer menu and a role-protected staff dashboard.

## Files

- `index.html` - customer menu, cart, checkout, staff login, and live dashboard.
- `setup.sql` - creates the shared orders table and row-level security policies.
- `SETUP.txt` - Supabase and deployment instructions.

## Live setup

The site requires a Supabase project for shared, real-time orders. Run `setup.sql`, create
a staff user with the `app_metadata.role = staff` claim, then add the Project URL and public
anon/publishable key to `index.html`. See `SETUP.txt` for the secure setup and verification.

Order pricing and totals are calculated server-side by the database function. Row-level
security restricts order data to staff. Never place the Supabase service-role key or database
password in frontend code. The static menu remains visible before configuration, but checkout
and staff sign-in are deliberately disabled until Supabase is connected.
