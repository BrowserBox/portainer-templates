# BrowserBox for Portainer

BrowserBox provides self-hosted remote browser isolation.

**Installed from Portainer and need a key?** BrowserBox will not start without one. A commercial license is $119 per seat per year. To evaluate first on `browserbox.io/evaluate`, pick one of three options: a free 14-day validated-organization evaluation with a work email (up to 2 concurrent sessions, subject to review), a $5 14-day company-domain instant evaluation (2 concurrent sessions, with a $5 promo code toward a commercial license), or a $20 per seat 7-day paid evaluation with any email (refunded after a commercial license payment clears; otherwise all sales are final). [**Get your product key**](https://browserbox.io/go/gh-portainer-readme-key?to=truenas)

Set the App Templates URL in Portainer settings to `https://raw.githubusercontent.com/BrowserBox/portainer-templates/main/templates.json`. This Compose stack requires four distinct HTTPS hostnames and a reverse proxy forwarding WebSockets to its host port. The viewer URL is written to `/home/bbuser/.config/dosaygo/bbpro/login.link` in the persistent volume.

The template passed schema and Compose configuration checks with dummy values. It has not yet been tested on a live Portainer host.
