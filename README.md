# Portfolio

Static portfolio site for GitHub Pages.

## Publish
1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select branch `main`, folder `/(root)`, then Save.
4. In **Custom domain**, enter `portfolio.craby.site` and Save.
5. In Cloudflare DNS, use a CNAME record:
   - Name: `portfolio`
   - Target: `heyhello358.github.io`
   - Proxy status: **DNS only** (grey cloud)
6. Wait for GitHub Pages to verify the domain and enable HTTPS.

The admin editor in this static version stores edits in the current browser's localStorage only. It is not a secure multi-user or shared database admin panel. A backend is required for shared editing.

## Files
- `index.html` — site and browser-local editor
- `CNAME` — custom domain
