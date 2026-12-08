# VASTRA // STUDIO

Static VASTRA Studio website with a GitHub Actions deployment workflow configured for Node.js 24-compatible Pages actions.

## Publish / update on GitHub Pages

1. Extract this ZIP.
2. Upload **all files and folders**, including the hidden `.github` folder, to the root of your repository and commit to `main`.
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment → Source**, select **GitHub Actions** (not **Deploy from a branch**).
5. Open the **Actions** tab and wait for **Deploy VASTRA Studio to GitHub Pages** to finish successfully.
6. Open the URL shown under **Settings → Pages**.

## Included

- `index.html` — complete website (embedded CSS and JavaScript)
- `.nojekyll`
- `.github/workflows/deploy.yml` — custom Pages workflow

## Notes

- The custom workflow uses `actions/checkout@v5`, `actions/upload-pages-artifact@v5`, and `actions/deploy-pages@v5` to avoid the Node.js 20 `upload-artifact@v4` warning from GitHub's managed branch-deployment workflow.
- Product/lookbook photos use Unsplash and fonts use Google Fonts, requiring an internet connection.
- The contact form currently shows a front-end confirmation only; it does not store or send enquiries.
