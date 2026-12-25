# Mournrift

Static teaser for [mournrift.com](https://mournrift.com). The entire site lives in [public](public/). No build, package manager, JavaScript, database or third-party requests.

## Local development

Serve the public directory at the web root with any static file server. For example, with Python 3 available, run the following from the repository root.

```sh
python -m http.server 4321 --bind 127.0.0.1 --directory public
```

Open [the local preview](http://127.0.0.1:4321/) and refresh after edits. Stop the server with Ctrl+C. This local server does not apply Cloudflare response headers.

- Edit copy, metadata and the copyright year in [index.html](public/index.html).
- Adjust layout and motion in [style.css](public/style.css). Two repeating layers of [snow.svg](public/snow.svg) animate behind the title.
- The three hero compositions are selected by viewport aspect ratio. Keep the moon and traveler clear of text. Update the 1200 ? 630 social card separately when changing the artwork or lettering.
- Cormorant Garamond Latin Medium is self-hosted under the [SIL Open Font License](public/font-license.txt). The illustrations are original AI-generated concept art.

## Check a change

Use a GitHub issue, feature branch and pull request. Check desktop, tablet and phone layouts. Use Tab and Enter to navigate. With reduced motion enabled the snow should remain visible and still until you select Animate snow in the footer. Check that unchecking it stops the snow. Check for failed requests, external resources and unexpected asset growth.

## Cloudflare Pages

Wait for launch approval before connecting the repository, deploying or changing DNS. Connecting a repository may trigger an immediate deployment.

1. Create a Pages project from the GitHub repository. Use the repository root and production branch `main`. Disable automatic preview deployments if reviews should stay local.
2. Choose no framework, leave the build command empty and set the output directory to `public`. No build variables, functions or secrets are required.
3. Verify the Pages response headers against [_headers](public/_headers). The content security policy permits local images, fonts and CSS and blocks scripts. Leave script injection features disabled.
4. After DNS approval, add `mournrift.com` through the project's custom domain settings. Review existing DNS records before accepting changes.
5. Verify HTTPS, the social card, favicon, robots.txt and sitemap.xml at the canonical origin. Update the static sitemap when adding routes.
