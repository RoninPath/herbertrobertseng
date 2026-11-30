# Herbert Roberts Engineering website

Static site for **HerbertRobertsEng.com**. Home page, a Contact form, and stub pages for Patents, Ronin, and Work History. No build step: the folder is the site.

Do not publish or change DNS until Bert says to.

## Publishing recommendation: GitHub Pages

Best fit. Bert already has the GitHub account **RoninPath**, the site is plain HTML, adding a page later is just another file, and GitHub Pages is free with HTTPS. DNS can stay at GoDaddy (no nameserver change), which is safer if he uses GoDaddy email forwarding.

A bot or Bert can update the files; Bert does not have to learn a site builder.

### Steps (do not run these until Bert approves)

1. On GitHub, signed in as RoninPath, create a public repository. A simple name is `herbertrobertseng` (or `herbertrobertseng.com`).
2. Upload or push everything in this folder, including `CNAME`, `index.html`, the other HTML pages, and the `css`, `fonts`, and `images` folders. Keep the folder structure.
3. In the repo: **Settings → Pages**. Under "Build and deployment," set Source to **Deploy from a branch**. Choose the `main` branch and the `/ (root)` folder. Save.
4. Still on that Pages settings screen, under **Custom domain**, enter `herbertrobertseng.com` and save. GitHub will add or keep the `CNAME` file (it should contain `herbertrobertseng.com`). Optionally verify the domain first, which helps prevent someone else from using it.
5. After the domain is accepted, check **Enforce HTTPS**. The checkbox can take a few hours after DNS is correct.

### GoDaddy DNS records to change

In GoDaddy: Domain Portfolio → HerbertRobertsEng.com → **DNS**.

First, turn off any GoDaddy **forwarding** for this domain. Forwarding locks the root (`@`) A record and will undo the new records.

Remove any existing `A` or `AAAA` records for `@` (and any old `CNAME` for `www`) that do not match the list below. Do not add a wildcard (`*`) record.

Then add:

| Type | Name | Value |
|------|------|--------|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |
| CNAME | `www` | `RoninPath.github.io` |

The CNAME must point at `RoninPath.github.io`, not at a `*.pages.github.io` address and not at the repository name.

TTL can stay at GoDaddy's default, or 600 seconds if you want changes to settle faster later. DNS can take up to 24 hours. When HTTPS is ready, turn on **Enforce HTTPS** in the GitHub Pages settings.

Official reference: [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

### Why not the other hosts

- **Netlify** is a good fallback if Bert would rather drag this folder into a browser than use Git. Free HTTPS. At GoDaddy: one `A` record for `@` to `75.2.60.5`, and a `CNAME` for `www` to the site's `something.netlify.app` address. Delete any other `@` A or AAAA records, or the certificate may fail. Adding pages is still just adding files.
- **Cloudflare Pages** is also free and fast, but an apex domain (`herbertrobertseng.com`, not only `www`) works cleanly only if DNS moves to Cloudflare nameservers. That is a bigger change and can affect GoDaddy email forwarding.
- **Google Sites** is easy to click around in, but this design would have to be rebuilt in Google's editor, and typography control is weaker.
- **GoDaddy Website Builder** is usually a paid add-on, locks the site into GoDaddy, and would not use these HTML files as they are.


## Contact form (Formspree)

The Contact page sends messages through [Formspree](https://formspree.io). That works on GitHub Pages because the form posts to Formspree, not to the static host. The destination address is not in the HTML.

The form will not deliver until the placeholder ID is replaced:

1. Sign up at [formspree.io](https://formspree.io) with **HerbertRobertsEng@gmail.com**.
2. Create a new form. Formspree will show an endpoint such as `https://formspree.io/f/abcdxyz`.
3. In `contact.html`, find `YOUR_FORM_ID` in the form `action` and replace it with that ID (the `abcdxyz` part only, so the action reads `https://formspree.io/f/abcdxyz`).
4. Confirm the first test message if Formspree asks you to, so later submissions go through.

Leave the hidden `_gotcha` honeypot field in place. It is there to drop spam.

## Later pages

Patents, Ronin, and Work History are stub pages already in the nav. When they are ready, replace the stub text in `patents.html`, `ronin.html`, and `work-history.html`. No new host setup is required.
