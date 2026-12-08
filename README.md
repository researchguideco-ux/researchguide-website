# ResearchGuide Website

Responsive static website built with HTML, CSS and vanilla JavaScript. Suitable for GitHub Pages or another static host.

## Files
- `index.html` — page content and structure
- `styles.css` — responsive styling
- `script.js` — navigation and enquiry form behaviour
- `config.js` — editable contact settings
- `assets/logo.svg`, `assets/favicon.svg` — logo and favicon artwork

## Important: configure WhatsApp
1. Open `config.js` in a text editor.
2. Replace the empty `whatsappNumber` value with your WhatsApp Business number in international format, digits only. Example for India: `919876543210`.
3. Do not include `+`, spaces, brackets or hyphens.
4. Save. The enquiry form opens a prefilled WhatsApp message for the visitor to review and send. If no number is configured, it falls back to the visitor's email app.

## Check business details
The site currently displays ResearchGuide, `researchguide.co@orgcom.info`, and `@researchguide.co`. Verify these before launch. It describes ResearchGuide as an independent online support brand and does not display a physical office address or claim company registration, GST, CIN or LLPIN.

## Preview on Windows
Extract the ZIP and double-click `index.html` to open it in a browser. For development, open the folder in VS Code and use a local preview server.

## Publish with GitHub Pages
1. Create a GitHub repository, e.g. `researchguide-website`.
2. Upload the *contents* of this folder to the repository root. `index.html` must be at the root.
3. Open repository **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/(root)`, then save.
5. Wait for GitHub Pages to publish and use the URL shown in Pages settings.

## Custom domain
Only if you purchase/control a domain, add it under **Settings → Pages → Custom domain** and follow GitHub's DNS instructions.

## Contact form and privacy
This static website does not store form submissions or send them to a database. It prepares a WhatsApp message or a mailto email. Do not describe it as a backend contact-management system. If analytics, cookies, tracking pixels or a backend form are added later, update the privacy notice and consent arrangements.

## Before launch
- [ ] Add WhatsApp number in `config.js`.
- [ ] Verify email and Instagram link.
- [ ] Test mobile and desktop layouts.
- [ ] Test every link and the enquiry form.
- [ ] Review service descriptions and sample disclaimers.
- [ ] Publish only genuine portfolio files you have permission to share.
