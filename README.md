# Brynna Bentz portfolio site

## Edit the text (the site styling lives inside header.html)
Open index.qmd (About), research.qmd, service.qmd or cv.qmd in any text editor (VS Code is free). The text is plain Markdown. Photos live in images/.

## Rebuild the site
1. Install Quarto: https://quarto.org/docs/get-started/
2. In this folder run: quarto render
3. The finished site is written to the docs/ folder.

## Update the CV PDF
After editing cv.qmd, run quarto render, open docs/cv.html in Chrome, choose Print, Save as PDF (Letter, margins Default, turn off Headers and footers), and save it over files/Brynna_Bentz_CV.pdf. Then run quarto render again.

## Put it online with GitHub Pages
1. Create a free account at github.com.
2. Click New repository. Name it brynnabentz.github.io (replace with your username) for a clean address, make it Public, and create it.
3. Click "uploading an existing file" and drag in everything from this folder (including the docs folder and the hidden docs/.nojekyll file if your browser shows it). Commit.
4. Go to Settings, then Pages. Under Branch choose main and the /docs folder, then Save.
5. After a minute or two your site is live at https://YOURUSERNAME.github.io.
To update later, edit, run quarto render, and upload the changed files again.
