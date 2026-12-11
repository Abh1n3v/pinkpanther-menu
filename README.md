# 🐾 Pink Panther Café: QR Digital Menu

A comic-themed digital menu for **Pink Panther Café**. Customers scan a QR sticker, browse the menu on their phone, build an order, and show an **order slip** at the counter. No app, no login, no backend.

**Live demo:** https://abh1n3v.github.io/pinkpanther-menu/

<!-- Add screenshots to a /docs folder and uncomment:
<p align="center">
  <img src="docs/intro.png" width="220" alt="Intro screen">
  <img src="docs/menu.png" width="220" alt="Menu">
  <img src="docs/slip.png" width="220" alt="Order slip">
</p>
-->

---

## Features

**For customers**
- Animated intro screen, then a sticky category bar with smooth scrolling and an active-tab highlight
- Time-of-day greeting under the title (Good morning / afternoon / evening / night)
- **Veg switch** that hides every dish not marked veg
- Veg / non-veg icons, spicy markers 🌶 and "Customer Fav" tags
- **Order cart**
  - **+ Add** button on every dish, with a count once added (up to 20 of a dish)
  - Size picker where a dish has two prices (Half / Full) or three (Small / Medium / Large)
  - Optional add-ons in the cart: Chicken +₹29 and Grilled bread +₹19 on Pasta, Peri Peri +₹19 on Crispy Chicken
  - **Dine-in / Takeaway** choice, optional name and a note for requests
- **Order slip** with a short order ID, the items, the note and an **estimated total**. The final bill is confirmed at the counter. The screen is kept awake while the slip is open (where the browser supports it)
- The cart is remembered on the device for 12 hours
- A panther mascot in the top bar: it sleeps when the cart is empty, reacts when you add dishes, cheers at ₹500 and above, suggests pairings (for example fries or a shake with a burger), follows your finger with its eyes and says something when tapped
- Comic "POW!" bursts on key moments

**For the café owner**
- The whole menu is one editable list in `index.html`
- Dishes can be marked **Sold out** and a **Today's Special** banner can be shown
- Optional footer lines for the **FSSAI number** and a **tax note**
- A footer with a call link, an Instagram link and a "Chat on WhatsApp" link
- Optional scan analytics through [GoatCounter](https://www.goatcounter.com) (page opens, category taps, dishes added, cart opened, slips shown). A `?table=` number in the link is recorded with the scan when analytics is on

## How it works

```
QR sticker  →  menu page  →  customer adds dishes  →  order slip  →  shown at the counter
```

Orders are **not** sent anywhere. The slip stays on the customer's phone and the staff read it at the counter.

## Tech

- Plain **HTML, CSS and JavaScript** in a single file, no framework, no build step, no dependencies
- Fonts and images are embedded in the file (about 210 KB in total)
- A Content-Security-Policy is set in the page, and text typed by customers is cleaned before it appears on the slip
- Respects `prefers-reduced-motion`; the intro and the order sheet work with a keyboard
- Cart saved in `localStorage`; analytics (optional) uses GoatCounter, which does not use cookies

## Editing the menu

Everything lives in the `M` list inside the `<script>` in `index.html`.

```js
// Item = [name, price, type, spicy]
// type: "v" veg, "n" non-veg, "" none
// price: a number, text like "159 / 289", or null (shows "Ask")
["Cheese Burger", 89, "v"],
["Chicken Wings", "169 / 289", "n"],      // two prices → Half / Full
["Onion Pizza", "149 / 259 / 399", "v"],  // three prices → Small / Medium / Large
["Texas Burger", 69, "v", 1],             // last value 1 → spicy 🌶
["#Veg Burgers"],                         // a name starting with # is a sub-heading
```

- **Customer Fav:** add the exact dish name to the `FAV` list.
- **Most Selling:** list dish names in the first section; the price and veg mark are copied from the dish automatically.
- **Add-ons:** edit the `ADDONS` object (set per section).
- Dish names are matched **exactly**. If you rename a dish, update it in every list that mentions it (Most Selling, `FAV`, `SOLD`).
- The call and Instagram links are in the `<footer>` markup.

### Owner settings

Near the bottom of the script:

| Setting | What it does |
|---|---|
| `SOLD` | Dishes sold out today, e.g. `["Choco Lava"]`. They get a "SOLD OUT" tag and can't be added |
| `SPECIAL` | Text for a "Today's Special" banner. Leave `""` to hide |
| `FSSAI` | FSSAI licence number, shown in the footer. Leave `""` to hide |
| `TAXNOTE` | e.g. `"All prices are inclusive of taxes"`, shown in the footer. Leave `""` to hide |
| `WA` | WhatsApp number (country code, no `+`) for the footer "Chat on WhatsApp" link |
| `GC` | GoatCounter site code to turn on scan analytics. Leave `""` for none |

## Run locally

Open `index.html` in a browser.

## Project structure

```
.
├── index.html   # the whole app: markup, styles, script and embedded assets
└── README.md
```

## Credits & rights

Built by **Abhinav Pandey**.

The Pink Panther name, character and artwork, and the café's name, logo and menu content, belong to their respective owners. All rights remain with them. This project is not affiliated with or endorsed by the owners of the Pink Panther character.
