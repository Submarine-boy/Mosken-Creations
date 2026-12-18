# Mosken Creations

A responsive, single-page portfolio website for Mosken Creations, a Nigeria-focused digital solutions studio.

## Included
- Dark, premium visual direction with purple/cyan accents.
- Responsive desktop, tablet and mobile layouts.
- Services, concept work, process, about and contact sections.
- Accessible navigation and a mobile menu.
- Enquiry form that prepares an email draft once a business contact email is configured.
- No build step or framework dependency.

## Run locally
Open `index.html` in a browser, or serve the repository with any static web server.

## Configure the enquiry form
Before publishing, open `index.html` and set the business email near the end of the file, before the form submit handler:

```js
window.MOSKEN_CONTACT_EMAIL = "your-confirmed-business-email@example.com";
```

Replace the example with an email address you control. Without this setting, the form displays a reminder and does not transmit submissions. The form currently uses the visitor's email application; it is not a hosted form backend.

## Publish with GitHub Pages
1. Open the repository Settings.
2. Select Pages.
3. Under Build and deployment, choose Deploy from a branch.
4. Select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site. The Pages URL will appear in Settings → Pages.

## Before launch
- Add a confirmed business email.
- Replace concept projects with real work as it becomes available; keep concept work clearly labelled.
- Add confirmed business contact/social links.
- Review service scope, prices and terms before sharing quotations.
- Test the contact flow on desktop and mobile.

## Brand direction
- Brand: Mosken Creations
- Market: Nigeria
- Positioning: Websites, AI and automation, UI/UX and digital products
- Visual style: Dark editorial technology studio, purple and cyan accents
- Currency for future quotations: NGN (₦)
