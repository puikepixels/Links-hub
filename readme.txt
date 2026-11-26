=== Puike Links Hub ===
Contributors: puikepixels
Donate link: https://puikepixels.com
Tags: link in bio, links page, social links, click tracking, bio link
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 8.3
Stable tag: 1.1.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

One public page on your own WordPress site with an avatar, bio, theme and a list of clickable links, complete with scheduling and click analytics.

== Description ==

Puike Links Hub gives you a "link in bio" style landing page hosted entirely on your own WordPress site — no external services, no heavy dependencies.

= Features =

* Own link page at `/links/{slug}`, independent of your active theme
* Avatar (featured image), bio and color theme (light/dark/custom with your own accent color)
* Optional background image via the media library, with an automatically readable card on top
* Drag-and-drop links builder in the WP admin, no page builder needed
* Built-in icon set (social + general) to pick per link via a dropdown with live preview
* Links and social icons, each optionally schedulable (start/end date) — ideal for temporary campaigns
* Click tracking per link, with an overview per link in the admin
* Works without JavaScript on the public page (redirect-based tracking)

= Data stored =

The plugin registers a custom post type (`pp_link_page`) for your link pages and a dedicated database table for click analytics. No data is sent to external services.

== Installation ==

1. Upload the plugin files to `/wp-content/plugins/puikepixels-links-hub`, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the "Plugins" screen in WordPress.
3. Go to **Settings → Permalinks** and click "Save Changes" to refresh the rewrite rules (this happens automatically on activation, but a manual save doesn't hurt if `/links/...` gives a 404).
4. Go to **Links Hub → New links page** to create your first page.

== Frequently Asked Questions ==

= Does this plugin require a page builder or block editor setup? =

No. Links are managed through a dedicated drag-and-drop metabox in the WP admin — no blocks or shortcodes needed.

= Can I customize the look of the public page? =

Yes. Use the built-in theme presets (light/dark/custom accent color), or override the templates from your own theme. See the "Overriding templates" section in the plugin's documentation for details.

= Does the plugin send any data to external services? =

No. All data, including click analytics, stays in your own WordPress database.

= What happens to my data if I uninstall the plugin? =

When the plugin is deleted through the WordPress admin, the custom database table used for click analytics is removed and all link pages are permanently deleted. Deactivating the plugin (without deleting it) keeps everything intact.

= Can I contribute to the plugin? =

Yes. The plugin is developed on GitHub at https://github.com/puikepixels/Links-hub — fork it there and open a pull request if you'd like to help build it out.

== Overriding templates ==

Every part of the public link page can be overridden from your own theme, so your customizations survive plugin updates.

= How it works =

The plugin looks for matching files in your active theme first (child theme, then parent theme) inside a `puikepixels-links-hub/` subfolder, and only falls back to its own bundled templates when no override is found.

To override a template, copy the file from the plugin's `templates/` directory into your theme, keeping the same relative path:

`wp-content/themes/your-theme/puikepixels-links-hub/single-pp_link_page.php`

= Overridable files =

* `single-pp_link_page.php` — the full link page template
* `parts/avatar.php` — the avatar/profile image
* `parts/bio.php` — the bio text block
* `parts/links-list.php` — the list of links
* `parts/social-links.php` — the row of social icons

= Changing the override subfolder =

If `puikepixels-links-hub/` conflicts with something else in your theme, change it with the `pp_links_hub_template_path` filter, for example in your theme's `functions.php`:

`add_filter( 'pp_links_hub_template_path', function () {
    return 'my-custom-folder/';
} );`

== Changelog ==

= 1.1.0 =
* Added adjustable corner radius settings for the link buttons and the background panel (defaults match the previous look).

= 1.0.4 =
* Tested up to WordPress 7.2.

= 1.0.3 =
* Added an "Overriding templates" documentation section.
* Added Dutch (nl_NL) and English (en_US) translation files.

= 1.0.2 =
* Fixed misplaced/mismatched PHPCS ignore comments so they suppress the correct line, and cleaned up remaining variable-prefix and SQL-escaping warnings.

= 1.0.1 =
* Fixed WordPress Plugin Check / PHPCS findings: literal text domains, escaped/sanitized output and input, renamed an internal function that collided with a deprecated core function name, and completed the readme.md header block.

= 1.0.0 =
* Initial release: public link page, drag-and-drop builder, theming, scheduling and click analytics.

== Upgrade Notice ==

= 1.1.0 =
Adds adjustable corner radius for buttons and the background panel; existing pages look unchanged.

= 1.0.4 =
Compatibility update for WordPress 7.2, no functional changes.

= 1.0.3 =
Adds template override docs and Dutch/English translations, no functional changes.

= 1.0.2 =
Code-quality fixes, no functional changes.

= 1.0.1 =
Code-quality and security hardening fixes, no functional changes.

= 1.0.0 =
Initial release.
