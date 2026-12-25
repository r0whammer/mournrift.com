# Mournrift

Static teaser for [mournrift.com](https://mournrift.com). Built with Astro, TypeScript and CSS. No server runtime, database or external font requests.

## Local development

Use Node.js 24.14.0 and its bundled npm. From the repository root run `npm ci` followed by `npm run dev`. Open the local address Astro prints. On Windows, use `npm.cmd` if PowerShell blocks npm scripts.

- Edit the markup, public copy, metadata and snowfall behavior in [index.astro](src/pages/index.astro).
- Adjust layout and motion in [style.css](src/style.css).
- The three hero compositions in [public](public/) are selected by viewport aspect ratio. Keep the moon and traveler clear of text. Update the 1200 × 630 social card separately when changing the artwork or lettering.
- Cormorant Garamond is self-hosted via Fontsource under the [SIL Open Font License](public/font-license.txt). The illustrations are original AI-generated concept art.

## Check a change

Use a GitHub issue, feature branch and pull request. Run `npm run check`, `npm run build` and `npm run preview`. Check portrait and landscape layouts, keyboard navigation, snowfall controls and reduced motion. The main content and links work with JavaScript disabled.

## Cloudflare Pages

Wait for launch approval before connecting the repository, deploying or changing DNS. Connecting a repository may trigger an immediate deployment.

1. Create a Pages project from the GitHub repository. Use the repository root and production branch `main`. Disable automatic preview deployments if reviews should stay local.
2. Set the build command to `npm run build`, the output directory to `dist` and the build variable `NODE_VERSION` to `24.14.0`. No adapter, functions or secrets are required.
3. Check the Pages URL, then add `mournrift.com` through the project's custom domain settings. Review existing DNS records before accepting changes. Use the apex domain as canonical.
4. Verify HTTPS, the social card, favicon, robots.txt and sitemap.xml at the canonical origin. Update the static sitemap if adding routes.
