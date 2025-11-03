
v5.0 Smart Adaptive WebApp — Launch Package
Primary domain (canonical): http://danialhafiz.eu.org/
Mirror domain: https://sandbox-danialhafiz.netlify.app/

Included:
- index.html (Adaptive + Splash + simple animations)
- manifest.json (PWA)
- sw.js (service worker caching)
- assets/icons/* (app icons)
- robots.txt, sitemap.xml, netlify.toml

Quick deploy (Netlify):
1. Unzip and upload all files to Netlify via https://app.netlify.com/drop
2. In Netlify Site Settings -> Domain management -> Add custom domain: danialhafiz.eu.org
3. Add the mirror domain as an alternate domain if desired.
4. Update DNS for your primary domain to point to Netlify (A record to Netlify IPs or CNAME to Netlify site)

PWA install:
- On Android Chrome: open site -> Add to Home screen
- On iOS Safari: open site -> Share -> Add to Home Screen (note: limited PWAs features on iOS)

