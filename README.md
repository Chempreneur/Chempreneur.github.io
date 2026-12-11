# Website: V. Vinay K. Doddapaneni

Live address once published: **https://chempreneur.github.io**

## Still to fill in
- `index.qmd`: LinkedIn URL and Google Scholar ID (search for `YOUR-`; Scholar also appears in `publications.qmd`)
- `files/`: `photo.jpg`, `cv-academic.pdf`, `resume-industry.pdf`, `research-statement.pdf`, `teaching-statement.pdf`
- `teaching.qmd`: 2–3 sentences of teaching philosophy
- `research.qmd`: check the drafted vision statement
- `projects/lunar-recycling.qmd`: your specific contribution
- Optional: add DOI links in `publications.qmd` (only [1] has one)

## Publish
1. Install Quarto: https://quarto.org/docs/get-started/
2. On GitHub (account **Chempreneur**), create a public repository named exactly `Chempreneur.github.io`.
3. In this folder:
   ```
   git init && git add . && git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/Chempreneur/Chempreneur.github.io.git
   git push -u origin main
   quarto publish gh-pages
   ```
4. After that, every push to `main` republishes the site automatically (see `.github/workflows/publish.yml`).

Preview locally at any time with `quarto preview`.
