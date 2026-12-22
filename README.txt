# ShopoNova 2.0 (initial rebuild package)

## Files
- `index.html` — customer storefront, retains the existing Supabase project connection.
- `admin.html` — separate Supabase-authenticated admin page for product management and order overview.

## Deploy
Upload both files to the root of the existing `ShopoNova` GitHub repository and commit to the publishing branch. Keep the filenames exactly as shown.

## Admin access
Open `/admin.html` and sign in with an administrator user that already exists in Supabase Auth. Do not use a service-role key in browser code.

## Important compatibility note
The admin page uses the existing `products` fields confirmed in the old storefront (`id`, `name`, `description`, `price`, `mrp`, `category`, `image_url`, `is_active`) and the order fields referenced by the existing customer account (`order_id`, `total_amount`, `status`, `created_at`, `phone`). If your live schema or RLS policies differ, the page will show the Supabase error rather than silently changing your database.

No SQL migration is included because this first pass does not create or alter tables.
