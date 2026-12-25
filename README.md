# Mahamadou Bassirou Issaka Dan Narba — Academic portfolio

A responsive, static academic website. It requires no build system, database, login, or paid web hosting. The site uses `index.html` and the public files in `assets/`.

## Maintain the site

- **Research projects:** edit the article cards in the section with `id="projects"`.
- **Publications:** add an article to `.publication-list` in the section with `id="publications"`. Record the actual year, author list, title, status, and DOI or public document link when available. Do not label manuscripts as peer-reviewed until they are published.
- **Public papers and figures:** place cleared, public files in `assets/`, then add relative links such as `assets/papers/my-paper.pdf` (create the subdirectory first). Only upload files you have permission to distribute. Never publish confidential datasets or unpublished drafts without authorization.
- **Software projects:** edit the cards within `id="dev-projects"`. Link public repositories or demos when available.
- **CV and photo:** retain or replace the existing filenames in `assets/`.

Commit the changes to the production branch to deploy them on GitHub Pages or a connected hosting service.

## Free hosting without a github.io address

Cloudflare Pages offers a free hosting plan with a provider-owned `*.pages.dev` subdomain. A suggested project name is `issaka-narba` (availability unverified).

1. Sign into the [Cloudflare dashboard](https://dash.cloudflare.com/).
2. Open Workers & Pages, create a Pages application using the Git integration, and authorize access to this repository.
3. Choose production branch `main`, no framework preset, build command `exit 0`, and build output directory `.` (the repository root).
4. Deploy and use the assigned `*.pages.dev` address. Future pushes to `main` will deploy automatically.

See [Cloudflare's static HTML guide](https://developers.cloudflare.com/pages/framework-guides/deploy-anything/).

If you obtain a custom subdomain from a free DNS provider such as [EU.org](https://nic.eu.org/), you can associate it with your hosting service. Approval and DNS configuration are separate steps; free service names are not independently owned top-level domains and availability is not guaranteed. See [Cloudflare Pages custom domains](https://developers.cloudflare.com/pages/configuration/custom-domains/).

No hosting account or external domain has been registered by this repository update.
