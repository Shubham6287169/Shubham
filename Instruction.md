# PRD: GamePortal Hub: Online Gaming Static Website (Deliverable Specification and Verification Guide)

## Context

**Fictional Client / Scenario (WHO & WHY):**
GamePortal Hub is a fast-growing online game aggregator aiming to deliver a seamless, ad-free portal for desktop gamers. The client requires a high-performance static website to showcase a complex layout of horizontal game carousels, a sidebar, and distinct game sections (Daily, Classic, New) to reduce server load and improve user retention.

**Project Mechanics (WHAT & BUDGET):**
This is a one-time static website development job to build an exact frontend clone of the "Addicting Games" layout, based on reference screenshots. **Budget / Effort Envelope:** 100-150 USD. 

### 1.1 The project

This is a fixed, one-time batch of static front-end development based on supplied UI references and a Product Requirements Document (PRD). There is no backend database integration. Building the Login Modal UI is required, but implementing the actual backend authentication module is not.

### 1.2 The deliverable

The package has three files inside one zipped folder:

1. A **website source code archive** in ZIP format containing all HTML, CSS, JavaScript, and optimized image assets.
2. A **performance report** in PDF or JSON format generated via Google Lighthouse, proving the site meets speed and accessibility requirements.
3. A **deployment and QA note** in Markdown that explains how to host the site, how to update the static content, and logs any minor deviations from the UI references.

### 1.3 Acceptance criteria

A passing delivery satisfies three conditions. The webmaster can unzip the code, open `index.html` in a browser, and navigate a responsive site (adapting to all breakpoints without horizontal overflow) with zero console errors. The QA analyst can review the Lighthouse report and immediately verify that Performance, Accessibility, Best Practices, and SEO all score above 90. And the content editor can trust the deployment note to understand exactly how to swap out a game image or update a news article without breaking the layout.

### 1.4 Who each deliverable is for

| Deliverable | Who it is for |
|---|---|
| Website source code (ZIP) | Webmaster and Hosting Platform (e.g., Netlify/Vercel) |
| Performance report | QA Analyst (verifies Core Web Vitals and accessibility) |
| Deployment & QA note | Content Editor / Reviewer (checks how to update content and handles edge cases) |

Each deliverable should work on its own for its reader. The webmaster deploying the ZIP should not need to read the Lighthouse report to host the site. The QA analyst should be able to read the performance report independently.

### 1.5 Fictional brand note

*GamePortal Hub is a made-up brand for this task. All game titles, user names, and news articles represented in the mockups and this document are made up. Any match to a real entity is by chance.*

### 1.6 What this job is not

This is not a full-stack web application, a React/Vue single-page app (SPA) with a heavy bundle, or a database-driven CMS like WordPress. There is no user login system, no e-commerce payment gateway, and no real-time multiplayer server tracking. The work is strictly high-fidelity static front-end development.

## 2. Deliverables at a Glance

### 2.1 The three files

| # | Deliverable | Format | Exact file name |
|---|---|---|---|
| 1 | Website source code | ZIP | `GamePortal_Website_Code_v1.zip` |
| 2 | Performance report | PDF or JSON | `GamePortal_Lighthouse_Report_v1.pdf` |
| 3 | Deployment & QA note | MD (Markdown) | `GamePortal_Deployment_Note_v1.md` |

### 2.2 How to check the delivery

Open the delivery folder. Check that three files are there with the exact names above. Unzip the code archive and open `index.html` in Chrome; verify that the site works locally without a server. Open the Lighthouse report and check that all scores are 90+. Open the Markdown note and verify it contains clear instructions for content updates and lists any UI deviations.

## 3. Source Material

The source material is supplied in the PRD folder.

### 3.1 Documentation

- **Product Requirements Document**: `Online_Gaming_Static_Website_PRD.md`
- **Asset Document**: `Online_Gaming_Static_Website_Asset_File.md`

### 3.2 UI References (Screenshots)

- **Six** image mockups detailing the layout for the Homepage UI components (Hero Carousel, Sidebar, Categorized Rows, Login Modal).
- Images are named `Screenshot 2026-06-12 152805.png` through `Screenshot 2026-06-12 155336.png`.

## 4. Website Code Specification (Deliverable 1)

### 4.1 Format

One ZIP archive containing a structured directory of plain HTML, CSS (or compiled SCSS), JavaScript, and optimized media assets.

### 4.2 Rules

- **Semantic HTML.** Use proper tags (`<header>`, `<main>`, `<aside>`, `<nav>`) rather than nested `<div>` soup.
- **Client-Side Interactions.** Vanilla JavaScript must be used to handle opening/closing the Login Modal, and enabling horizontal scrolling/carousels for the game rows.
- **Responsive Design.** Must use CSS Flexbox/Grid and media queries to adapt to mobile, tablet, and desktop flawlessly.
- **Asset Optimization.** All images must be compressed (WebP format preferred) and lazy-loaded.
- **No Backend Calls.** Aside from a third-party form handler (e.g., Formspree) for the contact page, no XHR/Fetch calls to a proprietary database are permitted.

### 4.3 Required structure

The unzipped folder must contain, at minimum, this structure:
1. `/index.html` (Main portal layout containing all components)
2. `/css/` (Directory containing styles for layout, sidebar, and modals)
3. `/js/` (Directory containing client-side logic for interactions)
4. `/assets/` (Directory containing optimized thumbnails, icons, and fonts)

