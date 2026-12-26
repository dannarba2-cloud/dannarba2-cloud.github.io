# Mahamadou Bassirou Issaka Dan Narba — Academic portfolio

A responsive, static academic website. It requires no build system, database, login, or paid web hosting. The site uses `index.html` and the public files in `assets/`.

## Maintain the site

- **Research journey:** edit the cards and milestone entries in the section with `id="projects"`, using your current CV and verified research information.
- **Publication PDFs:** put public article PDFs in `assets/papers/`, then edit the JSON in the `portfolio-content` script in `index.html`. With one entry the website shows its full PDF in an inline reader, starting on page one; with two or more it shows compact titles and open/download links, with optional metadata and expandable abstracts.
- **Academic photo album:** add photographs to `assets/gallery/` and list them in `gallery` using the categories `research`, `awards`, or `academic`. Photos open in a larger accessible viewer.
- **Software screenshots:** add images to `assets/software/`; assign screenshot records by project key (`geonarba`, `narba-ai`, or `narba-transport`) in `softwareScreenshots`. No screenshot is shown until a real image is supplied.
- **CV and profile photo:** replace the existing files in `assets/` and update academic facts as needed.

The content JSON starts empty until real public material is supplied. Example record shapes (do not publish these fictitious example filenames):

```json
{
  "publications": [
    {"title": "Article title", "authors": "Author list", "year": "2026", "journal": "Journal name", "abstract": "Optional abstract", "pdf": "assets/papers/article.pdf"}
  ],
  "gallery": [
    {"title": "Fieldwork", "src": "assets/gallery/fieldwork.jpg", "category": "research", "date": "2026", "location": "Location", "caption": "Optional caption", "alt": "Description of the photograph"}
  ],
  "softwareScreenshots": {
    "geonarba": {"src": "assets/software/geonarba.png", "alt": "Geonarba interface", "caption": "Optional description"}
  }
}
```

Only upload files you have permission to distribute. Never publish confidential datasets, unreleased software screenshots, or unpublished drafts without authorization.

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
