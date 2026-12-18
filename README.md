# Personal Portfolio

A personal portfolio website built by **Ryan Otieno**, a Software Development student at Moringa School and a certified graphic designer (NAIROBITS), to show employers his React, JavaScript, Python and design work. Built with HTML and CSS only.

## 1. Definition of the Problem
Recruiters and clients need to see quickly who I am, what I can do, what I have built and how to contact me. A CV alone does not show working projects, so the site pairs a short story with real, linked work, and lets visitors download my CV and a printable portfolio.

## 2. Determine the Design
- **Header and hero:** navigation, a headline, a short introduction, a CV download link and my photo
- **About:** a short bio and a toolkit split into Development and Design
- **Projects:** selected case cards laid out with CSS Grid, each written as **Problem, Method, Result**, followed by a smaller "More practice" grid
- **Experience and education:** my design experience and my studies
- **How I work:** the five-step process I follow on every project
- **Contact:** email, phone, LinkedIn, GitHub and downloads of my CV and portfolio (PDF)
- **Colours and type:** dark green with an orange accent, Poppins for headings and Inter for text. The layout adjusts for tablets and phones.

## 3. Develop Code
```
Personal-Portfolio-2/
├── index.html
├── style.css
├── README.md
└── assets/
    ├── profile-photo.jpg
    ├── Ryan_Otieno_CV.pdf
    └── Ryan_Otieno_Portfolio.pdf
```
- Semantic HTML (`header`, `nav`, `main`, `section`, `article`, `footer`) with a skip link and labelled sections
- CSS variables for colours and fonts, BEM-style class names, and a comment for each section of the stylesheet
- CSS Grid for the projects, practice and steps layouts; Flexbox for the navigation and cards
- Each project case uses a description list (`<dl class="xyz">`) so the Problem, Method and Result stay linked to their text
- Search and sharing details: page description, Open Graph tags and structured data (`Person`)

## 4. Test and Refine
Run this checklist after every change:
- [ ] Open the page in the browser and check that every link and download works
- [ ] Resize the window from desktop down to a small phone and check the layout
- [ ] Tab through the page and check that the focus outline is always visible
- [ ] Check the HTML with the W3C validator (https://validator.w3.org)

## 5. Document and Maintain
To update the site:
- **Text and links:** edit `index.html`.
- **Add a project:** copy one `<article class="card card--case">` block, change the text and links, and keep the Problem, Method and Result rows.
- **Colours and fonts:** change the variables at the top of `style.css`.
- **CV and portfolio PDFs:** replace the files in `assets/` and keep the same file names so the download links keep working.
- **Projects without a link yet:** DukaPay has no link. Add an `<a class="card__link">` inside its `card__actions` block when it is online.

## How to run
Open `index.html` in your browser, or use the Live Server extension in VS Code. The Google Fonts need an internet connection; without one the page falls back to the system fonts.

## Publish on GitHub Pages
```
git add .
git commit -m "Update portfolio with projects, experience and CV"
git push
```
Then, in the repository, open **Settings → Pages** and choose the `main` branch and the root folder.

## Author
Ryan Otieno, Moringa School
