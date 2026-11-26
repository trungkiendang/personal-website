# TrungKien Dang — Personal Website

[![GitHub Pages deployment](https://github.com/trungkiendang/personal-website/actions/workflows/pages/pages-build-deployment/badge.svg)](https://github.com/trungkiendang/personal-website/actions/workflows/pages/pages-build-deployment)

**Live site:** [iamkien.tech](https://iamkien.tech/)

A responsive personal portfolio and résumé for TrungKien Dang, built with plain HTML, CSS, and JavaScript. It presents professional experience, skills, education, and contact links.

## Features

- Single-page layout with About, Experience, Skills, and Education sections
- Language selector for English, Chinese, Japanese, German, Korean, and Vietnamese
- Remembers the selected language in the browser
- Responsive styling, scroll-aware navigation, and reduced-motion support
- Custom favicon, Apple touch icon, avatar, and locally hosted Font Awesome fonts

## Preview locally

Open `index.html` in a browser. Alternatively, serve the repository root over HTTP:

```bash
python3 -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

No dependency installation or build step is required.

## Project structure

```text
index.html          Main page content
css/main.css        Site styles
css/font-awesome.css
js/main.js          Navigation, language menu, and scroll effects
js/i18n.js          Translations and language preference
images/             Page imagery
fonts/              Font Awesome font files
CNAME               Custom domain (iamkien.tech)
```

## Updating the site

- Edit page content and section markup in `index.html`.
- Update translated text in `js/i18n.js`.
- Adjust presentation in `css/main.css`.
- Update page interactions in `js/main.js`.

The site has no automated test or build setup. Preview changes in a browser before publishing. The root `CNAME` file specifies the custom domain; configure the repository's hosting settings to match the deployment setup.
