# The Glow Spot Madinaty: booking website

A bilingual (Arabic / English) booking site for The Glow Spot beauty & skin clinic, Clinic 131, East Hub Medical Center, Madinaty.

Designed and built by **Click Digital Agency**.

## What's inside

- `index.html`: the whole site (HTML, CSS and JavaScript in one file, no build step)
- `img/`: six photos from the clinic's Instagram, already web-sized

## Features

- Arabic (right-to-left) and English with a one-tap switch
- Works on phones and desktops, with swipe carousels for services, highlights and gallery
- 5-step booking: services and nail add-ons, date and time, details, payment method, review
- WhatsApp opens only on the final step, with the full booking already written for the client to send
- Payment choices: InstaPay, Vodafone Cash, Apple Pay, Google Pay, card, cash at the clinic (details are sent by the clinic on WhatsApp; nothing is charged on the page)
- Christmas Surprise Cards campaign section
- Search-engine tags and structured business data (address, phone, prices)

## Before going live

Open `index.html` and edit the settings at the top of the `<script>` block:

```js
const WA_NUMBER = '201000000000';   // placeholder: the clinic's WhatsApp, digits only, e.g. 201107871221
const OPEN_HOUR = 11, CLOSE_HOUR = 21, DAYS_AHEAD = 21;   // bookable hours (24h) and days shown
```

## Preview mode

The page currently has `<meta name="robots" content="noindex, nofollow">` so the pitch preview stays out of search results. Delete that line (and its comment) when the site goes live on the clinic's own domain.

## Hosting

It is a static site: upload the folder as it is to any static host, or turn on GitHub Pages for this repository (Settings → Pages → Deploy from branch → `main` / root).

© 2026 Click Digital Agency. All rights reserved.
