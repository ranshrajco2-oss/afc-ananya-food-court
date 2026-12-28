AFC TWO-APP RELEASE

Customer pages (public):
- index.html (Home)
- menu.html
- offers.html
- cart.html
- track-order.html
- reviews.html
- contact.html

Private admin page: admin.html (Supabase login required). Do not add an Admin link to customer navigation.

Deployment: upload all files to the ROOT of the existing GitHub repository connected to Vercel, replacing the matching HTML files. Keep the existing Supabase project and database.

Important: this package keeps the existing customer app logic and database integration. It separates the visible customer pages by URL, while retaining the shared app markup/scripts in each page so cart, ordering, and tracking functions continue to work. Admin access remains on its separate URL and must continue to be protected by Supabase Auth and RLS.

IMPORTANT: Upload the extracted HTML/TXT files directly to the repository root. Do not upload the ZIP file. The customer pages use separate URLs and show one page section at a time. Admin is at /admin.html and requires Supabase login.
