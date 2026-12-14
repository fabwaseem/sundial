# Sundial

Marketing website for Sundial Lands, a land-selling business. It has a landing page, an about page, a contact page, a property evaluation page and a blog powered by Sanity.

## Pages

- Home: hero form (state, county, APN) that opens the evaluate page, plus how it works, stats, FAQ and newsletter sections
- About and Contact
- Evaluate: a property evaluation form with a US state and county selector
- Blog: posts, categories and authors stored in Sanity and rendered with Portable Text
- `/studio`: the Sanity Studio embedded in the app for editing blog content

The evaluate and contact forms are front-end only. They are not connected to a backend or an email service yet.

## Tech stack

Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, Radix UI, Embla Carousel, Sanity (`next-sanity`).

## Quick start

```bash
git clone https://github.com/fabwaseem/sundial.git
cd sundial
npm install
npm run dev        # http://localhost:3000
```

Open `/studio` to edit blog content once the Sanity variables below are set.

## Environment variables

| Name | Purpose |
| --- | --- |
| `NEXT_PUBLIC_SANITY_PROJECT_ID` | Sanity project ID |
| `NEXT_PUBLIC_SANITY_DATASET` | Sanity dataset name |
| `NEXT_PUBLIC_SANITY_API_VERSION` | Sanity API version date |

## Deploy

Deploy as a standard Next.js app (Vercel works well) with the Sanity variables set.

Built by [Waseem Anjum](https://fabwaseem.com).
