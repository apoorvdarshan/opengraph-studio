<p align="center">
  <a href="https://opengraph.apoorvdarshan.com/">
    <img src="https://opengraph.apoorvdarshan.com/favicon.svg" alt="OpenGraph Studio logo" width="96" height="96">
  </a>
</p>

<h1 align="center">OpenGraph Studio</h1>

<p align="center">
  <strong>Live → <a href="https://opengraph.apoorvdarshan.com/">opengraph.apoorvdarshan.com</a></strong>
</p>

<p align="center">
  <a href="https://github.com/apoorvdarshan/opengraph-studio/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/apoorvdarshan/opengraph-studio?style=flat&color=a78bfa"></a>
  <a href="./LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-a78bfa.svg?style=flat"></a>
  <a href="https://x.com/apoorvdarshan"><img alt="Follow on X" src="https://img.shields.io/badge/X-%40apoorvdarshan-a78bfa?style=flat&logo=x&logoColor=white"></a>
</p>

Crop a **1200 × 630** share image, see where six social apps cut off your headline, and copy Open Graph and Twitter Card tags for your page. The editor runs in your browser without an account.

## Live demo

[Open the editor](https://opengraph.apoorvdarshan.com/) and try either starting point:

| Start with | What to do |
| --- | --- |
| An existing page | Paste a public URL and click **Fetch**. Try https://opengraph.apoorvdarshan.com/ to load the studio’s own title, description and share image. |
| An image | Drop a JPG, PNG or WebP into the editor, choose a file, or paste with `⌘V` / `Ctrl+V`. Enter the title, description and page URL. |

**Use only public URLs.** Fetch sends page and image addresses to several [proxy services](#privacy), even when running locally. Images you select from your device stay in your browser.

## From preview to published card

1. **Frame the image.** Adjust the crop at a fixed 1.91:1 ratio. Check the source dimensions in the status bar: an image smaller than 1200 × 630 may look soft when enlarged.
2. **Check the copy.** Compare X (Twitter), Facebook, LinkedIn, WhatsApp, Slack and Discord. Watch the character counters and truncation hints as you edit. Add image alt text, a locale and a Twitter handle where relevant.
3. **Export.** Choose JPEG, WebP or PNG and check the file size. For JPEG and WebP, adjust quality from 10–100% or use **Auto-compress** when the file reaches 200 KB. It searches for the highest quality that fits the target; detailed images can still exceed it. PNG disables the quality slider. Click **Download HD**.
4. **Publish.** Upload the exported file to your site. Copy the generated tags into the page’s `<head>` and check the image URLs before deploying.

**The editor doesn’t host your export.** When you fetch a page, `og:image` and `twitter:image` can still point at the original file. A local image may have no URL in the generated tags. Add or replace both tags with the public URL of your export, and check the format, dimensions and alt text.

Here’s how [OpenGraph Studio’s own page](./index.html) references its [share card](./og-image.jpg):

```html
<meta property="og:image" content="https://opengraph.apoorvdarshan.com/og-image.jpg" />
<meta property="og:image:type" content="image/jpeg" />
<meta property="og:image:width" content="1200" />
<meta property="og:image:height" content="630" />
<meta property="og:image:alt" content="OpenGraph Studio — crop, preview, and export share cards in your browser." />
<meta name="twitter:image" content="https://opengraph.apoorvdarshan.com/og-image.jpg" />
<meta name="twitter:image:alt" content="OpenGraph Studio — crop, preview, and export share cards in your browser." />
```

## Preview guide

The previews use these rules of thumb. Actual layouts vary by platform, device and client version.

| Field | Aim for | Preview limits and guidance |
| --- | --- | --- |
| Title | Up to 60 characters | WhatsApp 65, X and LinkedIn 70, Slack 75, Facebook 100, Discord 256 |
| Description | 130–160 characters | WhatsApp 175, X and Facebook 200, Discord 2,048 |
| Image | 1200 × 630 pixels | Suggested minimum: 600 × 315 |
| File size | Up to 200 KB | Up to about 500 KB can work, but larger images take longer to load. |

## Run locally

With Git and Python 3, serve the editor without a build step:

```bash
git clone https://github.com/apoorvdarshan/opengraph-studio
cd opengraph-studio
python3 -m http.server 3000
# then open http://localhost:3000
```

You can also open `index.html` directly for local image editing. To run the Cloudflare Worker too, use Node.js and npm from the cloned directory:

```bash
npm install
npm run dev
```

Open the local URL printed by Wrangler.

## How it works

- [index.html](./index.html) contains the entire frontend: vanilla HTML, CSS and JavaScript. The Canvas API handles cropping and encoding with `drawImage` and `toBlob`. Google Fonts supplies Manrope, Instrument Serif and JetBrains Mono.
- **Fetch** requests the page through the Worker and three public proxies in parallel, using the first successful response. The parser looks for Open Graph and Twitter metadata, falling back to the HTML title and description. It then tries to load the share image into the editor. If the image appears only in the preview, use a local copy to crop it.
- [worker/index.js](./worker/index.js) serves static assets and handles `/api/fetch?url=...`. The proxy accepts HTTP(S), rejects selected local and metadata hosts, sends a custom User-Agent and sets a 10-second upstream timeout.
- [wrangler.jsonc](./wrangler.jsonc) configures the Worker, asset binding, custom domain and observability.

## Deploying

**Cloudflare Workers:** Set your own Worker name and custom domain in the Wrangler configuration. The checked-in route belongs to the live demo. With dependencies installed and Wrangler authenticated, run `npm run deploy`.

**Static hosting:** Serve the frontend through GitHub Pages (from `main`), Netlify or Cloudflare Pages. Local editing and export need no server-side code or environment variables. Without the Worker, URL imports depend on the public proxies.

## Privacy

The hosted site at [opengraph.apoorvdarshan.com](https://opengraph.apoorvdarshan.com/) runs on Cloudflare Workers. All image processing happens locally in your browser, and images you upload never leave your device.

URLs you fetch do leave your device. When you press **Fetch**, your browser sends the address to the site's Cloudflare Worker (`/api/fetch`), which downloads the page from Cloudflare's servers and passes it back, then does the same for the page's `og:image`. The site you fetch sees a request from Cloudflare, not from your browser, and gets none of your cookies. At the same time, your browser sends the same addresses to three public CORS proxies (`api.allorigins.win`, `corsproxy.io` and `api.codetabs.com`) and uses the first good answer; those services see the addresses and your IP address and handle them under their own privacy policies. If neither the Worker nor the proxies can fetch the image, the previews load it directly from the site that hosts it, which then sees your IP address.

The Worker stores nothing itself, but Cloudflare's Workers Logs record every request to the site, page loads and URL fetches alike, including the address fetched, your IP address, browser details and approximate location, and keep them for seven days. The Worker's responses let your browser reuse a fetched page or image for five minutes, and Cloudflare's cache may keep copies of fetched files such as images under its standard caching rules.

The visit counter counts visits anonymously: the IP address and browser type are used only as a salted hash, kept for six hours, to avoid counting the same visit twice; it sets no cookies, and the browser stores just the date it was last counted.

## Roadmap

- Safe-zone overlay (60 px margin guides) on the crop tool
- Optional `og:image:secure_url` toggle
- Save / load presets
- Per-platform export (different sizes for each)

## License

[MIT](./LICENSE) © Apoorv Darshan

## Contributing

PRs welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md) for the workflow and style notes.

## Author & support

- **Developer:** Apoorv Darshan — [@apoorvdarshan on X](https://x.com/apoorvdarshan)
- **Email:** [ad13dtu@gmail.com](mailto:ad13dtu@gmail.com)
- **Issues / bugs:** [github.com/apoorvdarshan/opengraph-studio/issues](https://github.com/apoorvdarshan/opengraph-studio/issues)
- **Support the project:** [ko-fi.com/apoorvdarshan](https://ko-fi.com/apoorvdarshan) — or just star the repo, that helps too

If this saved you time, a ⭐ on [the repo](https://github.com/apoorvdarshan/opengraph-studio) is the easiest thank-you.
