# sukhlabs.ai — purchase & DNS guide

The site currently serves at **https://sandhusukhdeep2.github.io/sukhlabs/**.
The `CNAME` file is deliberately **not** in the repo yet: while a CNAME exists, GitHub
redirects the default github.io URL to the custom domain, so adding it before DNS
resolves would break the live link. Add it only after step 2 below is done (step 3).

## 1. Buy the domain (~AU$60–75/yr)

Verified available via RDAP on 25 Dec 2026. Any registrar works; two good ones:

**Porkbun (porkbun.com)**
1. Search `sukhlabs.ai` → Add to cart → checkout (WHOIS privacy included free).
2. Payment: card / PayPal.

**Namecheap (namecheap.com)**
1. Search `sukhlabs.ai` → add to cart → enable **WhoisGuard free** (default for .ai) → checkout.

Avoid registrar-bundled "hosting"; GitHub Pages hosts the site for free.

## 2. Point DNS at GitHub Pages

At the registrar's DNS management page for `sukhlabs.ai`, delete any placeholder/ parking
records (`A` pointing elsewhere, `AAAA`, catch-all `CNAME`), then add:

| Type  | Host | Value                 | TTL  |
|-------|------|-----------------------|------|
| A     | @    | 185.199.108.153       | 600  |
| A     | @    | 185.199.109.153       | 600  |
| A     | @    | 185.199.110.153       | 600  |
| A     | @    | 185.199.111.153       | 600  |
| CNAME | www  | sandhusukhdeep2.github.io | 600 |

(Propagation typically 5–30 min. Check: `dig +short sukhlabs.ai` should return the four IPs.)

## 3. Attach the domain + enable HTTPS (after DNS resolves)

```bash
cd ~/Desktop/opencode/sukhlabs
echo "sukhlabs.ai" > CNAME && git add CNAME && git commit -m "sukhlabs.ai" && git push
gh api repos/sandhusukhdeep2/sukhlabs/pages -X PATCH -f https_enforced=true
```

Then in `index.html`, update `canonical`, `og:url` and `twitter` URLs from
`https://sandhusukhdeep2.github.io/sukhlabs/` to `https://sukhlabs.ai/`, and push.
GitHub will redirect www → apex once the CNAME resolves.

## 4. Verify

```bash
curl -I https://sukhlabs.ai          # 200 + GitHub-Fastly headers
```
