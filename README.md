# nicholaslorizio site — how to publish (free, GitHub Pages)

## 1. Create the GitHub account and repository
1. Sign up free at https://github.com. Account: **nicholaslorizio**.
2. Click **New repository**. Name it exactly `nicholaslorizio.github.io` (your username + `.github.io`). Set it to **Public**. Create it.

## 2. Upload the files
1. In the new repository, click **Add file → Upload files**.
2. Drag in everything from this folder (index.html, 404.html, robots.txt, sitemap.xml and the folders about, writing, book, contact, assets). Keep the folder structure.
3. Click **Commit changes**.
4. Go to **Settings → Pages**. Under "Build and deployment," choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
5. After a few minutes the site is live at https://nicholas.astutenexa.pro (the custom domain in the `CNAME` file; https://nicholaslorizio.github.io forwards to it)

**If your username is not `nicholaslorizio`:** every page and sitemap.xml contain `https://nicholas.astutenexa.pro`. Replace it with `https://YOURNAME.github.io` and remove the `CNAME` file before uploading (or ask Claude to rebuild).

## 3. Connect Google Search Console
1. Go to https://search.google.com/search-console and add a **URL prefix** property: `https://nicholas.astutenexa.pro/`
2. Choose the **HTML tag** method. Copy the `content="..."` code.
3. In `index.html`, replace the commented line `<!-- <meta name="google-site-verification" content="PASTE_CODE_HERE"> -->` with the real tag (no comment markers). Upload the updated file, then click **Verify**.
4. In Search Console, open **Sitemaps** and submit `sitemap.xml`.
5. Use **URL Inspection** on `https://nicholas.astutenexa.pro/about/` and click **Request indexing**.

## 4. Point every profile at the site
Add `https://nicholas.astutenexa.pro/about/` as the website on LinkedIn, X, Amazon Author Central and Goodreads.

## Later
- **Headshot:** replace `assets/headshot.jpg` with a new photo of the same name to update it everywhere.
- **New Breach Brief editions:** add a line to `writing/index.html` with the edition's LinkedIn link.
- **Custom domain:** `nicholas.astutenexa.pro` is a CNAME record at Porkbun pointing to `nicholaslorizio.github.io`. To change it, edit the DNS record, the `CNAME` file and the URLs in the pages and sitemap together.
