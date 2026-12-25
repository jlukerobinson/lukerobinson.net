# LukeRobinson.net

A one-page site with my bio and links. Built with Hugo and the L1nkr theme.

**Why:** give LukeRobinson.net a simple home that points people to my profiles, with the same wording everywhere.

## Edit it

- Bio and links: `hugo.yaml`
- Photo: replace `assets/author.png` with a square image of the same name
- Browser tab icon: `assets/icon.png`. Share preview image: `static/thumbnail.png`

Every change saved to `main` republishes the site.
Site launched December 24, 2026

## Go live (once)

1. Create a public repo on GitHub and add these files, including the `.github` folder.
2. Settings > Pages > Source: **GitHub Actions**.
3. Settings > Pages > Custom domain: `lukerobinson.net`. GitHub shows the DNS records to add at your domain registrar.
4. Actions > run the publish workflow. Turn on **Enforce HTTPS** once GitHub offers it.

## Sources

- Theme: L1nkr by Christian Olsen, MIT license, https://github.com/Chrede88/L1nkr (copied into `themes/l1nkr` Dec 24, 2026)
- Bio wording: my GitHub profile, https://github.com/jlukerobinson
- Three theme files are adjusted in `layouts/`: icon labels, smaller bio text, license line in the footer
