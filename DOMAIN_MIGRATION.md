# Domain Migration & Redirect Guide — Siva Type & Computers

The codebase (canonical URL, Open Graph, Twitter/X cards, JSON-LD structured data, [`robots.txt`](robots.txt), and [`sitemap.xml`](sitemap.xml)) has been updated from the previous `pages.dev` URLs to **`https://sivatypecomputers.in/`**.

---

## Why There Is No `_redirects` File for `*.pages.dev` -> `sivatypecomputers.in`

In **Cloudflare Pages**, a repository `_redirects` file only supports same-origin relative path routing (`/* /...`) and **does not support cross-origin host-to-host redirects** (for example, redirecting `sivacomputers.pages.dev` or `siva-computers.pages.dev` to `sivatypecomputers.in`). Putting host URLs into `_redirects` is not supported and can cause invalid rules or routing issues.

Instead, Cloudflare provides account-level **Bulk Redirects** to perform permanent `301` hostname redirects while preserving paths and query parameters without loops.

---

## Cloudflare Configuration Steps

### Step 1: Verify Custom Domain in Cloudflare Pages (`siva-computers`)
1. Open **Cloudflare Dashboard** &rarr; **Workers & Pages** &rarr; select project **`siva-computers`**.
2. Go to **Custom domains** &rarr; confirm **`sivatypecomputers.in`** (and **`www.sivatypecomputers.in`**, if used) shows **Active** SSL/DNS.

### Step 2: Permanent 301 Redirects via Cloudflare Bulk Redirects
1. In **Cloudflare Dashboard**, go to **Account Home** &rarr; **Bulk Redirects**.
2. Create a new Bulk Redirect List (content type: **Redirect**).
3. Add these redirect entries (adjust if only one `.pages.dev` subdomain is active):
   - **Source URL:** `siva-computers.pages.dev` &rarr; **Target URL:** `https://sivatypecomputers.in` | **Status:** `301`
   - **Source URL:** `sivacomputers.pages.dev` &rarr; **Target URL:** `https://sivatypecomputers.in` | **Status:** `301`
   - **Source URL:** `www.sivatypecomputers.in` &rarr; **Target URL:** `https://sivatypecomputers.in` | **Status:** `301`
4. Enable these options on each entry to preserve paths & query parameters safely:
   - **Subpath matching:** Checked
   - **Preserve path suffix:** Checked
   - **Preserve query string:** Checked
   - **Include subdomains:** Unchecked on `sivatypecomputers.in`; optionally checked on `*.pages.dev` only if preview URLs should also redirect.
5. Save the list and create/deploy the **Bulk Redirect Rule** using that list.

> **Loop prevention:** Only `siva-computers.pages.dev`, `sivacomputers.pages.dev`, and `www.sivatypecomputers.in` should appear as **Source URLs** pointing to apex `https://sivatypecomputers.in`. Never add `sivatypecomputers.in` as a source redirecting back to `pages.dev` or `www`.

---

## Step 3: Google Search Console & Business Profile
1. Verify **`https://sivatypecomputers.in/`** in **Google Search Console** (DNS TXT verification or using `<meta name="google-site-verification" content="lmdMXw7dGG_b4A9XhYrVvvihvDLQZzUwLYzNyM0yL90" />`).
2. Submit **`https://sivatypecomputers.in/sitemap.xml`**.
3. Use **Settings &rarr; Change of Address** from the previous `pages.dev` property to `sivatypecomputers.in` once the `301` redirects are active.
4. Update the website link in your **Google Business Profile** to `https://sivatypecomputers.in/`.
