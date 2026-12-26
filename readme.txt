=== Steady Link Checker – Broken Link Checker ===
Contributors: kuraihinote
Tags: broken-link-checker, broken-links, dead-links, link-checker, 404
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Broken link checker that finds broken links and images and wrongly calls fewer working links broken. Runs on your own server, no account.

== Description ==

Steady Link Checker finds links and images in your published content that no longer work, and helps you fix them without opening every post.

It runs entirely on your own server. There is no account to create, no cloud service, no credit card and no limit on the number of links.

**Fewer working links wrongly called broken.** Many sites block automated checks (LinkedIn, Amazon, Cloudflare-protected sites). Other checkers report those links as broken. Steady Link Checker only calls a link *broken* when the answer is clear:

* the page is gone (404 or 410),
* the domain does not exist on two separate checks,
* or the server returned an error, or did not answer, on three checks in a row.

Links that refuse automated checks, time out once or twice, or have certificate problems go under **Needs review**, with a plain explanation, instead of cluttering your broken list.

**Gentle on your server.** Checks run every 15 minutes in small batches with a time limit of 25 seconds. The limit also covers requests that are still waiting for an answer, and two scans never run at the same time. At most three links to the same outside site are checked per run. Results live in two small tables of their own, and nothing is added to your posts.

= What you get for free =

* Unlimited scanning of posts, pages and public custom post types
* Links and image addresses, including relative links
* Clear statuses: Broken, Needs review, Redirect, Working
* Fix links in place: edit a URL everywhere it appears, or unlink it while keeping the text. Every change creates a normal post revision, so you can undo it
* Dismiss links you know are fine
* Check again on demand, or let it recheck working links on a schedule (every 7 days by default)
* Skip any URL pattern (for example `linkedin.com`)
* Menu badge and dashboard widget with the number of broken links
* Editors can use it too (anyone who can edit other people's posts)
* Fully translatable

= Optional Pro add-on =

[Steady Link Checker Pro](https://kuraihinote.github.io/steady-link-checker/) is a separate plugin for people who want more. It adds weekly email reports, links in menus and custom fields, one-click "update every redirected link to its final address", Wayback Machine suggestions for dead pages, and CSV export. Nothing in this free plugin is locked or time-limited.

= Privacy =

This plugin does not collect or send any data about you or your visitors. It only requests the addresses that appear in your own content, to see whether they still work. Each request identifies itself honestly with the user agent `SteadyLinkChecker/1.0.1 (WordPress link checker; +https://wordpress.org/plugins/steady-link-checker/)`, where the number is the plugin version.

== Installation ==

1. Install the plugin from **Plugins → Add New** and activate it.
2. Open **Link Checker** in the admin menu. The first scan starts in the background on its own.
3. Click **Scan now** to finish the first scan faster while the page is open.
4. Optional: adjust what is scanned under **Link Checker → Settings**.

== Frequently Asked Questions ==

= Why is a link under "Needs review" and not "Broken"? =

The site answered in a way that usually means "no robots", such as 403 Forbidden or 429 Too Many Requests, or it did not answer in time. Such links often still work in a browser. Open the link: if it works, click **Not broken** to dismiss it.

= How do I find broken links in WordPress? =

Activate the plugin and open **Link Checker** in the admin menu. The first scan starts on its own, and each problem link is listed with its status, the reason and the posts that use it.

= Why does a link checker report a working link as broken? =

Often because the site refuses automated visitors or is slow to answer. This plugin lists those links under **Needs review** and keeps **Broken** for the clearer cases described above. It can still be wrong, so open a link before you remove it.

= Does it find broken images? =

Yes. It checks image addresses as well as links. You can turn image checks off under **Link Checker → Settings**.

= Does it log the 404 errors my visitors hit? =

No. It checks the links and images inside your published content. It does not watch visitor traffic.

= Will it slow down my site? =

No. Checks happen in the background through WP-Cron in short batches, never while visitors load your pages. If your host disables WP-Cron, set up a real cron job as your host recommends, or click **Scan now** from time to time.

= Does it change my content? =

Only when you click **Edit URL** or **Unlink**. Each change is saved as a normal revision of the post.

= Does it send data anywhere? =

No. There is no tracking and no external service. It only visits the addresses in your own content.

= Does it work on multisite? =

Yes, it works per site. Activate it on each site you want to scan.

= Which links are checked? =

Links (`<a href>`) and images (`<img src>`) in the content of published posts, pages and the custom post types you choose. Email, phone and JavaScript links are skipped.

== Screenshots ==

1. Every link with its status (broken, needs review, redirect or working) and the reason in plain words.
2. Edit a URL once and it is replaced in every post that uses it.
3. Settings: choose content types, recheck interval, batch size and URLs to skip.
4. Dashboard widget with the number of broken links.

== Changelog ==

= 1.0.1 =
* The scan time limit now also covers requests in progress, including redirects.
* Background scans can no longer overlap.
* Checking many links again at once queues the rest when time runs out.
* Domains that no longer exist are now reported as broken on the second check.
* Clearer description.

= 1.0.0 =
* First release.

== Upgrade Notice ==

= 1.0.1 =
Stricter scan time limit.

= 1.0.0 =
First release.
