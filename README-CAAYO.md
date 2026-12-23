# CAAYO — Ecommerce Store

CAAYO is a black-and-white ecommerce storefront with an admin panel for importing products from public Pinduoduo/Yangkeduo URLs. No Pinduoduo API key is required.

## Files
- `index.html` — customer storefront (mobile-first, matches the CAAYO app design): menu drawer, live search, hero slider, 5 category tiles, Under ₦1,000 row with See All, product detail sheet, cart drawer, checkout, account/orders and a 5-tab bottom nav. Products come from the backend; if it has none (or is unreachable) four demo products are shown.
- `admin.html` — admin login, product URL importer, image gallery preview, editing, publishing, hide/show, rating fields and an Orders list.
- `server.js` — Express backend, product/order APIs (orders are priced server-side) and URL importer.
- `package.json` — Node/Express dependencies and start command.
- `README-CAAYO.md` — setup instructions.

## Product workflow
1. Open `/admin`.
2. Log in with `ADMIN_PASSWORD`.
3. Paste a Pinduoduo/Yangkeduo product URL.
4. Click **IMPORT LINK**.
5. The backend attempts to resolve the URL and extract title, description, main image, additional gallery images and source price when publicly available.
6. Review/edit the imported information and set the CAAYO selling price.
7. Click **PUBLISH TO CAAYO**.
8. The storefront loads the published product and its image(s) from `/api/products`.

## Product images
Product imagery is not hard-coded into the storefront. The storefront uses the image data supplied by the backend (`image` and `images`). Each product's images can therefore come from the product URL imported in the admin panel. If the source page does not expose usable images, image URLs can be entered manually in the admin panel.

## Categories
The storefront includes Accessories, Men Clothing, Gadgets, Women Clothing and Under ₦1,000. Use matching category values when publishing products.

## Local setup
```bash
npm install
ADMIN_PASSWORD="your-strong-password" npm start
```
Storefront: `http://localhost:3000/`
Admin: `http://localhost:3000/admin`

## Render
Build Command: `npm install`
Start Command: `npm start`
Set `ADMIN_PASSWORD` in Render Environment Variables. The server binds to `0.0.0.0` and uses Render's `PORT`.

## Cloudflare frontend
The storefront calls the server on its own address, so a custom domain needs no code change. Only when it is opened from a Cloudflare workers.dev or pages.dev address does it use `https://caayo-finds-tr6y.onrender.com`. If the backend URL changes, update `CAAYO_API` in `index.html`. Keep the Express backend on a Node-compatible host.

## Importer limitation
Pinduoduo/Yangkeduo can restrict automated requests or hide data behind JavaScript, login or anti-bot protections. This importer does not bypass those protections. If automatic extraction fails, use the manual product fields while keeping the source URL.

## Storage
The backend creates `data/products.json` and `data/orders.json` automatically. JSON storage is suitable for the current prototype/testing stage; move to persistent database storage for a larger production deployment.


## Security and translation (latest update)

- The admin panel is only reachable by typing `/admin` in the address bar. The storefront has no link to it.
- **You must set `ADMIN_PASSWORD`** on your server (Render > Environment). Until you do, admin login is disabled.
- Admin login allows 5 wrong tries, then locks that device for 15 minutes. Sessions last 12 hours and end when the browser tab closes.
- `server.js` serves only the storefront, `/admin` and `/uploads`. Your code and order data are no longer public.
- Chinese product names and descriptions are translated to English when you import or publish, and again on the storefront for any older product. By default this uses the free MyMemory service. For better quality and no daily limit, set `GOOGLE_TRANSLATE_API_KEY` (Google Cloud Translation). Optional: `MYMEMORY_EMAIL` raises MyMemory's free limit.
- Imported product photos are copied to your own server so they do not break. Set `UPLOAD_DIR` to a persistent disk to keep them across redeploys.

## Link import (latest)

