# Personal Digital Portfolio — Minimal Editorial Edition

A responsive personal portfolio website built with plain HTML, CSS, and JavaScript. This version uses a clean, editorial, project-first layout inspired by the structure of the VAREN Work page: restrained navigation, a clear selected-work introduction, category filters, spacious project cards, and a concise professional profile.

It is a visual and structural reference, not a copy of VAREN's source code, assets, or written content.

## Included assignment sections

1. **Professional Introduction** — 5–7 sentence About Me section and professional photo placeholder.
2. **Resume / CV** — Education, skills, experience, certifications or awards, and relevant coursework or activities.
3. **Skills Showcase** — Five project placeholders. Each includes a title, description, key skills, and outcome.
4. **Personal Pitch Video** — Dedicated placeholder for a 1–2 minute introduction video.
5. **Contact Information** — Professional email, LinkedIn, and location placeholders.

An optional reflection section is also included.

## Project structure

```text
miza-digital-portfolio/
├── index.html
├── styles.css
├── script.js
├── README.md
└── assets/
    └── README.txt
```

## Replace the placeholders

Search `index.html` for square-bracket text such as `[YOUR NAME]`, `[PROJECT TITLE]`, and `[SKILL 01]`, then replace each placeholder with your own information.

### Add your profile photo

1. Put a professional photo in the `assets` folder and name it `profile.jpg`.
2. In `index.html`, find the `<div class="portrait-placeholder">` block in the About section.
3. Replace that block with:

```html
<img class="profile-photo" src="assets/profile.jpg" alt="Professional portrait of Your Name">
```

4. Add this rule to `styles.css`:

```css
.profile-photo {
  display: block;
  width: 100%;
  min-height: 400px;
  height: 100%;
  object-fit: cover;
}
```

### Add project images

For each project, replace the inner contents of its `.project-visual` element with an image, for example:

```html
<img class="project-image" src="assets/project-01.jpg" alt="Preview of Project 01">
```

Add this CSS:

```css
.project-image {
  display: block;
  width: 100%;
  height: 100%;
  min-height: 320px;
  object-fit: cover;
}
```

Keep the `.project-visual` wrapper so the grid and hover layout remain consistent.

### Add your CV

Add your PDF to the `assets` folder and name it `resume.pdf`. The Download CV link is already connected to `assets/resume.pdf`.

### Add your pitch video

Replace the `.video-placeholder` block with a YouTube or Vimeo embed. For YouTube, use:

```html
<iframe
  src="https://www.youtube-nocookie.com/embed/VIDEO_ID"
  title="Personal pitch video"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  allowfullscreen>
</iframe>
```

Add this CSS:

```css
.video-placeholder iframe {
  display: block;
  width: 100%;
  aspect-ratio: 16 / 9;
  border: 0;
}
```

### Update contact details

Search for `YOUR.EMAIL@example.com` and `YOUR-PROFILE` in `index.html`. Replace these with your professional email and LinkedIn profile URL. Update `[CITY, COUNTRY]` as well.

## Project filters

The category buttons are functional. Each project card has a `data-category` value. Supported values are:

- `design`
- `academic`
- `research`
- `presentation`

To add a project, duplicate a `.project-card` in `index.html`, set its category, and update its project number and content. To add a new filter, add a button with a matching `data-filter` value.

## Preview locally

Open `index.html` in a browser, or run a local server from this folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Update the existing GitHub repository

1. Extract the ZIP file.
2. Open your `miza-digital-portfolio` repository.
3. Choose **Add file → Upload files**.
4. Upload the updated `index.html`, `styles.css`, `script.js`, `README.md`, and the `assets` folder.
5. Commit the changes to the `main` branch.
6. GitHub Pages should rebuild automatically. Refresh the published site after a few minutes.

Make sure `index.html`, `styles.css`, and `script.js` remain directly in the repository root.

## Before submitting

- [ ] About Me contains 5–7 complete sentences and a professional photo.
- [ ] Resume includes education, technical and soft skills, experience, certifications or awards, and relevant coursework or projects.
- [ ] Skills Showcase contains 3–5 real examples with title, description, skills, and outcome.
- [ ] Pitch video is 1–2 minutes long.
- [ ] Contact section includes a professional email and optional LinkedIn profile.
- [ ] Check spelling, grammar, navigation, filters, links, and mobile layout.

## Notes

- No framework, package installation, or build step is required.
- The layout is responsive and includes a mobile navigation menu.
- Project filters work with vanilla JavaScript.
- Google Fonts are loaded from Google Fonts. If you prefer not to use external fonts, remove the font links from `index.html`; system fallbacks are included.
