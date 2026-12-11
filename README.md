# Ajitesh Jain — Professional Portfolio

A responsive, multi-page personal portfolio built for the WeIntern Week 1 Professional Portfolio Website assignment.

## Pages
- `index.html` — Home / professional hero
- `about.html` — Profile summary, interests and approach
- `skills.html` — Technology stack and certifications
- `projects.html` — Project showcase with category filtering
- `resume.html` — Resume summary with Print / Save as PDF
- `blog.html` — Blog previews
- `testimonials.html` — Honest testimonials placeholder (no fabricated endorsements)
- `contact.html` — Email, GitHub, LinkedIn and validated contact form

## Features
- Semantic HTML5 structure (`header`, `nav`, `main`, `section`, `article`, `footer`)
- Responsive layouts using CSS Grid and Flexbox
- Shared navigation and footer across pages
- Dark/light theme toggle (preference saved in browser local storage)
- Smooth scrolling and scroll-reveal animations
- Project filtering by category
- Contact form validation; prepares an email using the visitor's default email application
- Visible keyboard focus states and reduced-motion support
- Resume page supports browser Print / Save as PDF

## Tech stack
HTML5, CSS3, Vanilla JavaScript, Google Fonts (Space Grotesk and DM Sans).

## Folder structure
```text
portfolio-website/
├── index.html
├── about.html
├── skills.html
├── projects.html
├── resume.html
├── blog.html
├── testimonials.html
├── contact.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── assets/
│   ├── images/
│   └── icons/
└── screenshots/
```

## Run locally
1. Download or clone this repository.
2. Open the folder in VS Code.
3. Open `index.html` using the Live Server extension, or open it directly in a browser.
4. Navigate through the shared menu to test all pages.

## Contact form note
The contact form uses client-side HTML validation and opens a pre-filled email via `mailto:`. It does not send or store data on a server. A backend or form service would be needed for server-side submissions.

## Resume note
The resume page is a concise portfolio summary based on available project and skill details. Before using it for a formal job application, add verified education dates, employment history, and any additional credentials. Use **Print / Save as PDF** to export the page.

## Screenshots required by the assignment
Save screenshots in `screenshots/`:
- `home-desktop.png` — full-page desktop homepage
- `home-mobile.png` — mobile homepage
- `projects-section.png` — projects page / filtering
- `contact-page.png` — contact page and form

## Deployment — GitHub Pages
1. Create a public GitHub repository named `portfolio-website`.
2. Upload the contents of this folder to the repository root (not the enclosing parent folder).
3. Open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/(root)`, then Save.
5. After deployment, add the live URL here and verify every page.

**Live website:** Add your GitHub Pages URL after deployment.

## Author
Ajitesh Jain  
Email: ajitesh.j16@gmail.com  
GitHub: https://github.com/ajitesh16/  
LinkedIn: https://www.linkedin.com/in/ajitesh-j-97a186455/
