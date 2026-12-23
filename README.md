# Adma Al-Twait: Portfolio

A static portfolio site (plain HTML, CSS and JavaScript, no build step), published with GitHub Pages at https://admatwait.github.io/

## Files

- `index.html`: the whole site (styles and scripts are inline)
- `404.html`: page shown for unknown addresses
- `assets/`: SafeLens video and screenshots used by `index.html`
  (`safelens-tour.mp4`, `safelens-poster.jpg`, `safelens-safe.jpg`, `safelens-malicious.jpg`, `safelens-history.jpg`, `safelens-chat.jpg`)

## Run locally

Open `index.html` in a browser, or serve the folder so video and assets load like they do online:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000

## Publish with GitHub Pages

1. Put `index.html`, `404.html`, `README.md` and the `assets/` folder in the root of the repository named `admatwait.github.io`.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. Wait 1–2 minutes. The site is live at https://admatwait.github.io/

To update the site, edit `index.html` on GitHub (pencil icon) or upload a new copy, then commit. Changes appear after a minute or two.
