# Avaneesh Oti – Portfolio

A single-page portfolio in plain HTML, CSS and JavaScript. No build step.

## Resume

An ATS-friendly resume, two A4 pages, with an editable Word copy stored alongside it in this repo.

- [Resume (PDF)](resume/Avaneesh-Oti-Resume.pdf)
- [Resume (Word, editable)](resume/Avaneesh-Oti-Resume.docx)
- [Sources, additions and things to confirm](resume/RESUME-NOTES.md)

## Put it on GitHub Pages

```bash
git init
git add .
git commit -m "Add portfolio"
git branch -M main
git remote add origin https://github.com/<username>/portfolio.git
git push -u origin main
```

Then open **Settings → Pages**, set **Source** to `Deploy from a branch`, choose `main` and `/ (root)`, and save.

## Updating

- Resume download: replace `assets/Avaneesh-Oti-Resume.pdf` (keep the same file name). Only the PDF is published, so there is no editable copy online.
- Photo: replace `assets/profile.jpg`.
- Add live links to Scam Reporter, SevisBirth and NoteKeep in `index.html` if they are deployed. Keep source code private; projects link to the live site only.
