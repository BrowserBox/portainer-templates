# BrowserBox for Portainer

BrowserBox provides self-hosted remote browser isolation. A BrowserBox license key is required. Validated organizations can request a free 14-day evaluation: https://browserbox.io/go/cat-portainer?to=evaluate.

Set the App Templates URL in Portainer settings to `https://raw.githubusercontent.com/BrowserBox/portainer-templates/main/templates.json`. This Compose stack requires four distinct HTTPS hostnames and a reverse proxy forwarding WebSockets to its host port. The viewer URL is written to `/home/bbuser/.config/dosaygo/bbpro/login.link` in the persistent volume.

The template passed schema and Compose configuration checks with dummy values. It has not yet been tested on a live Portainer host.
