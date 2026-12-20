# shaygooding.com

My portfolio site. Plain HTML and CSS, hosted free on GitHub Pages. 

## Files

- `index.html`: the home page.
- `css/site.css`: colors, fonts, and layout for every page.
- `work/`: one write-up page per project (a project report as a web page).
- `images/`: the small diagrams on the project cards. They are made-up illustrations, never real Navy documents or data.
- `images/reports/`: figures copied from project reports for the write-up pages.
- `CNAME`: tells GitHub Pages to serve the site at www.shaygooding.com. Do not delete it.

## Rules for the content

- Facts must match my master resume (Shay_Gooding_Resume_Master_2pg).
- Plain language, no em dashes.
- Never mention Microsoft Fabric. SWRMC dates are 2013 to Sep 2025.

## Add a Data & AI project

1. Open `index.html` and search for `DATA PROJECT TEMPLATE`.
2. Copy the `<article class="work">` block.
3. Paste it inside the `Data & AI Projects` section where you want the card.
4. Fill in the title, dates, description, my role, methods, result tags, and links.
5. Add a diagram to `images/` (an SVG about 160 x 120) and point the `<img>` at it.

## Add a Strategy & Programs case study

Same steps, but search for `CASE STUDY TEMPLATE`. Each case study has Problem, What I did, Result, and My role.

## Add a link to an existing card

Search for `LINKS:` inside the card and replace `Write-up coming` with links, for example:

```html
<p class="links"><a href="https://github.com/shaygooding/REPO">Code</a> <a href="writeups/capstone.html">Write-up</a></p>
```

## Add a write-up page

1. Copy `work/narrative-shift.html` and rename it (for example `work/capstone.html`).
2. Replace the text section by section (search for `SECTION:`). Keep the "My role" box and credit every teammate accurately.
3. Put figures in `images/reports/` and link them as `../images/reports/FILE.jpg`.
4. On the home page, link the card title and add a `Write-up` link to the new page.

## Domain setup (already done)

The domain shaygooding.com is registered with Squarespace Domains and points to GitHub Pages. Google Workspace email runs on the same domain, so do not touch any MX, TXT, or Google Workspace records.

GitHub Pages DNS records, for reference:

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
