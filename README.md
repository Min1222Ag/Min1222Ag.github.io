# Min1222Ag · Academic Homepage

A static GitHub Pages site for an AI security research profile.

## Edit the profile

- Update the name, biography, research interests, and education in `index.html`. Update the page title and description in the document head when adding a real name or affiliation.
- Replace the note in the **Publications** section with a list of actual papers. A citation can follow this structure:

  ```html
  <ul class="entry-list">
    <li class="entry">
      <h3>Paper title</h3>
      <p>Author list. <i>Conference or journal</i>, year.</p>
    </li>
  </ul>
  ```

  Link the title to the DOI or publisher page when available. Add any public email, Google Scholar, or ORCID links to the profile links beside GitHub.
- **Print CV** opens the browser’s print dialog, which can also save a PDF.

## Preview and publish

Run `python3 -m http.server 8000 --bind 127.0.0.1` from the repository root to preview on port 8000.

For GitHub Pages, use **Settings → Pages → Deploy from a branch** with `main` and `/ (root)`.
