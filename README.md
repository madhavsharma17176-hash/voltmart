# Voltmart ⚡

Voltmart is a demo e-commerce website for electronics, inspired by Flipkart. It is a single `index.html` file with no build step and no dependencies, so you can open it in any browser.

> This is a demo store. Orders and payments are simulated, and no data is sent anywhere.

## Features

- **Product catalog:** 16 products across Phones, Laptops, Audio, Wearables, TV & Cameras and Accessories
- **Search:** find products by name, brand or category
- **Filters and sorting:** filter by category and maximum price, and sort by popularity, price, rating or discount
- **Product details:** a pop-up with specs, price, MRP and discount
- **Wishlist:** save products and view only your saved items
- **Shopping cart:** change quantities and see delivery charges and your savings versus MRP
- **Coupon code:** use `VOLT10` for 10% off
- **Free delivery:** on orders of ₹999 and above
- **Checkout:** place an order and get a confirmation with an order ID
- **Flash sale countdown:** a live timer on the home page
- **Light and dark themes:** follows your system setting, with a manual toggle
- **Responsive design:** works on phones, tablets and desktops

## Run it locally

1. Download or clone this repository.
2. Open `index.html` in your browser.

## Deploy with GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Branch**, select `main` and `/ (root)`, then click **Save**.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

## Customize

All products live in the `P` array near the bottom of `index.html`. Each product looks like this:

```js
{id:1, n:"Product name", b:"Brand", c:"Category", p:49999, m:64999, r:4.6, e:"📱", g:["#5b2bff","#2b4bff"], s:["Spec 1","Spec 2"]}
```

| Field | Meaning |
|-------|---------|
| `n` | Product name |
| `b` | Brand |
| `c` | Category (must match one of the names in the `CATS` list) |
| `p` | Selling price in ₹ |
| `m` | MRP (original price) in ₹ |
| `r` | Rating out of 5 |
| `e` | Emoji used as the product image |
| `g` | Two gradient colors for the image background |
| `s` | List of specs shown in the detail pop-up |

To add a category, add its name to the `CATS` array and use it in a product's `c` field.

## Tech

Plain HTML, CSS and JavaScript, with the Sora font loaded from Google Fonts.

## Limitations

- The cart and wishlist reset when the page is refreshed.
- There is no backend, login or real payment system.

## License

Free to use and modify for learning and personal projects.
