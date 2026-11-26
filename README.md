# ClipVault prototype

A mobile-first, black-and-white static website prototype.

## Included
- Responsive homepage and platform information cards
- SEO title, description, canonical placeholder, Open Graph metadata and WebApplication JSON-LD
- Permission confirmation before link checking
- Direct media URL recognition for MP4, WebM, MOV, MP3, M4A, OGG and WAV
- Privacy, Terms and Contact starter pages
- Clearly marked ad placement placeholder

## Important limitations
This is a frontend prototype, not a full media-processing service. It does not extract videos from YouTube, Instagram, Snapchat, TikTok, Reddit or other platform pages. It does not bypass DRM, login walls, private accounts or platform restrictions. A recognized direct URL is opened in a new tab; actual download behavior depends on the remote server and browser.

## Publish checklist
1. Replace `https://YOUR-DOMAIN.example/` in `index.html` with your real HTTPS domain.
2. Add a real favicon and social preview image.
3. Add a sitemap.xml and robots.txt for the final domain.
4. Configure analytics only after adding accurate privacy disclosures and consent where required.
5. Replace the ad placeholder with an approved ad-network tag only after approval. Keep ad placements clearly labeled and do not encourage accidental clicks.
6. Add a real support contact and have the legal pages reviewed for your jurisdiction.
7. Test mobile layout, keyboard navigation, page speed, and direct media links on your target browsers.

## Deploy
Upload the files to any static host such as Cloudflare Pages, GitHub Pages or Netlify. No build step is required.
