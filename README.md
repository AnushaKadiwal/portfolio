# Anusha Ali — Cloud Computing Portfolio

A lightweight, static portfolio for GitHub Pages. It uses plain HTML, CSS, and JavaScript and does not require a build step, backend, database, or paid service.

## Run locally

Open `index.html` in a browser, or serve this folder with any static file server. For example, from this directory:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Create a new GitHub repository and add the files in this folder.
2. Push the files to the repository's default branch.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the default branch and the `/ (root)` folder, then save.
6. Wait for the deployment to finish. GitHub Pages will show the public URL on the Pages settings screen.

This site uses relative asset paths and can be served from a GitHub Pages project subpath.

## Updating the portfolio

- Edit text and sections in `index.html`.
- Update colors, spacing, and responsive styles in `styles.css`.
- Update the menu, contact mailto form, and small interactions in `script.js`.
- Replace `assets/documents/Anusha-Ali-Resume.docx` and `assets/documents/Anusha-Ali-Resume.pdf` with the latest resume in both formats, retaining the same paths or updating the links in `index.html`. The PDF opens in a new tab; the editable DOCX downloads.
- Add completed projects to the projects section. Include public repository/demo links only when they are available and verified.
- Add certificates and other supporting documents to `assets/documents/` and link to them from the education section when provided.
- The contact form opens the visitor's configured email application; it does not transmit form data to a server.
- No LinkedIn or GitHub profile URLs were listed in the supplied resume, so the page does not display placeholder social links.
- The AWS Certified Solutions Architect — Associate credential is identified as expected in January 2027, not as completed.

## Content and rubric checklist

- **Profile:** Name, program-specific introduction, co-op goal, contact call to action, and resume access.
- **Skills / resume:** Resume-based technical categories, employment history, and direct resume access.
- **Work samples:** CounterApp details and its AWS implementation; missing public project URLs are disclosed rather than fabricated.
- **Education & acknowledgements:** Current postgraduate program, bachelor's degree, expected certification, and a note identifying supporting documents that were not supplied.
- **Overall impression:** Responsive light design, keyboard-accessible navigation, mobile menu, smooth section navigation, subtle motion with reduced-motion support, contact mailto flow, and back-to-top controls.

The site has not been deployed from this local folder. Follow the GitHub Pages steps above to publish it.
