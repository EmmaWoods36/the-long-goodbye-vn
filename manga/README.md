# The Long Goodbye — manga site preview

Open `index.html` in a web browser. No build step, package installation or API key required. Existing artwork is referenced from a pinned revision of the public visual-novel repository. It requires internet access. To host separately on GitHub Pages, create a new repository, upload the files and enable Pages for the root of the main branch. Do not overwrite the VN repository's index.html.

## Editorial boundaries
- Manga names: Airi Monroe and Tommy Mori; novel-only names are excluded. Airi is retained because it is the established manga spelling; the new spoken variation Iris is not treated as an automatic rename.
- Arc breakdowns follow the author's college (three semesters), Japan (three years), then US adulthood structure. Period subtitles are editorial labels, not reconstructed chapter titles. Later US fictional place names remain pending.
- The original 2,000+ page storyboard and hundreds of existing pages were not recovered in this session. The chapter reference list is deliberately partial and the reader will not pretend companion CGs are manga pages.
- The new First Snow opening is an editorial draft: Christmas outing, winter return, roommate, graduating friends, economics classes, café boundary, first day of class. The real-life intimate details and names are not published in this version. No lyrics or real recording are embedded.
- Existing game character cards/CGs are reused as clearly labeled companion imagery; not all original manga character cards have been located.

## Adding manga pages
In the `chapters` array in index.html, replace a chapter's empty `pages:[]` with its ordered page URLs or relative file paths, e.g. `pages:['manga/college/ch01/001.webp','manga/college/ch01/002.webp']`. The reader automatically enables navigation and saves progress on-device. Add new chapter records with a stable id, arc, title, status, synopsis and pages. Store final art files in organized chapter folders. The current version is a static preview, not a CMS, and not live-deployed. For a 2,000+ page archive, consider object storage/CDN rather than putting every full-resolution page directly in a git repository.