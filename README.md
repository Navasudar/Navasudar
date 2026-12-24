# நவசுடர் — செம்பை முருகானந்தம்

தமிழ் எழுத்தாளர் தனிப்பட்ட இலக்கிய இணையதளம். Production: https://navasudar.vercel.app

## அமைப்பு
- Supabase project: `navasudar-db` (Mumbai / ap-south-1)
- Project ref: `quuyyqyngogitnbbzqer`
- Database: `posts`, `admin_users`, `media_assets`, `site_settings`
- Storage bucket: `navasudar-media`
- Row Level Security enabled on all public tables.
- Public visitors can read published posts and public media. Only user IDs in `admin_users` can create/update/delete posts and manage uploads.
- Frontend uses the Supabase publishable key only. Never add a secret/service_role key to browser code.

## Admin activation
1. Add the author's email as an Auth user in Supabase Dashboard (Authentication > Users; invite/create user).
2. After the user signs in once, copy their Auth user UUID.
3. In SQL Editor run: `insert into public.admin_users(user_id) values ('AUTH-USER-UUID');`
4. Admin page: https://navasudar.vercel.app/admin.html

The admin page supports email OTP sign-in, drafts, publishing, editing/deleting posts, and uploading media to Storage.

## Content categories
poem, short_story, essay, criticism, contemporary_thought, debate, other.

## Notes
- Author designation is intentionally omitted until its exact official wording is confirmed.
- Author's own photograph, two logos, social links, verified biography, awards, and books should be added when supplied/confirmed.
- No family background is included in public copy.
