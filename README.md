# Personal Digital Portfolio

A responsive, single-page portfolio website built with plain HTML, CSS, and JavaScript. It is ready to upload to GitHub and publish with GitHub Pages.

## Design direction

The visual direction is based on the supplied Canva reference: a bold black-and-white foundation, cobalt-blue and pink gradient accents, oversized editorial typography, geometric decoration, and a clean project gallery.

## Included sections

- Professional introduction / About Me
- Resume / CV: education, experience, technical skills, soft skills, certifications, awards, and relevant coursework
- Skills showcase with five project placeholders
- Personal pitch video placeholder
- Contact information
- Optional reflection / future-goals section

These sections map to the supplied Digital Portfolio Guidelines. Replace all bracketed text such as `[YOUR NAME]` and `[PROJECT TITLE]` with your own information before submitting.

## Project structure

```text
portfolio-github-template/
├── index.html
├── styles.css
├── script.js
├── README.md
└── assets/
    └── README.txt
```

## How to personalize it

1. Open `index.html` in a text editor (VS Code is a good free option).
2. Use Find (`Ctrl+F` / `Cmd+F`) to search for square-bracket placeholders such as `[YOUR NAME]`.
3. Replace each placeholder with your information. Keep the section headings so the assignment requirements remain easy to identify.
4. Add your professional photo:
   - Put the image in `assets/` and name it `profile.jpg`.
   - In the hero section of `index.html`, find the comment that says `Add your professional portrait`.
   - Replace the `.photo-placeholder` block with:

   ```html
   <img src="assets/profile.jpg" alt="Professional portrait of Your Name">
   ```

   - Add this CSS rule to `styles.css` if you use the image:

   ```css
   .photo-card img {
     display: block;
     width: 100%;
     height: 365px;
     object-fit: cover;
   }
   ```

5. Add project images by placing them in `assets/` and replacing each `.project-art` placeholder with an image, for example:

   ```html
   <div class="project-art">
     <img src="assets/project-01.jpg" alt="Screenshot of Project 01">
   </div>
   ```

   Then add this CSS rule:

   ```css
   .project-art img {
     width: 100%;
     height: 100%;
     min-height: 260px;
     object-fit: cover;
   }
   ```

6. Add your resume PDF to `assets/resume.pdf`. The Download CV link is already set up to use that file. If you do not want to upload a PDF, remove the Download CV link from `index.html`.
7. Add your pitch video when ready. Replace the `.video-placeholder` block in `index.html` with a YouTube/Vimeo embed, or use a local video file. For a YouTube embed, the basic format is:

   ```html
   <iframe
     src="https://www.youtube-nocookie.com/embed/VIDEO_ID"
     title="Personal pitch video"
     allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
     allowfullscreen>
   </iframe>
   ```

   Add this CSS to make the embed responsive:

   ```css
   .video-placeholder iframe {
     display: block;
     width: 100%;
     aspect-ratio: 16 / 9;
     border: 0;
   }
   ```

8. Update the email and LinkedIn link in the Contact section. Search for `YOUR.EMAIL@example.com` and `YOUR-PROFILE`.

## Preview locally

You can open `index.html` directly in a browser. For a local development server, open the project folder in VS Code and use the Live Server extension, or run a simple local server from the project directory:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Sign in to GitHub and create a new repository. A suggested name is `my-digital-portfolio`.
2. Upload the contents of this folder to the repository root. Make sure `index.html`, `styles.css`, and `script.js` are at the top level, not inside another nested folder.
3. Open the repository's **Settings**.
4. Select **Pages** from the sidebar.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and the `/ (root)` folder, then save.
7. Wait for GitHub Pages to publish. Your site address will appear in the Pages settings, usually in the form `https://YOUR-USERNAME.github.io/my-digital-portfolio/`.

## Before submitting

- [ ] About Me is 5-7 sentences and includes a professional photo.
- [ ] Resume includes education, technical and soft skills, experience, certifications or awards, and relevant projects or coursework.
- [ ] Skills Showcase contains 3-5 completed examples. Each has a title, description of your role, key skills, and outcome.
- [ ] Personal pitch video is 1-2 minutes long.
- [ ] Contact information includes a professional email and optional LinkedIn profile.
- [ ] Check spelling, grammar, navigation, links, and image quality on desktop and mobile.

## Notes

- No framework, build step, or package installation is required.
- The site is responsive and includes a mobile navigation menu.
- Google Fonts are loaded from an external service. If you prefer not to use external fonts, remove the `@import` line at the top of `styles.css`; the fallback fonts will be used.
- Replace placeholder links such as `#contact` with links to your actual project pages or files when available.
