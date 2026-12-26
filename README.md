# xemiy — Design Portfolio

The portfolio site for my graphic design and visual work: branding, social media campaigns, print and digital design. Visitors can browse projects, like the ones they enjoy and book a design session; I manage everything from a private admin panel.

## Features

- **Work gallery:** a project grid with a page for each project (`/work`, `/work/[slug]`).
- **Bookings:** a booking form (`/book`) that stores enquiries for the admin panel.
- **Likes:** visitors can like projects; counts are tracked per project.
- **Admin panel** (`/admin`), behind a password login with a signed session:
  - create, edit and delete projects, with image uploads to Cloudinary;
  - view bookings and likes, with summary stats.
- **Motion:** page transitions and scroll animations with GSAP, Framer Motion and Lenis smooth scrolling, plus Three.js elements via React Three Fiber.
- **SEO:** page metadata with Open Graph tags, a generated sitemap, robots rules and a web manifest.

## Stack

Next.js 15 (App Router) · React 19 · TypeScript · Tailwind CSS · shadcn/ui · Supabase (Postgres) · Cloudinary · GSAP · Framer Motion · React Three Fiber

## Run it locally

```bash
npm install
npm run dev
```

Create `.env.local` with:

```
NEXT_PUBLIC_SITE_URL=http://localhost:3000
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
SUPABASE_SERVICE_ROLE_KEY=...
CLOUDINARY_CLOUD_NAME=...
CLOUDINARY_API_KEY=...
CLOUDINARY_API_SECRET=...
ADMIN_PASSWORD=...
ADMIN_SECRET=...
```

The database tables are in `supabase/` (`schema.sql`, `admin.sql`, `likes.sql`); run them in your Supabase project's SQL editor.

## Contact

Instagram: [@xemiy_07](https://www.instagram.com/xemiy_07)
