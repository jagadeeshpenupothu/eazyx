# EazyX Technologies Website

Astro + Decap CMS static website for EazyX Technologies.

The site reuses a working JSON-driven Astro architecture and Decap CMS workflow while the content foundation is being converted into a corporate technology website for EazyX Technologies.

## Commands

```bash
npm install
npm run dev
npm run build
```

## Structure

- `src/components` reusable interface sections
- `src/layouts` page shells and SEO defaults
- `src/pages` routes
- `src/data` structured JSON content for site settings, homepage, services, navigation, footer, contact, and theme
- `src/styles` global CSS and reusable utilities

Editable content is stored in `src/data/*.json` and exposed through Decap CMS at `/admin`.

## Content editing (`/admin`)

The site includes a Decap CMS admin panel at `/admin`.

- **Locally:** run `npm run dev` and `npx decap-server` in parallel, then open `http://localhost:4321/admin/`.
- **Production (Netlify):** enable Identity + Git Gateway, then invite editors.