### 4.4 How to check

Extract the ZIP. Double-click `index.html`. Check that the complex portal layout loads instantly and matches the Addicting Games UI reference. Click the "Sign In" button to verify the login modal toggles correctly. Test horizontal scrolling on the "Daily Games" row. Shrink the browser window to mobile width and verify the sidebar navigation collapses cleanly.

## 5. Performance Report Specification (Deliverable 2)

### 5.1 Target schema

A standard Google Chrome Lighthouse report exported as a PDF (or JSON). 

### 5.2 Rules

- Must be run on the final, optimized build of the homepage.
- **Performance:** 90+
- **Accessibility:** 90+ (Requires proper ARIA labels, alt tags, and color contrast).
- **Best Practices:** 90+
- **SEO:** 90+ (Requires `<title>` and `<meta description>` tags).

### 5.3 How to check

Open the PDF. Look at the four main circular dials at the top of the report. Verify all numbers are green and above 90.

## 6. Deployment & QA Note (Deliverable 3)

### 6.1 Format

One Markdown (`.md`) file, written in clear, plain technical English.

### 6.2 Required content

The note has these parts, in this order:

1. **Summary.** What was built (number of pages) and the primary stack used (e.g., Vanilla JS + CSS Grid).
2. **Deployment Instructions.** A 3-step guide on how to drag-and-drop the folder into Netlify/Vercel or push to GitHub Pages.
3. **Content Update Guide.** A brief explanation for the content editor on how to add a new game (e.g., "Duplicate the game card HTML block in `games.html` and update the `src` attribute").
4. **Flagged Deviations Log.** A list of any minor UI changes made that differ from the source screenshots (e.g., "Changed button hover state to improve accessibility contrast"). If no deviations were made, explicitly state "No UI deviations."

### 6.3 How to check

Open the MD file in any text editor or Markdown viewer. Check all four parts are present. Verify the deployment instructions make sense for a static site.

## 7. Accuracy and Quality Standards

These apply to the whole delivery.

- **Fidelity to References.** At least **95%** visual match to the provided screenshot assets.
- **Console Cleanliness.** Zero JavaScript errors or mixed-content warnings in the browser console.
- **Core Web Vitals.** LCP must be under 2.5 seconds.
- **Production-Ready Code.** No placeholder `lorem ipsum` text left in the final build, no commented-out blocks of dead code, and no unused CSS classes.

## 8. File Naming and Folder Structure

### 8.1 The pattern

```
GamePortal_[Deliverable]_v[N].[ext]
```

No spaces. No different casing. No extra tags like `_final` or `_FINAL_v2`.

### 8.2 The three file names

| Deliverable | File name |
|---|---|
| Website source code | `GamePortal_Website_Code_v1.zip` |
| Performance report | `GamePortal_Lighthouse_Report_v1.pdf` |
| Deployment & QA note | `GamePortal_Deployment_Note_v1.md` |

### 8.3 What is not allowed

- Spaces in the file name.
- Different casing (for example `gameportal_website_code_v1.zip`).
- Extra tags (`_final`, `_revised`, `_FINAL_v2`).
- Missing the top-level encapsulating folder inside the ZIP.

### 8.4 New versions

If you send a new version, bump the version number on every file (`_v2`, `_v3`) and resend the whole three-file package together.

## 9. Not Part of This Job

These are **not** part of this delivery. They are not needed, and leaving them out is not a fail.

- Building a backend Node.js, Python, or PHP server.
- Implementing a database (SQL/NoSQL) to store game data.
- Backend logic for user account creation, OAuth, or session management (Note: the HTML/CSS UI for the Login Modal *is* required).
- Dynamic live-updating features (e.g., pulling live Twitch viewer counts).
- Any deliverable in a format other than the ones in Section 2.1.

## 10. What Must Be True to Accept

The delivery is accepted when **all** of these are true:

1. The folder contains exactly three files with the exact names from Section 8.2.
2. The website code unzips into a clean directory structure and runs locally without a server.
3. Client-side interactions (modals, carousels) function flawlessly.
4. The Lighthouse report shows scores of 90+ across all four major categories.
5. The Deployment & QA note includes all four required sections.
6. The UI visually matches the provided screenshot references.

### 10.1 Final check before you accept

Before you accept, extract the ZIP file. Open `index.html`. Click through every single page link to ensure no 404 errors occur. Shrink your browser to mobile size to ensure the layout doesn't break. Open the Lighthouse report to verify the scores. Open the Markdown note to ensure it clearly explains how to deploy the site.

## 11. A Suggested Way to Work

A job this size usually takes two to three days of focused work.

1. **Scaffold and Global Styles.** Set up your HTML boilerplate, import fonts, and write the global CSS variables (colors, typography) and layout grid.
2. **Component Pass.** Build the reusable Header, Footer, and Left Sidebar first.
3. **Layout Pass.** Build out the complex grid of game rows (Daily, Classic, Indie Spotlight) referencing the screenshots.
4. **JavaScript Pass.** Add logic for the Login Modal overlay and horizontal carousels.
5. **Optimization Pass.** Convert all images to WebP, ensure alt text is present, and minify CSS/JS.
6. **Lighthouse and Package.** Run the Lighthouse audit, print the report to PDF, write your Deployment Note, zip the code, and deliver.
