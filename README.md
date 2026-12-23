# Operating Systems – Complete Study Notes

A self-contained static HTML revision site for B.Sc. (H) Computer Science, Semester III.

## Deploy with GitHub Pages

1. Create a new GitHub repository.
2. Upload `index.html` to the **root** of the repository.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/(root)`, then save.
6. After GitHub Pages publishes the site, open the URL shown in the Pages settings.

## Notes

- The site is plain HTML, CSS and JavaScript; no build step, package manager or external CDN is required.
- The search box, expandable syllabus navigation and revision checkboxes work in a browser.
- Checklist progress is stored in the visitor's browser using `localStorage`; it is not synced between devices.
- Use the prescribed textbook and lecturer notes as the final authority where section numbering differs.
