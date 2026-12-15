# Respawn.lk

A plain HTML and CSS website (no JavaScript). Files:

- index.html, games.html, how-it-works.html, about.html
- style.css

## Put it on GitHub Pages

1. Create a new public repository on GitHub, for example `respawn-lk`.
2. Upload all the files in this folder (keep index.html in the main folder, not inside another folder).
3. Go to Settings > Pages. Under "Build and deployment" choose "Deploy from a branch", pick the `main` branch and the `/ (root)` folder, then Save.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/respawn-lk/`.

## Use respawn.lk (optional)

1. In Settings > Pages, type `respawn.lk` in "Custom domain" and Save. GitHub adds a CNAME file for you.
2. At the place where you manage the DNS for respawn.lk, add these records:
   - A records for `@` pointing to 185.199.108.153, 185.199.109.153, 185.199.110.153 and 185.199.111.153
   - A CNAME record for `www` pointing to `YOUR-USERNAME.github.io`
3. Wait for DNS to update, then tick "Enforce HTTPS" in Settings > Pages.

If your registrar does not let you edit DNS records, check with them first. GitHub's own guide is at https://docs.github.com/pages
