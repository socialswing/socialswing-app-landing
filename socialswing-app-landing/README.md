# Social Swing App Landing

Standalone static Cloudflare Pages project for `https://socialswing.app`.

This project is independent from Ghost, `socialswing.blog`, and existing Social Swing Workers. It serves a lightweight landing page with Open Graph metadata, displays the official social thumbnail, and redirects visitors to the Social Swing Festival Directory after approximately 1.5 seconds.

## File Tree

```text
socialswing-app-landing/
├── index.html
├── styles.css
├── socialswing-app-og.jpg
├── favicon.ico
├── _headers
├── _redirects
└── README.md
```

## Redirect Destination

```text
https://www.socialswing.blog/browse-festivals/
```

The redirect is implemented with:

- JavaScript `window.location.replace()` after `1500ms`
- `<meta http-equiv="refresh">` fallback after `2` seconds
- Manual `Browse Festivals` link fallback

No Cloudflare HTTP redirect is configured, because the root page must remain crawlable for Open Graph and Twitter card metadata.

## Cloudflare Pages Deployment

### Dashboard deployment

1. Create or push this folder as the repository `socialswing-app-landing`.
2. In Cloudflare, go to **Workers & Pages**.
3. Select **Create application**.
4. Choose **Pages**.
5. Connect the Git repository or use direct upload.
6. Use these build settings:
   - Framework preset: `None`
   - Production branch: `main`
   - Build command: `exit 0`
   - Build output directory: `/`
7. Deploy the project.
8. Confirm the temporary `*.pages.dev` URL loads the landing page.

Cloudflare's current static HTML guide recommends `exit 0` when no build step is needed. The build output directory is the folder where the static assets live; for this project that is the repository root.

### Wrangler deployment

If Wrangler is authenticated for the Cloudflare account, deploy the folder directly:

```bash
npx wrangler pages deploy /Users/lepanke/socialswing-app-landing --project-name socialswing-app-landing --branch main
```

Cloudflare Direct Upload accepts a single folder of assets with Wrangler, or a zip file / single folder through drag and drop. If you choose Direct Upload, Cloudflare does not let that same Pages project switch to Git integration later; create a Git-backed Pages project from the start if you want automatic deployments from the repository.

## Custom Domain Configuration

Final custom domain:

```text
socialswing.app
```

Steps:

1. Open the Cloudflare Pages project `socialswing-app-landing`.
2. Go to **Custom domains**.
3. Select **Set up a custom domain**.
4. Enter `socialswing.app`.
5. Let Cloudflare create or update the DNS record for the Pages project. For an apex domain like `socialswing.app`, the domain must be a zone in the same Cloudflare account as the Pages project.
6. If the current redirect is configured through a Cloudflare Redirect Rule, Page Rule, Bulk Redirect, or Worker route for `socialswing.app/*`, disable only that redirect after the Pages custom domain is ready.
7. Do not change `socialswing.blog`, the Ghost install, the Ghost theme, or existing Workers unless a Worker route is actively intercepting `socialswing.app`.

Expected flow:

```text
https://socialswing.app
↓
Landing page with Open Graph metadata
↓
Automatic client-side redirect after approximately 1.5 seconds
↓
https://www.socialswing.blog/browse-festivals/
```

## Verification

After deployment and custom domain connection, validate:

```bash
curl -I https://socialswing.app/
curl -I https://socialswing.app/socialswing-app-og.jpg
curl -L https://socialswing.app/socialswing-app-og.jpg --output /tmp/socialswing-app-og.jpg
```

Check the HTML metadata:

```bash
curl -s https://socialswing.app/ | grep -E 'og:title|og:description|og:image|twitter:card|twitter:image|canonical'
```

Expected public image URL:

```text
https://socialswing.app/socialswing-app-og.jpg
```

Social preview tools:

- Facebook Sharing Debugger: https://developers.facebook.com/tools/debug/
- LinkedIn Post Inspector: https://www.linkedin.com/post-inspector/
- WhatsApp: send `https://socialswing.app` in a new chat after deployment and confirm the large image preview appears.
- Threads: create a new post draft with `https://socialswing.app` and confirm the preview image and text.
- X/Twitter: create a new post draft with `https://socialswing.app`; confirm the summary large image card appears before publishing.

If a platform shows an old preview, use its scrape/refresh option where available and test again with the canonical root URL.