- The link import keeps the original fetch that worked first, and only tries extra methods if that gets no product. Paste any public product link in admin (Pinduoduo, 1688, AliExpress or a normal shop). The server pulls the name, description, detail lines (material, colour, options, seller, sales), price and keywords. It also picks up any product photos it finds (never Pinduoduo's own logo), and photos you upload yourself are always kept.
- Anything not in English is translated automatically. The order is Google Cloud Translation (if `GOOGLE_TRANSLATE_API_KEY` is set), then Google's free web endpoint, then MyMemory. The free web endpoint is unofficial, so add the API key for a dependable setup.
- Pinduoduo often refuses requests from servers. When that happens admin tells you, and you type the name and description yourself; the Translate button converts them to English.

## Paystack payments

- Add `PAYSTACK_SECRET_KEY` (from Paystack Dashboard > Settings > API Keys & Webhooks) in your server's environment. Use the `sk_test_...` key first, then the `sk_live_...` key when your Paystack business is approved.
- In the same Paystack page set the **Webhook URL** to `https://YOUR-RENDER-ADDRESS/api/paystack/webhook`.
- The server works out the amount from your product prices, sends the customer to Paystack, then confirms the payment with Paystack before marking the order **paid**. Orders show as pending or paid in admin.
- Without the key, orders are still saved as pending with no payment step.

## Shop features (guest checkout, delivery, shipping, order emails)

- **No account needed.** Customers check out with an email. Orders and details are remembered on their own device only.
- **Delivery:** state dropdown for all 36 states and FCT, then popular areas. Lagos, Delta, Ondo and Edo are free. Every other state pays an additional dispatch fee: set the amount in admin under "Shipping & email settings" (0 means "we confirm the amount with the customer"). Custom locations are routed to +2349055810160.
- **Shipping:** Standard is 2 to 3 months and included. Express is 7 to 10 days at $9/kg for normal products and $21/kg for special and battery products, charged in naira using the dollar rate you set in admin. Set each product's weight and type in the product form.
- **Order emails** go to the customer's checkout email when the order is confirmed and every time you change the stage in admin (Orders list, "Update & email customer"): packaged, loaded onto the ship, left the port, arrived in Nigeria, out for delivery, delivered. The wording lives in the `STAGES` list in `server.js`.
- **Set up email** (pick one) in your server's environment, plus `EMAIL_FROM`, for example `CAAYO <orders@yourdomain.com>`:
  - `BREVO_API_KEY` (Brevo: verify your sender email or domain first), or
  - `RESEND_API_KEY` (Resend: needs a verified domain to email customers).
- **Tracking:** customers use Track my order with the order ID and email. Links in emails open it directly.
- Also: wishlist, sorting, share link, recently viewed, related products, help and delivery info.

## Delivery rules (latest)

- **Pickup is free.** Add pickup points in admin under "Delivery, shipping & email settings", one per line: `Name | State | Area | Address`. If you add none, customers only see door delivery.
- **Door delivery is paid** unless the order's item total reaches the free-delivery minimum (default 100,000 naira, change it in admin). Set the door fee for Lagos, Delta, Ondo and Edo, and a separate fee for the other states. A fee of 0 means "we confirm the amount with the customer" and nothing extra is charged online.
- By default the free-delivery minimum applies only to Lagos, Delta, Ondo and Edo. Tick the box in admin to apply it to every state.
- Express shipping (7 to 10 days) is a separate charge and does not count toward the minimum.
- Pickup orders get their own wording: "Ready for pickup" and "Collected" in emails and tracking.

## Colours, sizes and categories

- **Colours:** when you upload a product photo in admin, the browser works out the main colour of the product (ignoring the plain background and skin tones) and adds it under "Colours". It is a good guess, not perfect, so check the names. Delete rows for photos that are not a different colour. Customers choose a colour on the product page, and tapping a colour jumps to that photo.
- **Sizes:** pick a size type per product: Shoes Adult (20 to 50), Shoes Kids (16 to 35), Clothing Adult (XS to 4XL), Clothing Kids (by age), or Custom. Then tap only the sizes you have. Customers must choose a size before adding to cart.
- **Categories:** admin has a dropdown with the full list (Clothing, Shoes, Bags, Gadgets, Computing, Home & Kitchen, Appliances, Beauty, Health, Jewelry & Watches, Accessories, Baby & Kids, Toys & Games, Sports, Automotive, Tools, Office & School, Pets, Party & Gifts, each with sub-categories). The Categories tab on the store shows them all. The list lives in `admin.html` and `index.html` (`CAT_TREE` and `TREE`) if you want to add more.
- The chosen colour and size are saved on each order line, shown in admin, in emails and in tracking.

- Clothing sizes: S, M, L, XL, 2XL up to 5XL for shirts, tops and clothes, and waist sizes 26 to 46 for trousers and jeans. New sub-categories: Shirts & Tops, Trousers & Jeans, Dresses & Skirts, Jackets & Hoodies.

- **Home page banners:** in admin, the "Home page banners" card lets you add a picture and write the small top line, headline, text and button for each banner at the top of the storefront (where the CAAYO shopping bag is). Up to 5 banners slide automatically; an empty banner keeps the built-in default. Saved in `data/settings.json` (pictures in `UPLOAD_DIR`).

## Free hosting that keeps your data (Render free + free database)

Render's free web service wipes its local files on every restart, redeploy and sleep. To keep products, orders, settings, banners and uploaded photos, use a free Postgres database:

1. Create a free account at **neon.tech** (or Supabase) and create a project. Copy the connection string (starts with `postgresql://`).
2. In Render > your service > Environment, add `DATABASE_URL` = that connection string. Redeploy.
3. Open `https://YOUR-SITE/health`. It should say `"storage":"database"`. If it says `files`, the variable is not set.
4. First start with a database imports any products already saved on the server, then everything is stored in the database. Photos you upload are stored there too (resized, so a small shop fits comfortably in a free plan; check your provider's current free limit).
5. Free services sleep after 15 minutes without visitors and take about a minute to wake. To avoid this, add a free monitor (UptimeRobot) that opens `https://YOUR-SITE/health` every 5 minutes, or use Render's paid Starter instance.

Without `DATABASE_URL` the store still works using local files, for testing only.

## Moving to your own domain later
1. Render > your service > Settings > Custom Domains > Add, then add the DNS records Render shows at your domain registrar. Wait for the green tick.
2. Render > Environment: change `PUBLIC_URL` to `https://yourdomain.com` and Save and deploy.
3. Paystack > Settings > API Keys & Webhooks: change the Webhook URL to `https://yourdomain.com/api/paystack/webhook`.
4. Brevo: verify the domain (Senders, Domains) and use an address on it in `EMAIL_FROM`.
Nothing else changes. Products, orders and photos stay in the database.

## Order emails with Mailjet (free)
Render > Environment: add `MAILJET_API_KEY`, `MAILJET_SECRET_KEY` and `EMAIL_FROM` (as `CAAYO <your-verified-email>`), then Save and deploy. In admin > Orders use "Send test email". Mailjet is used first if its keys are present; otherwise Brevo, then Resend.

## Admin dashboard (tabs)
Orders, Products, Add / edit product, Reviews, Homepage (banners), Settings (delivery, email test).

## Products: options with prices, colours, labels
- Each colour can have its own photo: tap the picture box on the colour row, pick from the product photos or add one from your gallery.
- "Options with their own price" is optional: e.g. Storage 64GB / 128GB / 256GB, each with its own price. Customers must choose one and pay that option's price (the server sets the price). The cheapest option is the "From" price.
- Condition (Brand new, Refurbished, Used, Open box) and labels (Non-refundable, Warranty included, your own...) show on the product page and are saved on each order line.

## Reviews
On a product page customers tap "Write a review", enter name + email, rating and comment. The server accepts it only if that email has an order (paid, or any order while Paystack is not set up) that contains the product. One review per email per product (sending again updates it). Hide or delete reviews in admin > Reviews.

## Home screen layout
Search bar on top, tabs under it (For you + each main category), the banner, an Under ₦1,000 strip (3 items, tap the label for the full under-1k shop), then a 2-column staggered feed of product cards (price, "N sold" from real paid orders, condition tag). The "For you" feed puts about 2 of every 3 items from what the shopper viewed, saved, added to cart or searched (kept in their own browser only), the rest are other products so the feed stays varied.

## Security notes
- Keep every secret in Render > Environment (ADMIN_PASSWORD, DATABASE_URL, PAYSTACK_SECRET_KEY, email keys). Never put them in a file on GitHub.
- Make the GitHub repository Private (Settings > General > Danger Zone > Change visibility). Render can still deploy a private repo.
- The public product API no longer exposes the supplier link or your cost price. Brand names (fashion, luxury, sports clubs) are removed automatically from names, descriptions and labels; edit BRAND_WORDS in server.js to change the list.
- Admin login locks an IP for 15 minutes after 5 wrong passwords. Use a long unique password (12+ characters).
- Public forms (orders, reviews, requests) are rate limited and size limited.

## Product requests and sold-out items
- Customers use "Request a product" (menu, search page, home page, footer) or "Notify me when it's back" on a sold-out product. Admin > Requests lists them with suggested matching products; tap "Email: it's listed" to tell the customer.
- Untick "In stock" on a product to show Sold out. Tick it again and every customer who asked about that exact product is emailed automatically.

## Policy pages
/returns-policy (no returns or refunds except items that arrive broken or seriously damaged), /terms and /privacy-policy are linked from the footer, checkout and emails. Edit the wording in server.js (search for "Returns & Refunds Policy").

## Air and sea shipping (latest)

- **Sea shipping** (free) takes 8 to 10 weeks. **Air shipping** takes 7 to 10 days and is charged by weight ($9/kg normal, $21/kg special and battery items, in naira at your dollar rate).
- **Air billing:** the whole cart is weighed together in kg and grams. Under 1 kg (including 0.50 kg and lighter) is billed as 1 kg. Above 1 kg the exact weight is billed. Example: two 0.4 kg items = 0.8 kg, billed as 1 kg. Two 0.7 kg items = 1.4 kg, billed as 1.4 kg.
- **Air on or off per product:** in the product form, untick "Air shipping available for this product". In admin > Products, tap UNDO AIR to switch it off or ADD AIR to switch it back on. If any item in a cart has air off, the customer only sees sea shipping for that order, and the server rejects air orders for it.
- **Search products in admin:** the Products tab has a search box (name, category or ID) and a filter (air off, air on, hidden, sold out).

## Accounts and the Free Gift (latest)

- **Accounts:** browsing, search, wishlist and the cart work without an account. Checkout needs one (email, phone, password; a 6-digit email code is required when email sending is set up). Orders are linked to the account.
- **Free gift flow:** first-time visitors see a pop-up (CLAIM NOW) and a floating gift button. The Gift Shop has a bar from N0 to N10,000 that fills as items are chosen (never above the limit). After CONTINUE the visitor shares a link; each friend who opens it and creates a verified account fills one of the 3 circles. At 3 the gift unlocks, and it is added free at checkout once the other items in the cart reach N20,000. One gift per account. Below N20,000 the visitor can still check out normally and keep the gift for later.
- **Admin > Free Gift tab:** switch the campaign on or off, set the value, friends needed and minimum purchase, upload or replace the pop-up image (shown with FREE GIFT text over it; a built-in gift drawing is used until you upload one), **upload a brand new gift item** (photos, value, colours, sizes, weight, air on/off) or **add an existing product** with one tap (its photos, colours, sizes and weight are copied, and you can change the gift value), edit or hide or delete gift items, and manage claims (approve flagged friends, unlock, reset, cancel, release).
- **Anti-abuse:** the same email or phone cannot count twice, nobody can refer themselves, and the 3rd signup from one internet connection within 24 hours waits for your approval in Free Gift > Claims.
- Gift items count in air-shipping weight and respect their air on/off switch. Prices and the gift rules are always checked again on the server.

## Fixes: admin photo upload, translation, banner

- Admin product form no longer lets the browser restore old values into the wrong boxes (autocomplete is off on all fields). The half-filled product is saved as a draft while you type and restored by the page itself after a reload. If the phone reloads the page while the photo picker is open, the page tells you to pick the photos again.
- The Translate button never writes the translator's error text ("PLEASE SELECT TWO DISTINCT LANGUAGES") into the name or description. English text stays as it is.
- The home banner grows with its text, so the Shop Now button and dots are never cut off on narrow phones.

## Required choices and order pictures
- If a product has options (for example storage), colours or sizes, the customer must choose each one before it can be ordered. The product page buttons read "SELECT COLOUR", "SELECT SIZE" and so on until everything is chosen, a cart line saved without a choice is flagged and blocks checkout, and the server refuses any order that is missing one.
- In admin > Orders every ordered item shows its picture (the chosen colour's photo), its options, quantity and price. Tap a picture to enlarge it.

## Collections (special sales such as "Beat the Heat")
Admin > Homepage > Collections: name a collection, tick the products for it, save. Then in a banner choose "Button opens" > "Collection: <name>". The banner button opens a page with only those products, and the collection also appears as a tab next to "For you" on the home page. Deleting a collection shows "This sale has ended" to anyone who still has the old link, so also change any banner that pointed to it. A banner set to "Picture only" has no button.

## Menu and new categories (latest)
- The menu is grouped: Shop (Home, All categories, Under ₦1,000), Categories, then Request a product. "Under ₦1,000" now uses the naira sign everywhere.
- In admin > Add / edit product, the Category box is searchable. Type to find a category or sub-category. If it is not there, tap **+ Create "your text"**, choose a main category to put it under (or "Make it a main category") and it is saved and appears in the store menu and Categories page.

## Black Friday bar and Challenge banner (redesign)
- **Black Friday bar:** a slim black bar with "BLACK FRIDAY" in spaced capitals, "Offer ends in", and a plain countdown (days / hrs / min) split by thin lines. Tapping it opens all products.
- **Challenge banner:** eyebrow, the full title, "2 winners | 9 days left", a thin divider, then "The prize" with each item (iPhone, Microphone, Ring light...). A white JOIN button opens the challenge. If you upload a challenge picture in admin it shows as a small square on the left. After the draw it shows "Winners announced" and a "See winners" button.
- No emojis in either bar or in the challenge sheet. Fits phones down to 320px wide. Admin settings are unchanged.

## Ghana and other countries (new)
- **Files to upload together:** `index.html`, `admin.html`, `server.js`, `challenge.js` and the NEW file `countries.js`.
- **Country and currency:** the store detects the visitor's country (no sign-up needed) and shows prices in naira (Nigeria), cedis (Ghana) or US dollars (everywhere else). Visitors can change it in the menu under "Country & currency". Sign-up also asks for the country.
- **Detection:** the server uses the Cloudflare country header when your domain is behind Cloudflare, otherwise a free IP lookup, and the phone's time zone as a last resort. IP addresses are never saved.
- **Payment:** Paystack still charges in naira. Cedi and dollar prices are shown for convenience, and the checkout says how much is charged in naira.
- **Cedi rate:** admin > Settings > "Ghana and other countries". Type the rate (naira per GH₵1) or tick "update automatically".
- **Shipping rules:** Nigeria: as before. Ghana: standard shipping free, air at the normal air rate, no dispatch or door fees. Other countries: standard shipping $12 per kg (about 3 months, not air) or air $24 per kg (7 to 10 days), no other charges, with a "Free shipping coming soon" note (switch it off in the same settings box).
- **Pickup points:** admin > Settings > "Free pickup points": choose a country and its regions load automatically, with the currency, phone code and delivery rules filled in.
- **Challenge:** admin > Challenge shows registered accounts and challenge members, lets you add people by hand (name, optional phone or email, points) and give bonus points to members. People added by hand count in "joined", rank and the draw.
- **Stats:** admin > Stats > "Visitors by country".
- **Challenge banner:** small bar, tap to expand. Emojis replaced by icons.

## Challenge page and editable wording (latest)

- The challenge has its own page: `https://www.caayofinds.com/challenge` (also `/win`), served from `challenge.html`. It has a Back button, section shortcuts, the prize, how to win, the leaderboard, the rules, and (when logged in) the visitor's own referral link and a points breakdown. Its Join button opens the join pop-up in the shop (`/?challenge=1`).
- In **Admin > Challenge** you can edit: the home page card (heading, short text, button text), the challenge page intro, the "How to win" steps, the Rules, and up to 4 extra boxes. Leave a field empty to use the standard wording. Tap **SAVE CHALLENGE**; visitors see changes within a minute.

## Optional referral code at sign-up

- The Create account form (and the Google "almost done" step) has an optional **Referral code** box. It is filled in automatically when the visitor came from a `?ref=` link, and can be typed by hand.
- The code is checked before the account is created (`GET /api/ref/check`). A wrong code shows a message; an empty box is fine.
- The owner of the code gets the sign-up points set in Admin > Challenge (default 1 point per friend). Scores refresh every 60 seconds.

## Christmas mode

- Admin > Settings > **Christmas mode**: tick "Christmas mode is ON", edit the message, optionally set a time for it to switch itself off, then SAVE SETTINGS.
- On the storefront it adds falling snow, string lights under the header, a Santa hat on the logo, a red cart badge and a red message strip. It is off by default, works in dark and light mode, and the snow is skipped for visitors who have "reduce motion" turned on.

## Google icon and share picture

- `favicon.png`, `apple-touch-icon.png`, `icon-512.png` and `og-image.png` now use the CAAYO logo with the Santa hat. The old icons are saved in `old-icons/` (copy them back over the files in the main folder after Christmas to restore the white "C").
- `index.html` has the icon links, a description, share-picture tags and Organization data (logo) for Google. Google refreshes icons slowly (days to weeks). In Google Search Console, use URL Inspection on https://www.caayofinds.com/ and tap "Request indexing" to speed it up.
- Christmas mode now shows the "Merry Christmas from CAAYO" banner image (`xmas-banner.jpg`), a snowflake beside the logo, a Santa hat on the logo and on the challenge trophy, and snow that keeps falling.

## Christmas mode update (picture match, snow and sound)

- The hat on the logo and on the challenge trophy, the red gift button, and the hero banner are cut from the design picture (`xmas-hat.png`, `xmas-trophy.png`, `xmas-gift.png`, `xmas-hero.webp`). In Christmas mode the hero banner replaces the normal sliding banners; they come back when Christmas mode is off.
- The challenge bar shows the trophy with the hat, "Win Amazing Prizes & Earn Points!" (the text can be changed in Admin > Challenge > Home page card) and a "Join Now" button.
- Snow is tiny and falls for the first 4 seconds only, while `xmas-sound.mp3` (the sound from the video) plays. Phones only allow sound after a touch: if the sound is blocked when the page opens, the snow and the sound start together on the visitor's first tap.

## Latest changes: smaller editable Christmas hero, 4-second sound, air-only phones and laptops

- **Christmas hero banner** (Admin > Settings > Christmas mode > Christmas hero banner): show or hide it, choose Small / Medium / Large, edit the two headings, the text and the button, or upload your own picture. Put *stars* around words to make them red. "Use built-in picture" goes back to the default. Save with SAVE SETTINGS.
- **Sound and snow** now play every time the page opens or is refreshed. The sound stops by itself after about 4 seconds (it fades out), the same time the snow stops. On phones the sound can start only after a touch, so if it is blocked the snow and sound start together on the first tap.
- **Phones and laptops ship by air only.** Products in the categories Handsets and Laptops cannot be sent by sea. At checkout the sea option is greyed out and air is chosen automatically, the product page says "Air shipping only", and the server refuses a sea order for them. If a cart mixes a phone with other items, the whole order goes by air. Any other product can also be made air-only with the new "Sea shipping available" box in the product form.

## Price safety (checked)

- At checkout the server ignores any price, total or amount sent by the browser. It looks up each product by its id in the database, works out the price (including variants, Black Friday prices and shipping) itself, and sends that amount to Paystack. When Paystack confirms, the server checks the paid amount, the currency and the order reference before marking the order paid.
- Tested with a changed price, total, amount, fake order lines, negative quantities, unknown variants and a fake free gift: the order total always came out as the real price.
- The server now prints a warning at start-up if `PAYSTACK_SECRET_KEY` is missing, because without it orders are accepted without payment.

## Order confirmation and reminder emails

- The "order placed" confirmation goes out the moment Paystack confirms payment. If the customer closes the page and the Paystack webhook never arrives, a check that runs **every minute** asks Paystack about recent unpaid orders (first at 45 seconds), marks the paid ones, and sends their confirmation. If the email service was down, the confirmation is tried again every minute for 3 tries, then every 10 minutes, then hourly, for up to 3 days, and the same email is never sent twice at once. This also works if you moved the order to "processing" before the email went out.
- Admin > Check your order emails has a new button, **RUN EMAIL CHECK NOW**. It runs the confirmation check and the cart reminders straight away and tells you how many were found, sent, and why anyone was skipped (recently emailed, unsubscribed, already paid, or an error from the email provider).
- Cart reminders go out 2 hours after the last cart change (set `CART_REMINDER_HOURS` to change it) to verified customers, at most once every 3 days each, and they are checked every 5 minutes.
- Free hosts put a site to sleep after 15 quiet minutes, and a sleeping site cannot send emails. To keep it awake, add a free monitor (UptimeRobot or cron-job.org) that opens `https://www.caayofinds.com/healthz` every 5 minutes. Or set `CRON_KEY` on the server and have the monitor open `https://www.caayofinds.com/api/cron/run?key=YOUR_CRON_KEY`, which also runs both email jobs.


## Privacy, age check and device shipping (latest)
- **Entry consent:** the first time someone opens the store (or the challenge page) they must tick three boxes: 18 or older; accept the Privacy Policy, Terms and Returns Policy; agree to how data is processed, including providers outside Nigeria. The choice is saved on their device. When you change the policies, change `V` in the consent script in `index.html` and `challenge.html` so everyone is asked again.
- **Age at signup:** creating an account (email or Google) needs "I confirm I am 18 years old or older". The server refuses signups without it and saves the date (`ageConfirmedAt`).
- **Privacy Policy** now covers: who we are and the business address, every provider (Paystack, email, hosting, Cloudinary, Google sign-in), transfers outside Nigeria, cookies and device storage (no session recording), retention periods, breach reporting within 72 hours, the full list of NDPA rights with a 30-day reply time, the NDPC complaint link, emails and unsubscribing, and the 18+ rule.
- **Business address:** admin > Settings > "Business address". It appears at the bottom of every email and in the Privacy Policy.
- **Phone, tablet and laptop shipping fee:** admin > Settings. Each type has its own fee in naira per item, added on top of normal shipping and shown at checkout, in admin orders and in emails. Uses the categories Handsets, Tablets and Laptops. 0 = no fee.
- **Free pickup points** in admin > Settings are now collapsed; tap the heading to open them.

## Express Shipping (air, 1-2 weeks) and delivery wording (latest)
- **New centre tab** in the bottom bar: "EXPRESS SHIPPING 1-2 weeks" (text, not an icon). It opens a list of every product with Express Shipping on.
- **Rate:** admin > Settings > "Express Shipping: ₦ per kg" (default ₦17,000).
- **Adding a product:** open it in admin, tick "EXPRESS SHIPPING (air, 1-2 weeks)" and type its weight again (fresh weight, the box starts empty). On save, weight × rate is added into the selling price (options too). Unticking takes the same amount back out. The form shows the new price before you save.
- **At checkout** Express Shipping items are not weighed or charged. A cart of only those items shows "Express air shipping, 1 to 2 weeks". In a mixed cart the other items keep their normal sea or air choice.
- **Sea shipping wording:** "in rare cases up to 3 months because of rerouting or weather" now appears in the Terms, the Returns/Delivery policy, the Privacy Policy (Delivery times), checkout, product pages, order emails and the entry consent box. The consent version changed, so every visitor sees the entry box again once.

## Flat device fees vs per-kg (latest)
- **Normal goods:** Express Shipping adds weight × ₦17,000 per kg into the price (rate in Settings).
- **Phones and laptops (and tablets):** a flat naira fee per item, not per kg. Defaults: phone ₦35,000, laptop ₦40,000, tablet ₦0 (set it in Settings > Phone, tablet and laptop shipping fee). With Express Shipping on, the flat fee is added into the price and no weight is needed. Without it, the flat fee is charged at checkout on top of normal shipping. Express Shipping devices are never charged twice.


## Black Friday cancelled and Express Shipping as a second price (latest)
- **Black Friday:** retired in `server.js` (`BF_RETIRED = true`). Customers pay exactly the saved price, nothing is crossed out, and the Black Friday strip and tags are gone. The controls in admin are hidden.
- **Express Shipping is now a second price on the same product.** The saved price stays the normal price and the product stays in the normal shop. Tick "ALSO SELL WITH EXPRESS SHIPPING" in admin (type the weight again; phones, tablets and laptops use their flat fee) and the product also shows in the Express Shipping tab at normal price + shipping fee. On the product page the customer picks Normal shipping or Express shipping, 1-2 weeks. The cart holds each choice separately.
- Products saved with the earlier version (fee added into the saved price) are fixed automatically the first time the server starts.

## Flat device shipping, Solar, AI assistant and customization (latest)
- **Phones, tablets, laptops:** flat fee per item only (Settings). Never weighed, no per-kg charge, air only (sea is blocked at checkout). Fixed a bug of mine that let the sea option show for them.
- **Categories:** new "Phones & Tablets" group (Handsets, Tablets) and "Solar" group (Solar Panels, Solar Lights, Inverters & Controllers, Solar Batteries). Phone cases and chargers are kept out of Handsets.
- **Built-in CAAYO support assistant (no external AI provider or API key):**
  - Runs inside `server.js` and uses local intent rules, store settings, the product catalogue and recent chat context. It does not call Anthropic, OpenAI or another AI API.
  - Answers supported greetings, shipping, express shipping, device shipping fees, product prices, catalogue searches, payment methods, basic cancellation/refund policy and authenticity questions with cautious wording.
  - If a question is not covered by its built-in knowledge, it creates a human-support handover and sends the team a notification. The assistant can still answer supported questions while a handover is pending.
  - Admin > Chats retains the owner knowledge box and saved FAQ answers. Category sorting uses local category rules.
  - Important limitation: this is a self-contained rules-and-context engine, not a large language model. It cannot reliably understand every phrasing or generate human-level open-ended responses. Add verified Q&A facts in the admin knowledge box to expand its coverage.
  - Chats are kept 12 months and are covered in the Privacy Policy.
- **Customization:** on a product, tick ALLOW CUSTOMIZATION and choose name / picture / logo. Customers always also write what they want. Their details travel with the order (admin orders and emails). Customer photos go through `/api/custom-upload` (images only, small, rate limited).

## Renamed: Express Shipping, 1-2 weeks
"Free Shipping" is now called "Express Shipping" everywhere customers and admin see it (bottom tab, product page, cart, checkout, policies, AI answers, admin). The price includes the air shipping, so nothing more is charged for shipping. The consent box version changed again so visitors accept the updated policies.


## CAAYO customer AI assistant (customer chat upgrade)

- The help chat uses the live published catalogue to suggest likely product matches from a customer's natural-language description.
- Verified signed-in customers are recognised by their account ID. The assistant can use a short excerpt of that customer's own earlier chat history for continuity. Guest conversations remain linked to their existing random chat session ID, which is saved in the browser.
- Customers can submit a product request directly in chat by describing an item that is not listed and providing their name and email in the chat contact fields. The request is saved in the existing Admin > Requests queue, and the customer receives the existing request confirmation email when email is configured.
- Product authenticity is not assumed: the assistant must not claim an item is genuine or officially authorised unless that exact fact has been entered in trusted owner knowledge.
- Existing shipping information, Paystack checkout, admin chat handover and order workflows are retained.


## Customer-service handover correction

- A chat marked as awaiting a human no longer disables the AI for all later customer messages. The assistant continues answering questions it can safely answer while the staff handover remains pending.
- A direct request to speak to a person creates a handover and notifies support.
- The customer-facing pending-handover notice is now driven by the `needsHuman` flag and disappears when a staff reply clears that flag.
- The assistant's instructions now explicitly prioritise natural customer-service replies to ordinary price, product, shipping, availability, payment-method and website-navigation questions. It asks a clarifying question when product context is missing, and escalates only when staff access or unknown information is genuinely required.
