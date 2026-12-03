# null.my

A simple static website hosted with GitHub Pages. No build command, package installation, or paid hosting plan is needed.

## Update the website

1. Open `index.html` in this repository.
2. Click the pencil to edit the page.
3. Commit your changes to `main`.
4. GitHub Pages automatically publishes the updated site, usually within a few minutes.

Keep the `CNAME` file containing `null.my` so future updates retain the custom domain.

## Hosting settings

Repository Settings → Pages:
- Source: Deploy from a branch
- Branch: `main`
- Folder: `/ (root)`
- Custom domain: `null.my`
- Enable Enforce HTTPS once GitHub finishes issuing the certificate.

## Cloudflare DNS

Website records use DNS only:

| Type | Name | Content |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | my-ix.github.io |

GitHub Pages redirects `www.null.my` to `null.my`. Existing mail records are managed separately in Cloudflare.

## Cost

GitHub Pages hosting for this public repository and HTTPS are free. Cloudflare DNS is on the Free plan. Domain registration and renewal remain payable to the domain registrar.

Reference: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
