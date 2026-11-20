# shaygooding.com

My portfolio site. Plain HTML and CSS in one file (`index.html`), hosted free on GitHub Pages.

## Files

- `index.html`: the whole site. Styles are in the `<style>` block at the top. Content starts at `<body>`.
- `CNAME`: tells GitHub Pages to serve the site at www.shaygooding.com. Do not delete it.
- `resume.pdf`: my resume (add this file yourself; the "Resume (PDF)" button links to it).

## Add a new project

1. Open `index.html` and search for `PROJECT CARD TEMPLATE`.
2. Copy the `<article class="card">` block from the template.
3. Paste it inside `<div class="cards">` where you want it to appear (cards show in order).
4. Fill in the title, question, methods, result, and link. Save and push.

## Update the resume

Upload the new PDF with the same name, `resume.pdf`, so it replaces the old one.

## First-time setup: GitHub Pages and the domain

### 1. Put the site on GitHub
1. On GitHub, create a new **public** repository named exactly `shaygooding.github.io`.
2. Upload `index.html`, `CNAME`, `README.md`, and `resume.pdf` (Add file > Upload files > Commit).
3. Go to the repo's **Settings > Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
4. After a minute or two, the site is live at https://shaygooding.github.io.

### 2. Verify the domain (recommended, protects against takeover)
1. Click your profile photo > **Settings > Pages** (account settings, not the repo).
2. Click **Add a domain**, enter `shaygooding.com`, and GitHub shows a TXT record.
3. Add that TXT record in Squarespace under Custom records (Host and Data exactly as GitHub shows), then click **Verify** on GitHub.

### 3. Point the domain at GitHub (Squarespace Domains)
My domain came from Google Domains, which moved to Squarespace. Google Workspace email runs on the same domain, so **do not touch any MX, TXT, or Google Workspace records**. Only the website records change.

1. Go to https://domains.squarespace.com and sign in (use "Continue with Google" with the account that owned the domain).
2. Click **shaygooding.com > DNS** (or **DNS settings**).
3. If a Squarespace website is connected to this domain, disconnect it first (in that site's Settings > Domains). Otherwise its records will clash.
4. Find the **Squarespace Defaults** preset (A records to Squarespace and a `www` CNAME to `ext-sq.squarespace.com`). Delete that preset with its trash icon. Leave the **Google Workspace** preset alone.
5. Under **Custom records**, click **Add record** and add each of these:

| Host | Type  | Data                     |
|------|-------|--------------------------|
| @    | A     | 185.199.108.153          |
| @    | A     | 185.199.109.153          |
| @    | A     | 185.199.110.153          |
| @    | A     | 185.199.111.153          |
| @    | AAAA  | 2606:50c0:8000::153      |
| @    | AAAA  | 2606:50c0:8001::153      |
| @    | AAAA  | 2606:50c0:8002::153      |
| @    | AAAA  | 2606:50c0:8003::153      |
| www  | CNAME | shaygooding.github.io    |

6. Leave TTL at the default. If it says a `www` record already exists, delete the old one first.
7. Send yourself a test email afterward to confirm email still works.

### 4. Finish in GitHub
1. Back in the repo's **Settings > Pages**, confirm "Custom domain" shows `www.shaygooding.com`. If not, type it and Save.
2. Wait for the DNS check to pass (often minutes, can take up to 24 hours).
3. Check **Enforce HTTPS** once it is available.

Both shaygooding.com and www.shaygooding.com will then open the site.
