# Pavan K. — Personal Portfolio

A responsive, single-page portfolio built with HTML5, CSS3 and vanilla JavaScript. The visual direction follows the supplied reference: editorial black background, oversized red typography, thin separators and compact project panels.

## Run locally
1. Extract `Pavan_K_Portfolio.zip`.
2. Open the `pavan-k-portfolio` folder in Visual Studio Code.
3. Install the **Live Server** extension (or use any static HTTP server).
4. Right-click `index.html` and choose **Open with Live Server**.

No build step or framework is required. Google Fonts are loaded online; system fallbacks are provided.

## Files
- `index.html` — page content and metadata
- `css/style.css` — layout, visual styling and responsive breakpoints
- `js/script.js` — mobile navigation, reveal effects and contact-form delivery
- `assets/images/profile-placeholder.svg` — replace with your own portrait if desired
- `assets/images/reference-template.webp` — supplied design reference
- `resume/Pavan_K_Resume.docx` — original supplied resume

## Personalization notes
- The resume supplied in this project was a DOCX file, so the original DOCX is included. The download button downloads that file; no PDF was fabricated.
- Replace `assets/images/profile-placeholder.svg` with a portrait and update its `img` path in `index.html` if desired.
- The contact form posts name, email, subject and message to the configured Google Apps Script Web App. It uses `no-cors`, so the browser cannot verify whether the script saved a submission; verify delivery in the connected Google Sheet.
- Project cards intentionally do not link to unprovided repositories or demos.
- LinkedIn: https://www.linkedin.com/in/pavan-k-0354a224a/
- GitHub: https://github.com/Pavangowda2004

## Accessibility and responsive behavior
Semantic sections, labelled form fields, keyboard-operable links/buttons, mobile navigation state, and reduced-motion support are included. Layout adapts for desktop, tablet and phone widths.
