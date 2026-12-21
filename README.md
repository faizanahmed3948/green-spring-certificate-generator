# Green Spring Certificate Generator

A single-page web tool for generating official recycling certificates for **Green Spring Recycling LLC** (Dubai Investment Park 2). Built to replace manual certificate creation with a fast, consistent, branded workflow — fill in the details, generate a polished certificate, export it as an image, and email it directly to the recipient.

## Preview

![The form, the live certificate preview and the drop-off log](screenshot.png)

## Features
- 🎨 Branded certificate layout matching Green Spring Recycling's visual identity
- 📝 Drop-off log, saved in the browser, with the email status of each certificate
- 🖼️ One-click export to image via `html2canvas`
- 📧 Direct email delivery to clients via `EmailJS` — no separate mail client needed
- ⚡ Zero build step — a single static `index.html`, works by just opening it in a browser

## Tech Stack
- Vanilla HTML/CSS/JavaScript
- [html2canvas](https://html2canvas.hertzen.com/) for client-side certificate rendering
- [EmailJS](https://www.emailjs.com/) for sending generated certificates by email

## Usage
1. Open `index.html` in any modern browser (or serve it with a static file server).
2. Fill in the recipient and recycling details.
3. Generate the certificate preview.
4. Save it to the drop-off log.
5. Download it as an image or send it directly via email.

## Setup Notes
To use your own EmailJS account, open **Email setup** at the bottom of the page and save your service ID, template ID and public key. They are kept in that browser. To change the defaults for everyone, edit `DEFAULT_CFG` in `index.html`.

EmailJS public keys are visible to anyone who opens the page, so in your EmailJS account settings allow requests only from your own domain.
