# kevinarifin.com

One static page. No build, framework, fonts, dependencies, or active JavaScript.
Preview with `python3 -m http.server 8000`, then open http://localhost:8000.
GitHub Pages publishes `main`; `pixel-home` is an unpublished proposal. Do not
merge it until Kevin approves the screenshots.

## Art

`assets/kevin.svg` is original pixel art authored directly as SVG on a 64×64 grid:
a little avatar carrying an oversized pointer. It is an imagined stand-in for
Kevin, not a photo-based likeness. No generated image or stock asset was used.
The contact link uses Kevin's existing public X handle.

## Analytics (disabled)

Cloudflare Web Analytics is the selected free, cookieless counter, using the
same Cloudflare account that already owns DNS. No additional analytics service
or account is needed. The beacon in `index.html` is inside an HTML comment with
only `CLOUDFLARE_WEB_ANALYTICS_TOKEN`; it sends no requests and collects nothing.
Do not add a real token until Kevin enables the site in the Cloudflare dashboard.

Public DNS checked on 2026-12-04: nameservers are ashley.ns.cloudflare.com and
hal.ns.cloudflare.com. The apex resolves to 185.199.108.153, 185.199.109.153,
185.199.110.153, and 185.199.111.153 (GitHub Pages), with no AAAA answer.
These origin addresses indicate DNS-only, not orange-cloud proxying; this is a
public-DNS inference, not an authenticated inspection of the dashboard setting.

Kevin should add kevinarifin.com under Cloudflare Web Analytics and obtain the
site beacon token from Manage site. After approval, replace the placeholder and
uncomment the snippet for manual setup, then verify visits in the dashboard.
If the site becomes proxied and automatic setup is enabled, Cloudflare injects
the beacon: no repository snippet is needed. Leave the manual snippet disabled
to avoid double counting. DNS/proxy settings were not changed.

Setup: https://developers.cloudflare.com/web-analytics/get-started/
Proxy behavior: https://developers.cloudflare.com/dns/proxy-status/
Ad blockers can undercount visits; this measures traffic, not verified people.
