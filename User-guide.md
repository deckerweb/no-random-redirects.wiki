[Deutsch](Anleitung) · [Home](Home)

![No Random Redirects — No URL Roulette](https://raw.githubusercontent.com/deckerweb/no-random-redirects/main/assets/banner-github-en-1280x640.png)

Version **0.1.0** · Plugin requirements **WordPress 7.0+**, **PHP 8.3+** · Redirect feature **WordPress 7.2+**

Successfully tested with WordPress 7.2.

## Downloads

- [Plugin ZIP](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-0.1.0.zip)
- [Standalone MU plugin](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects.php)
- [Snippet bundle](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-0.1.0-snippets.zip)

| Snippet manager | PHP | JSON import |
| --- | --- | --- |
| Code Snippets | [PHP](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-code-snippets.php) | [JSON](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-code-snippets.json) |
| FluentSnippets | [PHP](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-fluent-snippets.php) | [JSON](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-fluent-snippets.json) |
| WPCode Lite | [PHP](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-wpcode-lite.php) | [JSON](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-wpcode-lite.json) |
| WPCodeBox 2 | [PHP](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-wpcodebox-2.php) | — |
| Scripts Organizer | [PHP](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-scripts-organizer.php) | — |
| Advanced Scripts | [PHP](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-advanced-scripts.php) | [JSON](https://github.com/deckerweb/no-random-redirects/releases/download/v0.1.0/no-random-redirects-code-snippets.json) |

## Getting started

No Random Redirects turns off the native random content redirects introduced in WordPress 7.2. The regular plugin declares WordPress 7.0 and PHP 8.3 as minimum versions. The redirect feature only exists from WordPress 7.2 onward.

Choose one installation method.

- **Plugin** — In WordPress, go to **Plugins → Add Plugin → Upload Plugin**, select the plugin ZIP and activate No Random Redirects. Use network activation to apply it throughout a multisite network.
- **Must-use plugin** — Copy the complete standalone `no-random-redirects.php` directly into `wp-content/mu-plugins/`. Create the directory if needed. WordPress loads the file automatically across the installation. Check the PHP and WordPress requirements before copying it.
- **Snippet** — Extract the snippet archive, open the PHP file for your manager and paste its contents into a new PHP snippet. Leave out the opening `<?php` line when the editor supplies it. Use the site-wide PHP scope below and activate the snippet. Keep scheduling and conditional rules off. In multisite, verify that the snippet runs on every intended site.

| Manager | PHP execution setting |
| --- | --- |
| Code Snippets | Functions (PHP), Run snippet everywhere |
| FluentSnippets | Functions, Run Everywhere |
| WPCode Lite | PHP Snippet, Auto Insert, Run Everywhere |
| WPCodeBox 2 | PHP, automatic execution, Run Everywhere |
| Scripts Organizer | PHP, Everywhere trigger |
| Advanced Scripts | PHP, an early site-wide trigger such as `plugins_loaded` if offered by your version |

Code Snippets, FluentSnippets and WPCode Lite also have dedicated JSON imports. In Advanced Scripts, use the Code Snippets JSON with its Code Snippets importer. Review the site-wide execution setting and activate the snippet after importing.

After enabling or removing the plugin or snippet, go to **Settings → Permalinks → Save Changes** on each affected site. Keep your existing permalink structure. This regenerates stored rewrite rules. Purge any page or CDN cache that still serves a previous redirect. Ordinary pages and redirects from other plugins may still respond at the same URLs.

Updates are manual. Upload the replacement plugin ZIP, replace the MU file, or update your existing snippet with the matching download from GitHub Releases. To restore the WordPress feature, deactivate the regular plugin or snippet, or remove the MU file, then save permalinks again.

## Video walkthrough

[![Watch the English video on YouTube](https://raw.githubusercontent.com/deckerweb/no-random-redirects/main/assets/video-preview-en.svg)](https://www.youtube.com/watch?v=ealDKMl2ybw)

## FAQ by topic

### What happens to /random/?

WordPress stops using the native endpoint, including a translated or customized random base and its archive variants. If a normal page or a separate redirect uses the same address, it can still respond.

### Why save permalinks?

WordPress keeps generated URL rules in the database. Go to **Settings → Permalinks → Save Changes** after enabling or removing the plugin or snippet. Keep your existing structure. In Multisite, do this on each affected site.

### What changes in WordPress before 7.2?

The native random redirect feature was introduced in 7.2. Earlier versions do not use the filter this plugin registers.

### How do I update?

Get the matching file from GitHub Releases. Upload the replacement plugin ZIP, replace the MU file, or update your existing snippet.

### What if I already use Site Essentials?

Site Essentials includes a setting for native random redirects from version 1.3.0. Use that setting if Site Essentials is already active. [Site Essentials](https://deckerwebplugins.com/en/plugins/site-essentials/)


## Changelog

### 0.1.0

- **New:** Turn off native random content redirects through the WordPress filter. Available as a regular plugin, a must-use plugin and separate snippets.

## Help and security

[Report a bug](https://github.com/deckerweb/no-random-redirects/issues) · [Security](https://github.com/deckerweb/no-random-redirects/blob/main/SECURITY.md) · [Website](https://deckerwebplugins.com/en/bonus/no-random-redirects/)
