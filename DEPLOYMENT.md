# Deployment & Custom Domain Guide (`neopmx.com`)

NeoPMx is rendered from Quarto + R source via GitHub Actions (`.github/workflows/publish.yml`) and hosted on **GitHub Pages** with **`neopmx.com`** managed in **Cloudflare DNS**.

- **Build & deploy:** GitHub Actions (`quarto render` → `_site/` → `actions/deploy-pages@v4`) on every push to `main`.
- **Canonical domain:** `https://neopmx.com/`
- **Legacy URL redirect:** GitHub Pages automatically issues HTTP `301` redirects from `https://ryancrass.github.io/neopmx/*` and `https://www.neopmx.com/*` to `https://neopmx.com/*`.
- **No `CNAME` file required:** Because deployment uses GitHub Actions (`actions/deploy-pages@v4`) rather than branch-based publishing, the custom domain is stored in GitHub repository settings instead of a `CNAME` file in the repository.

---

## 1. Verify `neopmx.com` on Your GitHub Account (Recommended)

Verifying the domain prevents anyone else on GitHub from claiming `neopmx.com` if the repository is ever renamed or deleted.

1. Go to **GitHub → Settings (Personal) → Pages → Verified domains → Add a domain**.
2. Enter `neopmx.com` and copy the generated `TXT` record name (`_github-pages-challenge-ryancrass`) and value.
3. In the **Cloudflare Dashboard**, select `neopmx.com` → **DNS → Records → Add record**:
   - **Type:** `TXT`
   - **Name:** `_github-pages-challenge-ryancrass`
   - **Content:** *(paste the verification token from GitHub)*
   - **TTL:** Auto
4. Return to GitHub and click **Verify**.

---

## 2. Configure Cloudflare DNS Records

In the **Cloudflare Dashboard**, select `neopmx.com` → **DNS → Records**. Remove any default registrar parking `A`/`AAAA`/`CNAME` records for `@` or `www`, then add the following GitHub Pages records:

| Type | Name | Target / Value | Proxy status | TTL |
| :--- | :--- | :--- | :--- | :--- |
| `A` | `@` | `185.199.108.153` | **DNS only (grey cloud)** | Auto |
| `A` | `@` | `185.199.109.153` | **DNS only (grey cloud)** | Auto |
| `A` | `@` | `185.199.110.153` | **DNS only (grey cloud)** | Auto |
| `A` | `@` | `185.199.111.153` | **DNS only (grey cloud)** | Auto |
| `AAAA` | `@` | `2606:50c0:8000::153` | **DNS only (grey cloud)** | Auto |
| `AAAA` | `@` | `2606:50c0:8001::153` | **DNS only (grey cloud)** | Auto |
| `AAAA` | `@` | `2606:50c0:8002::153` | **DNS only (grey cloud)** | Auto |
| `AAAA` | `@` | `2606:50c0:8003::153` | **DNS only (grey cloud)** | Auto |
| `CNAME` | `www` | `ryancrass.github.io` | **DNS only (grey cloud)** | Auto |

> **Why DNS only (grey cloud)?**
> GitHub Pages runs an ACME HTTP-01 challenge directly against your apex and `www` records to issue and auto-renew its Let's Encrypt TLS certificate, and already serves the site behind Fastly's global CDN. Enabling Cloudflare's orange-cloud proxy before GitHub verifies DNS will block certificate provisioning, and using Cloudflare's `Flexible` SSL mode with GitHub's `Enforce HTTPS` causes an infinite redirect loop.
>
> *(Optional)* If you later want Cloudflare's orange-cloud proxy (e.g., for Cloudflare WAF or edge analytics), only enable it **after** GitHub's HTTPS certificate is active, and set **Cloudflare → SSL/TLS → Overview** to **Full (strict)**.

---

## 3. Attach `neopmx.com` in GitHub Pages Settings

1. Open `https://github.com/ryancrass/neopmx/settings/pages`.
2. Confirm **Source** is set to **GitHub Actions**.
3. Under **Custom domain**, enter `neopmx.com` and click **Save**.
4. Wait for the **DNS check successful** message (usually 1–5 minutes) and for GitHub to provision the Let's Encrypt TLS certificate (typically 5–15 minutes).
5. Check **Enforce HTTPS** once the checkbox becomes enabled.
6. Update the repository's **About** sidebar Website link on `https://github.com/ryancrass/neopmx` from `https://ryancrass.github.io/neopmx/` to `https://neopmx.com`.

---

## 4. Push Repo Updates & Verify

Push the updated `_quarto.yml`, `README.md`, `README.Rmd`, and `DEPLOYMENT.md` to `main` so GitHub Actions re-renders the site with `site-url: https://neopmx.com` (generating `sitemap.xml` and OpenGraph metadata), then run this verification checklist:

```bash
# Confirm DNS resolves to GitHub Pages
dig +short A neopmx.com
dig +short CNAME www.neopmx.com

# Confirm HTTPS works on apex and legacy/www URLs return 301 redirects
curl -I https://neopmx.com/
curl -I https://www.neopmx.com/
curl -I https://ryancrass.github.io/neopmx/
curl -I https://ryancrass.github.io/neopmx/talks/01-agentic-pmx/01-agentic-pmx.html
```

- [ ] `https://neopmx.com/` returns `HTTP/2 200` with a valid TLS certificate.
- [ ] `https://www.neopmx.com/` returns `301` → `https://neopmx.com/`.
- [ ] `https://ryancrass.github.io/neopmx/` returns `301` → `https://neopmx.com/`.
- [ ] `https://ryancrass.github.io/neopmx/talks/01-agentic-pmx/01-agentic-pmx.html` returns `301` → `https://neopmx.com/talks/01-agentic-pmx/01-agentic-pmx.html`.
- [ ] `https://neopmx.com/sitemap.xml` exists and lists `https://neopmx.com/` URLs.
- [ ] Opening Talk 01 and clicking the **Home** badge returns cleanly to `https://neopmx.com/`.
