# SOLE storefront demo

This is a browser-only footwear store. I used it to explore how product selections, cart quantities and totals move between separate HTML pages. The customer counts, reviews and brand story are sample content.

Run `python -m http.server 8000` from the repository root and open [the storefront](http://localhost:8000). Use fictional details. The checkout previews an order locally. It cannot place orders, process payments or send email.

## Try the cart

1. Open the [catalogue](products.html), select a shoe and add the same size twice. The bag should show one line with quantity two. Choose another size to create a second line.
2. Reload. The bag comes from `sole_cart` in local storage. The [cart code](js/main.js) checks the product, size and quantity before rendering saved items.
3. Open [checkout](checkout.html). Enter `SOLE10` to subtract 10% of the merchandise subtotal, rounded to the nearest rupee. Change delivery method and check that the discount stays the same.
4. Preview the order. The [summary](order-success.html) uses session storage in the current tab. The bag should be empty after a successful preview.

If the browser blocks storage writes, the bag restores its last readable contents. The [catalogue data](js/products.js) ships with the page, so all prices and totals are illustrative.

The [earlier project notes](https://github.com/ali0786mehdi/ecomm/blob/32d5423b0fb2532965be1f56a6f719babb144b10/README.md) include styling details and ideas for future pages.
