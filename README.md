# BostonX Marketing Website

Premium multi-page website for BostonX Marketing, a digital growth agency focused on ads, social media, websites, landing pages, SEO, AEO, and commercial video.

## Tech Stack

- Next.js App Router
- React
- TypeScript
- Tailwind CSS
- Framer Motion
- Lucide React icons

## Run Locally

```bash
pnpm install
pnpm dev
```

Open `http://localhost:3000`.

## Project Structure

- `app/` - page routes, metadata, and global styles
- `components/` - reusable UI components
- `data/services.ts` - service content used across cards, pages, form dropdowns, and footer links
- `data/faqs.ts` - FAQ content
- `data/caseStudies.ts` - work page and homepage work previews
- `data/insights.ts` - insights page content
- `public/logo-bxm.png` - transparent BostonX Marketing logo asset

## Editing Services

Update `data/services.ts`. Each service controls:

- service card content
- dynamic service detail route at `/services/[slug]`
- contact form service dropdown
- footer service links

Keep slugs stable if URLs are already shared.

## Editing FAQs

Update `data/faqs.ts`. The FAQ page automatically groups categories and supports search/filter UI.

## Updating Contact Details

Update `data/contact.ts` for:

- email
- Facebook URL
- Instagram URL

## Enquiry Form Notes

This Hostinger shared-hosting version is a static export. It does not use Node.js API routes.

By default, the contact form opens the visitor's email app with a prepared message to `team@bostonxmarketing.com`.

If you want to connect an external form service later, set:

```bash
NEXT_PUBLIC_CONTACT_FORM_ENDPOINT=https://your-form-endpoint.example.com
```

The project will still build if no environment variable is set.

Future backend additions can save leads to a CRM or Google Sheet, trigger WhatsApp notifications, and add spam protection.

## Deploy

For Hostinger shared hosting, build a static export and upload the contents of `out/` to `public_html`.

```bash
pnpm build
```
