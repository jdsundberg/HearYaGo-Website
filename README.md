# Hear Ya Go! — marketing website

Static responsive website for the iPad music companion. No framework, package manager, or build step needed.

## Open on a Mac

1. Copy the entire `HearYaGo-website` folder to `~/Desktop/HearYaGo/website/` (or unzip into that folder).
2. Open Terminal and run:

   ```bash
   cd ~/Desktop/HearYaGo/website
   python3 -m http.server 8080
   ```

3. Open http://localhost:8080 in Safari or Chrome (`open http://localhost:8080`).
4. Press Control-C in Terminal to stop the local server.

The demo's key-change buttons display preset examples. **The website does not actually listen to audio.** The real iPad app provides that capability.

## Before making the website public

- Change 'Coming to iPad' to a real App Store button **only after** Apple provides the live URL.
- Confirm the brand name and domain aren't conflicting with existing marks.
- Replace the placeholder support section with your monitored support email.
- Verify and finalize the app-specific privacy policy against the shipping code, including ShazamKit and any other third-party services.
- Publish to a domain with HTTPS (Netlify, GitHub Pages, Cloudflare Pages, or another static host).
- Decide whether Google Fonts' third-party font requests meet your privacy needs; self-host or use system fonts if not.
- Collect real iPad screenshots for App Store Connect; the animated website mockup is illustrative and **is not a real app screenshot**.

## Files

- `index.html`: landing page
- `styles.css`: responsive design
- `script.js`: preset interactive demonstration
- `privacy.html`: website privacy draft with shipping-app verification notes
- `support.html`: help page with prelaunch placeholder
- `assets/favicon.svg`: editable vector brand icon
- `assets/branding-reference.png`: earlier visual branding reference
