# Pingping Yin — Academic Homepage

A lightweight, self-contained academic website inspired by the layout of AcademicPages, written independently in HTML, CSS and JavaScript. No Jekyll, Ruby, Node.js or build step is required. The navigation switches between five sections; without JavaScript all sections remain readable. The site works on desktop and mobile.

## 1. Local preview

Open `index.html` in Chrome, Edge, or Firefox. The five tabs, publication links, and public CV are ready to use. The CV tab supports downloading `assets/Pingping_Yin_CV.pdf`, printing or saving to PDF.

## 2. Publish on GitHub Pages

Use the GitHub account you have selected for public hosting. Replace `YOUR_USERNAME` below with its username.

1. Sign in to GitHub and create a public repository named **`YOUR_USERNAME.github.io`** (use the actual lowercase hostname). If this repository already exists, back it up and inspect it before making changes.
2. Upload the extracted files directly into the repository root, not into a nested directory. Ensure `index.html` is at the top level. Also upload `.nojekyll` (create it directly on GitHub if hidden files are not included by your file picker).
3. Commit the files to `main`.
4. Open **Settings → Pages → Build and deployment → Source → Deploy from a branch**. Choose `main` and `/(root)`, then click **Save**.
5. After a successful deployment, visit `https://YOUR_USERNAME.github.io/`.

Official guide: https://docs.github.com/en/pages/quickstart

Alternatively, from the extracted folder (assuming you created an empty repository and have Git credentials configured):

```bash
git init
git add index.html README.md .nojekyll assets/Pingping_Yin_CV.pdf
git commit -m "Create academic homepage"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_USERNAME.github.io.git
git push -u origin main
```

If you initialized the remote with a README or it already contains files, clone the existing repository first and copy the website files into it rather than force-pushing.

## 3. Customize

- **Portrait:** The profile photo is embedded directly in `index.html` as a JPEG data URL. No separate image file is required for local preview or deployment. To change it, replace the data URL in the avatar image with a new image data URL or a path to an uploaded image.
- **Google Scholar / ORCID / LinkedIn:** Add your confirmed public links in `profile-links`. No unverified profiles have been added.
- **Content:** Search for the desired section ID (`home`, `publications`, `experience`, `teaching`, `cv`) in `index.html`. The HTML sections are editable with VS Code or GitHub's built-in editor.
- **CV PDF:** The current CV is an abridged public web CV. If you have a separate public PDF with personal details removed, add it to the repository and link it on the CV page. Do not upload a private resume containing personal phone numbers by default.
- **New papers:** Add a publication block in the Publications section. Only announce acceptance or publication when it is confirmed.
- **Research Notes / Talks:** Add another section, a matching navigation link, and `data-title` when there is real content ready to publish.

## 4. Review before publishing

- Confirm that the hosting account is suitable for public release. A GitHub Pages hostname can itself disclose the associated account.
- Confirm that the institutional email and academic/industry experience may appear publicly.
- The supplied portrait is already embedded; add only verified public profile links if desired.
- The content is synchronized with the V6 CV; paper titles follow the public arXiv abstract pages (including the revised TRJ title). The site omits unpublished SM-VTI extended-experiment metrics and private contact details. All are labeled preprints; no submission or acceptance status is asserted.
- Direct links to the personal GitHub account and SM-VTI code repository are temporarily omitted from the site to reduce cross-linking during anonymous review. This does not establish that the hosting account or submitted anonymous repository is compliant; inspect those separately before publishing.
- The original CV PDF is intentionally not included: it contains a personal phone number. The web CV uses only selected public-facing information from it.

## 5. Future quantitative research projects

The public site intentionally does not include a separate quantitative research tab yet. Once you have completed a real project, add a navigation link and a matching section with `id="quant"` and `data-title="Quantitative Research"`. Include the actual data, methodology, out-of-sample results, limitations, and verified public project links. The existing navigation script automatically supports new sections.


## V10 page layout
Home retains the introduction, Research Interests, and Education; GPA and rank use regular text weight. Publications displays the title, authors, preprint status, a short abstract-style summary based on the public arXiv versions, and arXiv/PDF links for each paper. The summaries are not verbatim abstracts. Previous #research links continue to work. The public English CV PDF is unchanged.

- **Email:** The sidebar displays the full email address with a mailto link. Opening mailto requires a configured mail app; the address can also be selected and copied manually.

## V13 contact link
The full institutional email address is displayed as a standard mailto link, with no copy button.
