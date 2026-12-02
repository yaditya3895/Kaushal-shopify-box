# Kaushal-shopify-box

# Kaushal: Shopify "Build your box"

Customised Dawn theme on a Shopify dev store.

## What I built
- Rebranded store: colors, fonts, homepage, header, footer, mobile menu
- "Build your box" page: pick 3 products, add all in one click
- Cart shows the 3 products together as one box, with a box total and Remove box

## How it works
1. Each product card stores its variant id. Max 3 can be selected.
2. One request to `/cart/add.js` adds all 3 items.
3. Every item gets the same hidden property `_box_id`.
4. In the cart, items with the same `_box_id` are shown as one box.

## Files
- `sections/build-box.liquid`: the page and the selection logic
- `templates/page.build-box.json`: connects the section to a page
- `snippets/box-groups.liquid`: groups the box in the cart

## Changes in existing Dawn files
In `sections/main-cart-items.liquid`:
- `{% render 'box-groups' %}` added above the `<form>` line
- `{%- if item.properties._box_id != blank -%}{%- continue -%}{%- endif -%}` added inside the cart items loop
