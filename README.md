# BrowserBox for Portainer

BrowserBox provides self-hosted remote browser isolation.

**Installed from Portainer and need a key?** BrowserBox will not start without one. A commercial license is $119 per seat per year. To try it first: $20 per seat for 7 days with any email (refunded when you buy), or $5 for 14 days with a company domain. [**Get your product key**](https://browserbox.io/go/gh-portainer-readme-key?to=truenas)

Set the App Templates URL in Portainer settings to `https://raw.githubusercontent.com/BrowserBox/portainer-templates/main/templates.json`. This Compose stack requires four distinct HTTPS hostnames and a reverse proxy forwarding WebSockets to its host port. The viewer URL is written to `/home/bbuser/.config/dosaygo/bbpro/login.link` in the persistent volume.

The template passed schema and Compose configuration checks with dummy values. It has not yet been tested on a live Portainer host.
