# Jake Tibotibo — Multimedia Editor Portfolio

A responsive, accessible personal portfolio built as a dependency-free static site. It presents Jake's professional background, creative toolkit, selected image-editing work, education, and contact details.

## Repository structure

```text
.
├── index.html
├── styles.css
├── script.js
├── .nojekyll
└── assets
    ├── documents
    │   └── Jake-Tibotibo-CV.docx
    └── images
        ├── cinematic-couple-edit.png
        ├── jakos-cooking-menu.jpg
        ├── resilient-poster-edit.png
        └── spiderman-portrait-edit.png
```

## Preview locally

No build process is required. Open `index.html` in a browser, or serve the folder with any local static server.

## Deploy to GitHub Pages

1. Create a new GitHub repository and upload every file and folder from this project.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` folder, then save.
5. GitHub will publish the portfolio at the Pages URL shown in that settings panel.

## Customize

- Update text and project details in `index.html`.
- Adjust colors and typography in the variables at the top of `styles.css`.
- Replace portfolio files in `assets/images`, keeping filenames consistent or updating their paths in `index.html`.
- Replace `assets/documents/Jake-Tibotibo-CV.docx` whenever the résumé changes.

## Accessibility

The site includes semantic landmarks, keyboard-accessible controls, visible focus states, descriptive image text, a skip link, responsive navigation, and reduced-motion support.

## License

Site code is available under the MIT License. Portfolio images and personal content remain © Jake Tibotibo and may not be reused without permission.
