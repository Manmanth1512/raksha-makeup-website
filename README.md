# Raksha Patidar Makeup Artist

Luxury bridal makeup artist website built with Next.js 15, TypeScript, Tailwind CSS, Framer Motion, shadcn-style UI primitives, and Lucide Icons.

## Features

- Mobile-first premium bridal beauty homepage
- Dedicated About, Services, Portfolio, and Contact pages
- Hero image carousel, animated counters, masonry gallery, lightbox, before/after slider, testimonial carousel, FAQ accordion, booking form validation
- SEO metadata, Open Graph, LocalBusiness / BeautySalon / ProfessionalService structured data
- Dynamic `sitemap.xml`, `robots.txt`, and Instagram API route with fallback data
- Floating WhatsApp CTA with pre-filled consultation message

## Local Development

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

## Instagram Setup

The site ships with polished placeholder Instagram content. To fetch live posts, add these environment variables in `.env.local` and on Vercel:

```bash
INSTAGRAM_ACCESS_TOKEN=your_graph_api_token
INSTAGRAM_USER_ID=your_instagram_user_id
NEXT_PUBLIC_SITE_URL=https://your-domain.com
```

## Deploy To Vercel

1. Push the repository to GitHub.
2. Import the project in Vercel.
3. Set `NEXT_PUBLIC_SITE_URL` to the production domain.
4. Add Instagram env vars if live Instagram posts are required.
5. Deploy.

Vercel will automatically optimize Next.js routing, images, fonts, static rendering, and serverless routes.
