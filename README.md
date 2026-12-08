# Personal Digital Portfolio - VAREN-inspired template

A responsive, single-page portfolio template with a bold cobalt-purple hero, oversized condensed typography, bright project cards, an about section, resume, personal pitch video area, and contact footer.

## Files

- `index.html` - page content and editable placeholders
- `portfolio-v3.css` - visual design and responsive/mobile styles
- `portfolio-v3.js` - mobile navigation and project category filters
- `assets/` - add your resume PDF, photos, and project images here

## Publish on your existing GitHub repository

1. Download and extract the ZIP file.
2. Open your existing repository: `miza-digital-portfolio`.
3. Choose **Add file -> Upload files**.
4. Upload `index.html`, `portfolio-v3.css`, `portfolio-v3.js`, and the `assets` folder from this extracted package.
5. Commit the changes to the `main` branch.
6. Keep GitHub Pages set to **Deploy from a branch -> main -> /(root)**.
7. Wait for the deployment to finish, then refresh your site. If the old version remains visible, open the page in a private/incognito tab.

The new `index.html` links to `portfolio-v3.css` and `portfolio-v3.js`. The old `styles.css` and `script.js` files in the repository can remain; the new page does not use them.

## Personalize the template

Search `index.html` for square-bracket placeholders such as `[YOUR NAME]`, `[CITY, COUNTRY]`, `[PROJECT TITLE]`, and replace them with your own information.

### Add project images

Upload images into `assets/`, for example `assets/project-01.jpg`. In each project card, replace the `<div class="project-visual ...">...</div>` placeholder with:

```html
<div class="project-visual">
  <img src="assets/project-01.jpg" alt="Short description of your project image">
</div>
```

To make uploaded images fill the visual area, add this rule to the end of `portfolio-v3.css`:

```css
.project-visual img {
  width: 100%;
  height: 100%;
  min-height: 245px;
  object-fit: cover;
  border-radius: 18px;
}
```

### Add your profile photo

Upload a photo to `assets/profile.jpg`, then replace the `.profile-placeholder` div in `index.html` with:

```html
<img class="profile-photo" src="assets/profile.jpg" alt="Portrait of [YOUR NAME]">
```

Add this CSS:

```css
.profile-photo {
  display: block;
  width: 100%;
  aspect-ratio: 4 / 5;
  object-fit: cover;
  border-radius: 26px;
}
```

### Add your resume

Upload your PDF to `assets/your-resume.pdf`. The Download CV button already points to this path.

### Add your pitch video

Replace the `.video-placeholder` div with a video embed or a `<video controls>` element. Keep the video around 1-2 minutes to match the assignment requirement.

## Assignment checklist

- Professional introduction: about section with a 5-7 sentence prompt and profile photo placeholder
- Resume/CV: education, technical and soft skills, experience, certifications/awards, and relevant coursework
- Skills showcase: five project placeholders, each with description, skills, and outcome fields
- Personal pitch video: dedicated video area for a 1-2 minute introduction
- Contact: email and optional social profile links

Delete any unused project cards so the final portfolio presents 3-5 strong examples.
