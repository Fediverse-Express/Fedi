# Security Risk Domains Appeals

A list of Fediverse domains running software that is at least one year out of date or past its supported lifecycle, and may therefore contain known security vulnerabilities. This includes instances running outdated versions of Misskey, Mastodon, and other Fediverse software.

This list is separate from my other blocklists because these domains are included due to software security concerns, not content or user behavior.

## How to Appeal
To be removed from the list, simply update your site to a currently maintained and supported release — one that is not end-of-life or near end-of-life.  Once completed, please either open a ticket here or tag `@LinuxBSD@mivatter.com` or `@Linux@fairy.id` with the details of your changes.  

### Examples

**Misskey:**
If the current stable release of Misskey is 2026.12 and you were using 2020.12 (6 years behind), you would need to upgrade to Misskey 2026.12.

**Mastodon:**
Mastodon maintains legacy, stable, and current releases. Technically, there is also a development branch called Mastodon Nightly. For example, let's presume the current releases are:
*   **Mastodon Nightly:** 5.1.x
*   **Mastodon Current:** 5.0.x
*   **Mastodon Stable:** 4.9.x
*   **Mastodon Legacy:** 4.8.x

If your site was added to the list because it was using, for example, Mastodon 3.0 (7 years behind), you would need to upgrade to a minimum of **Mastodon Stable**.

**Note:** Legacy versions will **not** qualify since you've already established a pattern of neglecting updates. You do **not** need to upgrade to the bleeding-edge release (Mastodon Current, or Mastodon Nightly), but the stable release is the minimum requirement. Of course, if you wish to upgrade to the bleeding-edge release anyway, that is also fine.
