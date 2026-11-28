# Barcelona Chocolate Company: website redesign (mockup)

Static HTML mockup of the redesigned Barcelona Chocolate Company website. It keeps the original branding (logo, palette, BCC Ornamental / Tobias / Gill Sans Light) and is designed for desktop (1280 px).

Languages: ENG (default), CAS (Castilian Spanish) and CAT (Catalan). The switch is in the header and the choice is remembered between pages.

## Pages

| File | Page |
| --- | --- |
| `index.html` | Home |
| `shop.html` | Shop (all chocolate) |
| `origins.html` | Origins Collection, with a Dark / Milk filter |
| `signature.html` | Signature Collection |
| `gift-boxes.html` | Gift boxes |
| `drinks.html` | Drinks (Cacao Husk Shake) |
| `product.html` | Product page (template, one per product) |
| `cart.html` | Cart drawer |
| `` | Bean to Bar: the 7 steps, with short animations |
| `about.html` | About (Barcelona and Olivier Fernández) |
| `account.html` | Account (sign in / create account, placeholder) |
| `help.html` | Help: shipping, returns, contact, legal (placeholders) |

Open `index.html` in a browser, or publish the repository with GitHub Pages (Settings, Pages, branch `main`, folder `/ (root)`).

All text lives in `assets/site.js` (EN / ES / CA dictionary); each page marks its text with `data-t` keys.

## Placeholders still to confirm

Anything in `[square brackets]` is a placeholder: Drinks price, shipping times, returns policy, legal texts, product pages' origin stories and tasting notes. Prices of Origins (9.00 €) are stand-ins. The "As featured in" names are placeholders. Checkout, Apple Pay, PayPal, account sign-in and the newsletter are not connected to a store yet.

Not built yet: one product page per bar, mobile layouts.

## Home interactions
- The header sits over the red hero image. Scrolling down, the second section slides once over the hero (CSS `position: sticky`, small JS in `index.html`); after that the page scrolls normally.
- The Bean to Bar process (animated step cards) now lives on the Home page; there is no separate Bean to Bar page.
