# Easy Buy: how to put this online (free)

## 1. Put the files in your easy-buy folder
In GitHub Desktop click **Show in Explorer**, then copy `index.html`, `shop.json` and `robots.txt` into that folder.
Make a new folder there called `images` for your photos.

## 2. Make it yours
Open `shop.json` in Notepad (or VS Code).
- `settings`: your shop name, your email in `contact` (orders arrive here), your currency, delivery note, and `salePct` for a sale on everything (0 = no sale).
- `codes`: discount codes, for example "SUMMER20": 20 means 20% off.
- `products`: one block per item. Delete the four EXAMPLE items and copy one block for each real item.
  - `img`: your photo, for example "images/blue-jacket.jpg". Save the photo in the images folder first.
  - `orig`: the old price. Fill it in to show a crossed-out price and a percentage off.
  - `pay`: a Stripe Payment Link (see step 4). Leave "" if you don't have one.
  - `sold`: true hides the Add to bag button.
  - Keep every quote mark and comma exactly as shown. One missing comma breaks the shop.

## 3. Publish
In GitHub Desktop: type a short summary, click **Commit to main**, then **Push origin**.
In Cloudflare: Workers & Pages, Create application, Pages, Connect to Git, pick `easy-buy`.
Build command: leave empty. Output directory: `/` (or leave empty). Click Deploy.
You get a free address ending in `.pages.dev`. Every time you push, the site updates.
Note: opening index.html by double-clicking won't show the products, because browsers block that. Check it at the .pages.dev address.

## 4. Take payments
Create a Stripe account. In Stripe, create a Payment Link for each item and switch on collecting the shipping address. Paste each link into that item's `pay` field. Shoppers then see a Buy now button.

## 5. Your own domain
Buy one (Cloudflare Registrar or another registrar). In Cloudflare open your Pages project, Custom domains, Set up a domain.

## 6. Google
After the domain works, add it to Google Search Console (free). Make a `sitemap.xml` listing your address, and add a line `Sitemap: https://YOURDOMAIN/sitemap.xml` to robots.txt.

## What this version does not have
User accounts, reviews, order history and a shopping cart that pays for several items at once. Bag orders arrive as an email.
