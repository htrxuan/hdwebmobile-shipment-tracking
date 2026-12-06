=== HDWebmobile Shipment Tracking ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: shipment tracking, order tracking, tracking number, carrier, delivery tracking
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.4
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Add a carrier and tracking number to any order and show it to the customer in their order emails and My Account, with a link to the carrier.

== Description ==

HDWebmobile Shipment Tracking adds a simple "Shipment Tracking" section to the WooCommerce order edit screen. Pick a carrier, enter the tracking number, and the customer sees it on their order page (both the classic My Account view and the thank-you page) and receives a "Your order has shipped" email with a direct link to track their package.

Security is built in: every tracking field is strictly allowlist-sanitized on save and escaped on every output, and there is no bulk-import feature at all in this version.

= Key Features =
* Add a carrier and tracking number directly on the order edit screen -- no separate settings page needed
* Predefined carrier list with automatic tracking-link generation: USPS, UPS, FedEx, DHL, GHN, GHTK, Vietnam Post, plus a custom-URL option for any other carrier
* Automatic "Your order has shipped" email the moment a tracking number is first added, with a manual resend option any time after
* Tracking shown on the customer's My Account order page and the order-received/thank-you page
* Strict allowlist sanitization on every field, escaped on every output
* No bulk-import feature, so there is no CSV-parsing attack surface

= Scope & Limitations =
* One tracking number per order -- no multi-package/partial-shipment support in this version
* No bulk CSV import -- a deliberate security tradeoff, not an oversight; see above
* No live carrier-API status polling ("in transit" / "delivered" webhooks) -- just a link to the carrier's own tracking page
* No tracking column on the My Account orders list -- tracking is shown on the individual order page only

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-shipment-tracking/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-shipment-tracking/) first so it can be fixed.

= Need help with your store? =
This plugin is made by [HD Web Mobile](https://hdwebmobile.com/), a small WordPress and WooCommerce studio. If you'd like it set up or customised for your site, or your site has a speed, checkout or PHP update problem, there are [fixed-price fixes and custom work](https://hdwebmobile.com/pricing/). Questions about the plugin itself are always answered for free here in the support forum.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-shipment-tracking` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Open any order's edit screen -- the Shipment Tracking section appears automatically, no configuration needed.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Tracking is added to the order after it is placed, so it works with orders from either Checkout.

= Will it work with my theme? =
It uses WooCommerce's My Account area and order emails, which every WooCommerce-compatible theme supports, classic or block.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Add tracking to an order =
Open an order's edit screen (Screenshot 1), scroll to the "Shipment Tracking" section, choose a carrier, enter the tracking number, and click Update.

= 2. The customer is notified automatically =
The first time a tracking number is saved for an order, a "Your order has shipped" email (Screenshot 2) is sent automatically with a direct tracking link.

= 3. The customer can see it anytime =
The tracking info also appears on the customer's My Account order page (Screenshot 3) and the order-received/thank-you page, for as long as they're logged in or hold the order key.

= 4. Resend the notification =
If you need to resend the shipped email (e.g. the customer says they never got it), click "Resend shipping notification email" on the order edit screen -- no need to re-enter the tracking number.

== Screenshots ==

1. The Shipment Tracking fields on the admin order edit screen.
2. The "Your order has shipped" email.
3. The Shipping section on the customer's My Account order page.

== Changelog ==

= 1.0.4 =
* New: an optional "Look up on WordPress.org" button on the WooCommerce > HDWebmobile page. When an administrator turns it on, newly released HDWebmobile plugins can be installed from that page. It is off by default; see External services in this readme.

= 1.0.3 =
* Improved: on the WooCommerce > HDWebmobile page, other HDWebmobile plugins that are on WordPress.org open WordPress's own plugin details window, where they can be installed. Plugins that are installed but inactive can be activated from their card.

= 1.0.2 =
* Declares compatibility with the WooCommerce Cart and Checkout blocks.
* The WooCommerce > HDWebmobile page is now a card grid with one card per plugin; each card opens its own view, and the page's styles and scripts load only on that page.

= 1.0.1 =
* The WooCommerce > HDWebmobile Overview page now has a short introduction to Store Guardian, a separate paid plugin that test-buys from your checkout every hour. It is hidden once Store Guardian is active. No changes to this plugin's own features.

= 1.0.0 =
* Initial release: carrier + tracking number on the order edit screen, automatic shipped-notification email, customer-facing tracking display, strict input sanitization and output escaping, no bulk-import surface.
