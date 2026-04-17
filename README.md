# GitHub Pages Upload Folder

This folder is the clean package to upload to a new GitHub repository for GitHub Pages.

## Upload these contents to the repository root

- `index.html`
- `.nojekyll`
- `.github/workflows/deploy-pages.yml`
- `README.md`

## After upload

1. Make sure the branch is `main`.
2. In GitHub, open `Settings` -> `Pages`.
3. Set `Source` to `GitHub Actions`.
4. Open `Actions` and wait for `Deploy static site to GitHub Pages` to finish.
5. The site URL will appear in `Settings` -> `Pages`.
