# Quantum-Safe Index

**45 of 50 popular website platforms already use quantum-safe (hybrid ML-KEM) encryption.** Scan of 50 website builders, stores, web hosts, cloud hosts and CDNs on 2026-12-07, refreshed monthly.

Live, plain-words version: [quanready.com/quantum-safe-index](https://quanready.com/quantum-safe-index). Check your own site free: [quanready.com](https://quanready.com/#scan).

## Data

- [`data/latest.json`](data/latest.json) and [`data/latest.csv`](data/latest.csv): the latest scan, one row per platform.
- [`data/history/`](data/history): every monthly scan, by date.
- [`CHANGELOG.md`](CHANGELOG.md): which platforms changed status each month.
- How it is checked: [`METHODOLOGY.md`](METHODOLOGY.md).

Columns: `status` (Protected, Protected one small leftover, Not yet, Could not check), `pqGroup` (the hybrid key exchange agreed, e.g. X25519MLKEM768), `tls13`, `legacy` (TLS 1.0/1.1 still accepted), `grade` and `score` (QuanReady's 0-100 score), `cert` (certificate key), `checked` (`customer` = a live customer site on the platform, `company` = the company's own site).

## Results (2026-12-07)

### Website builders

| Platform | Quantum-safe (ML-KEM) | Grade |
|---|---|---|
| [Carrd](https://quanready.com/check/carrd) | Protected | B |
| [Framer](https://quanready.com/check/framer) | Protected | B |
| [GoDaddy Websites + Marketing](https://quanready.com/check/godaddy-websites) | Protected | B |
| [Google Sites](https://quanready.com/check/google-sites) | Protected, one small leftover | B |
| [Jimdo](https://quanready.com/check/jimdo) | Not yet | C |
| [Shopify](https://quanready.com/check/shopify) | Protected | A |
| [Square Online](https://quanready.com/check/square-online) | Protected | A |
| [Squarespace](https://quanready.com/check/squarespace) | Protected | B |
| [Strikingly](https://quanready.com/check/strikingly) | Protected | B |
| [Webflow](https://quanready.com/check/webflow) | Protected | B |
| [Weebly](https://quanready.com/check/weebly) | Protected | A |
| [Wix](https://quanready.com/check/wix) | Protected | B |
| [WordPress.com](https://quanready.com/check/wordpress-com) | Protected | A |

### Stores and creators

| Platform | Quantum-safe (ML-KEM) | Grade |
|---|---|---|
| [BigCommerce](https://quanready.com/check/bigcommerce) | Protected | B |
| [Blogger](https://quanready.com/check/blogger) | Protected, one small leftover | B |
| [Ecwid](https://quanready.com/check/ecwid) | Protected | B |
| [Ghost(Pro)](https://quanready.com/check/ghost) | Protected | B |
| [Gumroad](https://quanready.com/check/gumroad) | Protected | B |
| [Linktree](https://quanready.com/check/linktree) | Not yet | F |
| [Substack](https://quanready.com/check/substack) | Protected | B |

### Web hosts

| Platform | Quantum-safe (ML-KEM) | Grade |
|---|---|---|
| [Bluehost](https://quanready.com/check/bluehost) | Protected | B |
| [DreamHost](https://quanready.com/check/dreamhost) | Protected, one small leftover | B |
| [GoDaddy hosting](https://quanready.com/check/godaddy) | Protected | B |
| [HostGator](https://quanready.com/check/hostgator) | Protected | B |
| [Hostinger](https://quanready.com/check/hostinger) | Protected | B |
| [IONOS](https://quanready.com/check/ionos) | Not yet | D |
| [Kinsta](https://quanready.com/check/kinsta) | Protected | B |
| [Namecheap](https://quanready.com/check/namecheap) | Protected | A |
| [SiteGround](https://quanready.com/check/siteground) | Protected | B |
| [WP Engine](https://quanready.com/check/wp-engine) | Protected | B |

### Cloud and app hosts

| Platform | Quantum-safe (ML-KEM) | Grade |
|---|---|---|
| [Azure App Service](https://quanready.com/check/azure-app-service) | Protected, one small leftover | B |
| [Cloudflare Pages](https://quanready.com/check/cloudflare-pages) | Protected, one small leftover | B |
| [Firebase Hosting](https://quanready.com/check/firebase) | Protected | B |
| [GitHub Pages](https://quanready.com/check/github-pages) | Protected | B |
| [GitLab Pages](https://quanready.com/check/gitlab-pages) | Not yet | D |
| [Google App Engine](https://quanready.com/check/app-engine) | Protected | B |
| [Heroku](https://quanready.com/check/heroku) | Protected | B |
| [Netlify](https://quanready.com/check/netlify) | Protected | B |
| [Railway](https://quanready.com/check/railway) | Protected | A |
| [Render](https://quanready.com/check/render) | Protected | B |
| [Surge](https://quanready.com/check/surge) | Not yet | F |
| [Vercel](https://quanready.com/check/vercel) | Protected | B |

### CDN and security

| Platform | Quantum-safe (ML-KEM) | Grade |
|---|---|---|
| [Akamai](https://quanready.com/check/akamai) | Protected | A |
| [Amazon CloudFront](https://quanready.com/check/cloudfront) | Protected, one small leftover | B |
| [Bunny CDN](https://quanready.com/check/bunny) | Protected, one small leftover | B |
| [Cloudflare](https://quanready.com/check/cloudflare) | Protected, one small leftover | B |
| [Fastly](https://quanready.com/check/fastly) | Protected | B |
| [Gcore](https://quanready.com/check/gcore) | Protected | A |
| [Imperva](https://quanready.com/check/imperva) | Protected | B |
| [Sucuri](https://quanready.com/check/sucuri) | Protected | B |

## License and citing

Data is licensed under [CC BY 4.0](LICENSE). Reuse it freely with credit: "Quantum-Safe Index by QuanReady (https://quanready.com/quantum-safe-index)".

Results are a dated snapshot; settings can differ per plan or server. Platform names belong to their owners; QuanReady is not affiliated with them. Corrections: open an issue.
