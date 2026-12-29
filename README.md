# Gaurav — Personal Portfolio

A modern, responsive personal portfolio for **Gaurav P Nambissan**, a B.Tech Information Technology student at MGIT, Hyderabad (2025–2029). The site introduces Gaurav, presents his education and current interests, and treats the portfolio itself as his first project in progress.

The portfolio uses plain HTML, CSS and vanilla JavaScript. It can be opened directly in a browser and requires no installation, build step or external service.

## Features

- Premium single-page design with a responsive layout
- Student introduction and education section
- Learning and interests section
- Portfolio website presented as a first project in progress
- Responsive navigation with a mobile menu
- Functional light and dark theme toggle
- Theme preference saved in browser storage when available
- Original CSS-only decorative artwork; no photographs or external images
- Smooth in-page navigation and subtle reveal/hover effects
- Visible keyboard focus and skip-to-content link
- Reduced-motion preference support
- No fabricated projects, awards, certifications, skills or social profiles
- All CSS and JavaScript embedded in `index.html`

## Technologies used

- HTML5
- CSS3
- Vanilla JavaScript
- Browser-native features: `IntersectionObserver`, `matchMedia` and `localStorage`

There are no frameworks, package managers, external fonts, external images, APIs, databases, backend services or build tools.

## Project file structure

```text
gaurav-portfolio/
├── index.html
└── README.md
```

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. No installation or local server is required.

## Customise the website

Open `index.html` in a text editor such as VS Code or Notepad.

### Update personal information

Search for `EDIT` in `index.html` to find the main customisation comments. Update the page title, hero text, About section, education details and project description as your information changes.

Only publish details you are comfortable sharing publicly. The current version does not include a phone number, street address, email, resume, GitHub or LinkedIn link because those details were not provided.

### Add skills and programming languages

The current page does not claim technical skills or programming-language proficiency. When you have skills you can accurately describe, add a card in the `Learning & interests` section or create a dedicated skills section. Keep tools you have used separate from technologies you are still learning.

### Add projects

Duplicate the `<article class="project-card">...</article>` element inside `.project-grid`. Change the project title, description and technology list to match work you have actually completed. Add a repository link only after you have a real public GitHub URL.

### Change colours

At the beginning of the `<style>` block, edit the CSS variables under `:root`:
- `--bg`: page background
- `--surface` and `--surface-raised`: cards and panels
- `--text` and `--muted`: text colours
- `--accent` and `--accent-2`: highlight colours

Update the matching values under `[data-theme="light"]` so the light theme remains readable.

## Publish using GitHub Pages

1. Sign in to GitHub and create a new repository.
2. Upload `index.html` and `README.md` to the repository root, or push them with Git.
3. Open **Settings → Pages** in the repository.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose the `main` branch and the `/ (root)` folder, then save.
6. Wait for GitHub Pages to publish. The Pages settings will show the live URL when it is ready.

## Deploy using Vercel

1. Sign in to [Vercel](https://vercel.com/).
2. Import the GitHub repository containing `index.html` and `README.md`, or use Vercel's supported project upload workflow.
3. If asked for a framework preset, choose **Other**.
4. This is a static site. Keep the build command empty and use the project root as the output location when prompted.
5. Deploy. Vercel will display a deployment URL after the deployment succeeds.

No deployment is claimed in this README. Add a genuine live URL only after publishing the site.
