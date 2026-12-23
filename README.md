# JD Engson — Portfolio Website

A static HTML, CSS and JavaScript portfolio website. No build step or framework required. Includes a pointer-reactive gradient, Calypso-inspired rounded CTA buttons, word reveals, animated counters, and responsive project cards.

## Run locally
Open `index.html` in a browser, or run a simple local server from this folder (for example `python -m http.server 8000`).

## Deploy to GitHub + Vercel
1. Create a GitHub repository and upload the contents of this folder (keep `index.html` at the repository root).
2. In Vercel, choose **Add New → Project** and import the repository.
3. Select **Other** as the framework preset. Leave build command and output directory blank/default. Deploy.

## Before publishing
- Add the correct WhatsApp URL in `contact.html` once available.
- Add your LinkedIn profile URL in `assets` footer markup if you want it shown.
- Replace the screenshot placeholder on each page in `projects/` when project screenshots are ready.
- Creative cards currently use original typographic placeholders and link to your Behance profile; they are not downloaded Behance artwork.
- Update project descriptions, dates, and experience timeline as needed.

## Structure
- `index.html` — Home
- `about.html` — About, timeline, tools
- `projects.html` — Filterable WordPress / Creatives portfolio
- `contact.html` — Contact
- `projects/*.html` — Individual project detail pages
- `assets/` — Styles, JavaScript, and supplied project mockups

## V4 update

- Reworked the header into a transparent, sticky header that blends into the opening banner and gains a soft glass background after scrolling.
- Replaced the page links with a compact `Let’s Talk` CTA and an animated popup `Menu` panel (click outside or press Escape to close).
- Tightened CTA sizing so hidden hover arrows do not reserve extra width; arrows reveal only on hover/focus.
- Connected the homepage `Explore projects` button to the Featured Projects section.
- Reworked the homepage About section into a single-column flow with a three-column metrics row and CTA underneath.
- Improved small-screen spacing, project rows, cards, page banners, footer, and project details.
- Added fallbacks for unavailable Simple Icons logos.

The project remains a static HTML/CSS/JavaScript site. No build command is required on Vercel.
