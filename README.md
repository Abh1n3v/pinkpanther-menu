# Pink Panther Café — Digital Menu

A fast, mobile-first digital menu for **Pink Panther Café**. It is a single static HTML page that customers open by scanning a QR code. There is no app to install and no backend, build step or database.

## Features

- **Animated welcome screen** — tap-to-open intro with the café branding
- **Sticky category navigation** — horizontally scrollable, highlights the section being viewed
- **"Most Selling" section** — top picks pinned to the start of the menu
- **Customer Fav tags** — a small pink "♥ Customer Fav" pill on popular items, shown in their own category
- **Veg / non-veg markers** and 🌶 spicy indicators on every item
- **Automatic price sorting** — items in each group are listed from highest to lowest price
- **Multi-size pricing** — supports ranges such as `149 / 259 / 399` (Small / Medium / Large) or `169 / 289` (Half / Full)
- **Quick contact footer** — one-tap call and Instagram link
- **Responsive and safe-area aware** — built for phones, works on tablets and desktops

## Project Structure

```
.
├── index.html     # The whole menu: styles, data and logic
├── stickers/      # Optional decorative PNGs (1.png … 4.png)
└── README.md
```

The logo and display font are embedded in `index.html`, so the page works as one self-contained file. The `stickers/` folder is optional; missing files are skipped without errors.

## Editing the Menu

All menu content lives in the `M` array inside the `<script>` block of `index.html`. No other part of the file needs to change for routine updates.

### Item format

```js
[name, price, type, spicy]
```

| Field   | Description |
|---------|-------------|
| `name`  | Item name. A name starting with `#` becomes a small sub-heading (e.g. `"#Veg Burgers"`). |
| `price` | A number (`129`), text for multiple sizes (`"169 / 289"`), or `null` to display "Ask". |
| `type`  | `"v"` veg, `"n"` non-veg, `""` no marker. |
| `spicy` | Optional. `1` adds 🌶 next to the name. |

Example:

```js
["Peri Peri Paneer Wrap", 129, "v", 1]
```

### Categories

Each category is `[title, note, [items…]]`. The `note` is a short line shown under the category title, for example `"Sizes: Small / Medium / Large"`.

### Sorting

Inside each group (a `#` sub-heading starts a new group), items are sorted automatically by their highest price. If two items share the same highest price, the one with the higher first price comes first. "Ask" items go last. You can add items in any order.

### Most Selling

The first entry in `M` is the **Most Selling** section. List item names exactly as they appear elsewhere in the menu:

```js
["Most Selling", "", [
  "Cheese Burger", "Crispy Paneer Wrap", "Brownie with Ice Cream"
], 1],
```

Prices and veg/non-veg markers are copied from the main menu automatically, so they cannot go out of sync. The final `1` keeps the order you typed instead of sorting by price. If a name does not match a menu item, it is skipped and a warning appears in the browser console.

### Customer Fav tags

Add an item's exact name to the `FAV` list near the top of the data:

```js
const FAV = ["Crispy Chicken Burger", "Chicken Popcorn", "Caramel Cold Coffee"];
```

Each listed item shows a small "♥ Customer Fav" tag under its name, in its own category. To remove a tag, delete the name from the list.

### Stickers

Decorative images can be placed in `stickers/` and mapped to sections:

```js
const STICKERS = { 1: '1.png', 4: '2.png', 7: '3.png', 12: '4.png' };
```

Section numbers start at `0` for "Most Selling". Adding or removing a category shifts the numbers after it, so update this map when you do.

### Contact details

The phone number and Instagram handle are in the `<footer>` of `index.html`.

## Running Locally

Open `index.html` in any modern browser. No server is required.

## Deployment

Because the project is static, it can be hosted anywhere. A common option is **GitHub Pages**:

1. Push the repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select your main branch and the root folder, then save.
4. The menu will be available at `https://<username>.github.io/<repository>/`.

Netlify, Vercel, Cloudflare Pages or any ordinary web host also work by uploading the files.

## QR Code

Generate a QR code that points to the deployed menu URL and print it on table cards, posters or packaging. If the menu address ever changes, create a new QR code for the new address. An Instagram QR code for `@pinkpanther_cafe88` can sit alongside it.

## Maintenance Checklist

When updating prices or items:

- [ ] Edit the item in the `M` array (names in **Most Selling** and **FAV** must match exactly)
- [ ] Check `STICKERS` numbers if you added or removed a category
- [ ] Open the page on a phone and scroll through every section
- [ ] Redeploy or re-upload `index.html`

## Contact

**Pink Panther Café**
Phone: +91 89309 50120
Instagram: [@pinkpanther_cafe88](https://instagram.com/pinkpanther_cafe88)
