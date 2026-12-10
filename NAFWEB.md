# NAFWeb development

This is the first Astro implementation of Forsiden. The Cloudflare adapter runs the site on Workers; EmDash uses the `DB` (D1) and `MEDIA` (R2) bindings. Local development uses local bindings and does not modify production.

```sh
npm ci
npm run dev
```

Open `http://localhost:4321` and complete the first-run setup if prompted. The admin is at `/_emdash/admin`. The seed initializes the content model and a small set of records from the existing website; it does not migrate the archive.

- **NAForum:** Publish issues with the title, issue number, cover and reading link. The newest published issue leads by default.
- **Kurs og kongresser:** Set a start date in `YYYY-MM-DD`, a reader-facing date or range, and a link.
- **Forsiden:** Edit and publish the record with slug `forsiden`. Enter the Høstmøtet event slug plus both takeover dates in `YYYY-MM-DD`. Endpoints are inclusive in Europe/Oslo. Leave the dates blank to keep NAForum in the lead.
- **Nyheter:** Publish a new item to show it on the homepage. Leave the legacy source URL blank for new articles written in EmDash.

Most navigation still points to the live legacy site until the corresponding content is migrated. Do not point production DNS at this starter before replacing those links and planning redirects. See the [Cloudflare deployment guide](https://developers.cloudflare.com/workers/framework-guides/web-apps/emdash/) for provisioning and secrets. Keep the generated local `.env` private; use a separate stable encryption key for deployment.
