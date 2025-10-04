<<<<<<< HEAD
# YT Thumb

Paste any YouTube link → Instantly see thumbnails. Next.js 14 App Router + Tailwind CSS + Framer Motion. LocalStorage-based auth by default, optional MongoDB backend.

## Quickstart

1. Install dependencies

```bash
npm install
```

2. (Optional) Enable backend auth + history
- Copy `.env.example` to `.env.local` and fill values:
```
MONGODB_URI=mongodb+srv://<user>:<pass>@cluster.mongodb.net
JWT_SECRET=<a long random string>
NEXT_PUBLIC_ENABLE_BACKEND=true
```

3. Run the dev server

```bash
npm run dev
```

4. Open http://localhost:3000

## Notes
- If NEXT_PUBLIC_ENABLE_BACKEND is false, the app uses localStorage auth only.
- When enabled, auth uses httpOnly cookies and MongoDB via Mongoose.
- oEmbed endpoint is used to fetch video title and channel without API keys.

---

## Admin Panel (Quick Guide)

- Admin Login URL: http://localhost:3000/admin/login
- Admin Dashboard: http://localhost:3000/admin
- Default Credentials (configurable):
  - Email: admin@example.com
  - Password: admin123
- Change credentials: edit `.env.local` keys and restart the dev server:
  - NEXT_PUBLIC_SHARED_EMAIL=...
  - NEXT_PUBLIC_SHARED_PASSWORD=...

For a full step-by-step guide, see ADMIN.md.
=======
# thumbnail
this is link to thumbnail downloader 
>>>>>>> b3c7449e7456f387c7412505c3909019c14603a3
