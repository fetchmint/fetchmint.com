# fetchmint.com

<p align="center">
  <img src="./public/favicon.svg" alt="Fetchmint logo" width="96" height="96">
</p>

The corporate website for [Fetchmint](https://fetchmint.com), the freelance consulting company of Kristof Schockaert.

Fetchmint provides technical consulting and AI-native development for Microsoft Power Platform and Dynamics 365 Sales, Marketing, Customer Service and Field Service. The site presents its service areas, delivery approach and consultant profile on a focused single page.

## Highlights

- Responsive, accessible single-page design
- Light and dark themes that follow the visitor's system preference
- Fetchmint's green and navy visual identity
- Canonical metadata, Open Graph data, robots policy and sitemap
- Permanent redirects from `www.fetchmint.com` and the production `vercel.app` hostname to the apex domain
- Static output with no runtime services or environment variables

## Stack

- [Astro](https://astro.build/) for the static site
- [Tailwind CSS](https://tailwindcss.com/) through its Vite integration
- Self-hosted Roboto and Roboto Mono font packages
- GitHub for source control and Vercel for continuous deployment

## Local development

Requirements:

- Node.js 24 or newer
- npm 11 or newer

```sh
npm install
npm run dev
```

Astro starts the development server and prints the local URL in the terminal.

## Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Astro development server |
| `npm run build` | Generate the production site in `dist/` |
| `npm run preview` | Preview the generated production build |
| `npm run astro -- <command>` | Run an Astro CLI command |

## Project structure

```text
public/                 Static assets, favicon, robots file and sitemap
src/components/         Page sections and reusable interface components
src/layouts/            Shared document shell, metadata and theme bootstrap
src/pages/              Astro routes
src/styles/             Global design system and responsive styles
astro.config.mjs        Astro, site URL and Tailwind configuration
vercel.json             Vercel redirects and URL normalization
```

## Branding

The primary brand colors are:

- Fetchmint green: `#6ED47C`
- Fetchmint navy: `#2D3652`

The SVG favicon uses the authentic Fetchmint mark on a transparent canvas. Keep the source vector paths intact when producing future variants.

## Deployment

The `master` branch is connected directly to the `fetchmint-com` Vercel project. Pull requests receive preview deployments and merges to `master` publish to production.

The canonical production URL is [https://fetchmint.com](https://fetchmint.com).

## License

Copyright © Kristof Schockaert / Fetchmint. The source is published for operational transparency; no reuse license is granted.
