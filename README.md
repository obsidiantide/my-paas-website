# my-paas-website

Lab 2 (Cloud technologies, AzTU): static website deployed on PaaS - GitHub Pages.

The whole site is a single `index.html` with inline CSS, no build step and no dependencies. It adapts to small screens and follows the system light/dark theme.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy to GitHub Pages

1. Push the repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute the site is available at `https://<user>.github.io/my-paas-website/`.

Every push to `main` redeploys the site automatically.
