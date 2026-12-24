# ASP Resources

A single link for Antimicrobial Stewardship Program (ASP) resources at Houston Methodist — guidance documents, dosing references, protocols, and tools, all in one place.

**Live site:** https://asp-resources.vercel.app

## What's here

- `index.html`, `site-files/` - the built main site. These are replaced by each "Publish site" update.
- `spectrum/index.html` - redirects `/spectrum/` to the Antibacterial Spectrum table, maintained in [abx-spectrum](https://github.com/shemtsai/abx-spectrum).

- `additions/abx-arcade.css` - ABX Arcade panel on the Games page.
- The Antibiotic Awareness Week Arcade game entry (links to https://abx-awareness-week.vercel.app) was added to the built files; the workflow below restores it after a publish.
- `.github/workflows/keep-additions.yml` - restores local additions after a publish.

The Clinical Apps entry and icon for the spectrum table were added to the built files, so they also need to be added to the main site's source to survive the next publish.

Every push to `main` deploys to Vercel.

## Maintainer

Shemual Tsai, PharmD — ID/Antimicrobial Stewardship Pharmacist
