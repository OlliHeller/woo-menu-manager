=== WooCommerce Menu Manager ===
Contributors: olliheller
Tags: woocommerce, menu, admin, sidebar, navigation
Requires at least: 6.0
Tested up to: 6.7
Requires PHP: 7.4
Stable tag: 1.1.0
License: GPL-2.0+
License URI: https://www.gnu.org/licenses/gpl-2.0.html
WC requires at least: 8.0
WC tested up to: 9.4

Reorganize the WooCommerce admin menu by moving Products, Payments, Analytics, Marketing, and Bookings into the WooCommerce submenu.

== Description ==

**WooCommerce Menu Manager** helps you clean up your WordPress admin sidebar by moving up to five top-level menus into the main WooCommerce submenu:

* Products
* Payments
* Analytics
* Marketing
* Bookings (only if WooCommerce Bookings is active)

You can enable or disable each item individually through the settings page. All menu items continue to function exactly as before — nothing is removed, only reorganized for better usability.

= Key Features =

* **Clean Sidebar:** Move clutter into the WooCommerce main tab.
* **Individual Control:** Choose exactly which items to move.
* **Lightweight:** No performance overhead or core file modifications.
* **Multilingual:** Supports Loco Translate, WPML, Polylang, and .po/.mo files.

== Installation ==

1. Download the plugin ZIP file.
2. Upload it via **Plugins → Add New → Upload Plugin**.
3. Activate the plugin.
4. Go to **Settings → WC Menu Manager** to configure your sidebar.

== Frequently Asked Questions ==

= Will this plugin remove any WooCommerce functionality? =

No. It only reorganizes the menu. All pages continue to work exactly as before.

= Is WooCommerce required? =

Yes. The plugin only acts if WooCommerce is active. If WooCommerce is not installed or deactivated, the plugin will show an admin notice and do nothing.

= Does it support multisite? =

The plugin has not been tested explicitly on multisite setups. Use at your own discretion.

== Changelog ==

= 1.1.0 =
* New: Move the "Bookings" menu of WooCommerce Bookings into the WooCommerce submenu (only shown when WooCommerce Bookings is active)
* Fix: Removed duplicated plugin code that caused a fatal error on activation
* Fix: German translation works again (language files now match the English source strings)
* Fix: Payments menu is hidden for both slugs used by different WooCommerce versions

= 1.0.0 =
* Initial release
* Multilingual support via .po/.mo files
* Full compatibility with WP 6.7 & WC 9.x
* Added WooCommerce activation check

== Upgrade Notice ==

= 1.1.0 =
Adds optional support for the WooCommerce Bookings menu and fixes a fatal error on activation.

= 1.0.0 =
Initial release.
