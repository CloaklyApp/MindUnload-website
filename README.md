# MindUnload Website

Official website for **MindUnload** — the private, on-device thought dump for iOS.

This static site provides the three URLs required for App Store Connect:

| Purpose | URL (GitHub Pages) | File |
|---|---|---|
| **Marketing URL (homepage)** | `https://cloaklyapp.github.io/MindUnload-website/` | `index.html` |
| **Privacy Policy URL** | `https://cloaklyapp.github.io/MindUnload-website/privacy.html` | `privacy.html` |
| **Support URL** | `https://cloaklyapp.github.io/MindUnload-website/support.html` | `support.html` |

Custom domain: `mindunload.cloakly.ai` (see `CNAME` — requires a DNS CNAME record pointing to the Pages host and enabling Pages in repo settings).

## Structure

```
index.html      # Marketing homepage: hero, features, how-it-works, FAQ, CTA
privacy.html    # Privacy Policy + Terms of Service (#terms anchor)
support.html    # Support Center: quick answers + email contact
css/style.css   # Single stylesheet, MindUnload Verdant palette
assets/logo.png # App icon (256px)
CNAME           # GitHub Pages custom domain
```

## App Store Connect mapping

When filling in App Store information:

- **Privacy Policy URL**: the `privacy.html` URL above
- **Support URL**: the `support.html` URL above
- **Marketing URL**: the homepage URL above

## Updating

Edit the HTML files directly and push to `main`. GitHub Pages redeploys automatically. No build step.
