# Catsol-Website

The company website for **Catalyst Solutions (CATSOL)**, a digital-systems firm that designs and implements software to improve business
efficiency, visibility and scalability.

It's a single-page static site with an interactive 3D hero, built with plain HTML, CSS and JavaScript.

## What the site covers

- **Who CATSOL is:** a firm that builds digital platforms when off-the-shelf tools fall short, with its mission and vision.
- **The operational gap:** why fabrication businesses lose time when enquiries, quotes, orders and jobs live in spreadsheets, email threads
  and chat messages.
- **FAB-OS:** a workflow operating system for fabrication and structural-steel companies, designed around one connected flow from
  RFQ to quotation, purchase order, job, production and delivery. The site says plainly that FAB-OS is **still in development**.
- **Three interfaces:** the Console (for owners), the HUD (for operations and purchasing) and the Portal (for customers).

## Under the hood

- Plain HTML, CSS and JavaScript. There is no build step and no framework.
- An interactive 3D hero scene built with [three.js](https://threejs.org/) (bundled in `public/vendor/`, MIT licence).
- Hosted on Vercel. `vercel.json` serves the `public/` folder and sets security headers (`X-Content-Type-Options`,
  `Referrer-Policy`, `X-Frame-Options`).

```
public/
  index.html        the page
  css/styles.css    styling
  js/               main.js, hero3d.js, scenes.js, contact.js
  vendor/           three.module.min.js
  assets/           logo, favicon, hero image
vercel.json         hosting settings
```

## Run it locally

```sh
python -m http.server 8000 --directory public
```

Then open `http://localhost:8000`. The contact form validates the enquiry and opens the visitor's own email app with a prepared
message. Nothing is sent to or stored by the website. (`contact.js` also has an optional HTTP transport, unused by default.)

## How it was built

I designed the site and directed AI agents to write the code under my instructions. The content, structure and decisions are mine.
Commits carry `Co-Authored-By` lines where an agent wrote the code.

## Rights

© Catalyst Solutions. All rights reserved. The code is shown as a portfolio example and no licence is granted to reuse the text, logo,
images or design. three.js is separately licensed under the MIT licence.
