# WooCommerce Performance Checklist

A practical checklist for diagnosing a slow WooCommerce store and a slow checkout. It is written for developers, agencies and store owners who want to find the real bottleneck before buying a new plugin or a bigger server.

Work through it top to bottom. Measure first, change one thing at a time, and measure again.

## Contents

- [1. Measure before you change anything](#1-measure-before-you-change-anything)
- [2. Hosting, PHP and server](#2-hosting-php-and-server)
- [3. Page cache](#3-page-cache)
- [4. Object cache](#4-object-cache)
- [5. Orders storage (HPOS)](#5-orders-storage-hpos)
- [6. Database cleanup](#6-database-cleanup)
- [7. Cron and background jobs](#7-cron-and-background-jobs)
- [8. Slow queries and plugin audit](#8-slow-queries-and-plugin-audit)
- [9. Cart and checkout](#9-cart-and-checkout)
- [10. Front end, images and CDN](#10-front-end-images-and-cdn)
- [11. Logging and monitoring](#11-logging-and-monitoring)
- [12. Measure after and keep it fast](#12-measure-after-and-keep-it-fast)
- [Sources and further reading](#sources-and-further-reading)
- [Contributing](#contributing)
- [License](#license)
- [About IMADO](#about-imado)

## 1. Measure before you change anything

- [ ] **Record a baseline for key pages: home, category, product, cart, checkout.** Without numbers you cannot tell which change helped.
- [ ] **Measure server response time (TTFB) for logged out and logged in users separately.** Cached guests and uncached customers are two different performance problems.
- [ ] **Check field data in the Chrome UX Report or PageSpeed Insights, not only lab scores.** Real user data shows what customers actually experience.
- [ ] **Time the full checkout flow: add to cart, open checkout, change shipping, place order.** Checkout slowness often comes from AJAX calls that a single page test never triggers.
- [ ] **Note traffic peaks, cron schedules and recent deployments.** Many "random" slowdowns line up with imports, backups or a plugin update.
- [ ] **Test on a staging copy with production sized data.** An empty staging database hides the problems that hurt the live store.
- [ ] **Load-test the full purchase flow on staging.** Use production-sized data and a sandbox or stubbed gateway. Record p95 for add-to-cart, shipping updates and order placement, plus the success rate and orders per minute. Run with warm cache and after a purge.

## 2. Hosting, PHP and server

- [ ] **Run a supported PHP version that WooCommerce recommends.** Newer PHP versions are faster and still receive security fixes; check the WooCommerce server requirements and php.net supported versions.
- [ ] **Confirm OPcache is enabled and large enough.** Without it PHP recompiles every file on every request.
- [ ] **Size PHP and WordPress memory limits from measured demand.** WooCommerce recommends at least 256 MB for WordPress. Consider 512 MB for imports or reports that need it, and account for concurrent workers.
- [ ] **Check MySQL or MariaDB version and resources.** WooCommerce lists minimum versions, and an overloaded shared database server slows every uncached request.
- [ ] **Size `innodb_buffer_pool_size` to the database size, so the working set of data and indexes fits in memory.** Reads from RAM are far faster than reads from disk, and the 128 MB default is too small for most stores.
- [ ] **Check PHP-FPM saturation under uncached traffic.** Watch `listen queue` and increases in `max children reached` during peaks. Size `pm.max_children` using measured worker memory, CPU capacity and RAM reserved for the database and Redis.
- [ ] **Load-test your PHP-FPM process manager settings.** Consider `pm = static` for predictable peaks if you can afford the resident memory. Compare queue depth, checkout p95 and memory headroom against your current pool.
- [ ] **Use HTTP/2 or HTTP/3 and TLS on the server or CDN.** Modern protocols reduce connection overhead for many small assets.
- [ ] **Keep the database and PHP on the same region or network.** Latency between app and database is added to every query.

## 3. Page cache

- [ ] **Enable full page caching for anonymous visitors.** Serving cached HTML is the cheapest way to cut server load on catalog pages.
- [ ] **Exclude Cart, Checkout and My Account pages from the page cache.** These pages are customer specific, and caching them breaks carts and logins.
- [ ] **Bypass shared HTML cache for WooCommerce session and cart cookies by default.** Cache catalog HTML for these sessions only after verifying it contains no session-specific content and personalized requests bypass shared caches.
- [ ] **Check that query strings used by filters and tracking do not create endless cache variants.** Fragmented caches have low hit rates and still hit PHP.
- [ ] **Verify cache hit rate with response headers, not with the plugin dashboard.** Headers show what really happens at the server or CDN.
- [ ] **Verify cache exclusions at both the CDN and origin.** Include localized `order-received` and `order-pay` routes, invoice downloads and session-specific Store API responses.
- [ ] **Test isolation with two independent sessions after warming the cache.** Use different carts and test orders. Verify each session sees only its own cart, confirmation and invoice.
- [ ] **Set cache purge rules for product, price and stock changes.** Stale stock and prices cost more than a slightly lower hit rate.
- [ ] **Warm the page cache after a purge.** Use your sitemap to find cacheable URLs, starting with your most important categories and products. Cap concurrent requests to avoid overloading the origin. Repeat a few requests as a guest and confirm `HIT` in the cache status header.

## 4. Object cache

- [ ] **Add a persistent object cache (Redis or Memcached) for stores with logged in or cart traffic.** It keeps repeated database lookups in memory for requests the page cache cannot serve.
- [ ] **Confirm the object cache drop-in is active and connected in Site Health or Query Monitor.** A misconfigured drop-in silently falls back to the database.
- [ ] **Check memory size and eviction policy of the cache server.** A cache that is too small keeps evicting the keys you need.
- [ ] **Use a unique key prefix per site on shared Redis servers.** Staging and production sharing keys causes strange bugs.
- [ ] **Consider Redis-backed WooCommerce sessions if session writes are a measured database bottleneck.** On staging, test session TTL, eviction under memory pressure and behavior during a Redis outage. Verify cart continuity across cutover and rollback.
- [ ] **Flush the object cache after migrations and large imports, not on every request.** Frequent flushes remove the benefit entirely.

## 5. Orders storage (HPOS)

- [ ] **Check whether High Performance Order Storage (HPOS) is enabled.** HPOS stores orders in dedicated tables instead of the posts and postmeta tables, which is designed to scale better.
- [ ] **Check HPOS compatibility before switching.** Review WooCommerce’s compatibility screen and test custom code and integrations that read or write orders.
- [ ] **Complete the sync and verify order data on staging.** With compatibility mode on and off, test each active payment method, refunds and subscription renewals where applicable.
- [ ] **Disable compatibility mode after order data and critical flows pass verification.** Rehearse the rollback and verify that legacy storage is synchronized before switching back.

## 6. Database cleanup

- [ ] **Measure total autoloaded options size and list the largest autoloaded rows.** Autoloaded options are read on every request; WordPress 6.6 added a Site Health warning when this grows too large.
- [ ] **Set `autoload` to off for large options that are not needed on every page.** Leftovers from removed plugins are common offenders.
- [ ] **Delete expired transients and check for transients that never expire.** Without an object cache, transients live in the options table and bloat it.
- [ ] **Check the size of `wp_woocommerce_sessions` and that expired sessions are being cleared.** A huge sessions table slows cart and checkout writes.
- [ ] **Review Action Scheduler tables for millions of completed, failed or canceled actions.** Large `actionscheduler_actions` and logs tables slow both admin and background processing.
- [ ] **Look for orphaned postmeta and leftover tables from removed plugins.** Dead data still costs disk, backups and index size.
- [ ] **Check that frequently filtered columns have suitable indexes.** Missing indexes on custom queries turn simple lookups into full table scans.
- [ ] **Take a backup before any cleanup.** Cleanup queries are irreversible.

## 7. Cron and background jobs

- [ ] **Replace page view triggered WP-Cron with a real system cron (`DISABLE_WP_CRON` plus a server schedule).** Visitor triggered cron adds work to random customer requests and is unreliable on cached sites.
- [ ] **Check the Action Scheduler queue (WooCommerce \> Status \> Scheduled Actions) for past due and failed actions.** A stuck queue delays emails, webhooks, subscriptions and stock syncs.
- [ ] **Find which plugins schedule the most jobs and how often.** One aggressive sync job can saturate PHP workers every minute.
- [ ] **Move heavy imports, feed generation and ERP syncs out of peak hours.** Background jobs share the same CPU and database as checkout.
- [ ] **Confirm retention for completed scheduled actions and their logs.** Retention keeps the tables from growing forever.

## 8. Slow queries and plugin audit

- [ ] **Profile slow pages with Query Monitor on staging.** It shows slow and duplicate queries, HTTP API calls and which plugin or theme component caused them.
- [ ] **Enable the database slow query log or an APM tool on production if available.** Real traffic patterns reveal queries that staging never runs.
- [ ] **List every active plugin with its purpose and owner.** Plugins nobody can explain are the first candidates to remove.
- [ ] **Measure the cost of each plugin by disabling it on staging and comparing timings.** Plugin count matters less than what each plugin does on each request.
- [ ] **Check for plugins loading assets and logic on every page when needed on one.** Sliders, form builders and page builders often load globally.
- [ ] **Load plugins conditionally per request with an MU-plugin, so each URL or request type (front end, admin, REST, AJAX, cron) loads only the plugins it needs.** Less PHP and fewer queries per request, especially on checkout and API calls; see [plugin load optimization](https://imado.co/services/wordpress-plugin-load-optimization).
- [ ] **Look for remote HTTP requests made during page load (license checks, update checks, external APIs).** A slow external server becomes your slow server.
- [ ] **Review theme templates and custom code for uncached `WP_Query`, `meta_query` and loops inside loops.** Custom code is often the real bottleneck on older stores.
- [ ] **Remove or replace abandoned plugins.** Unmaintained code is a performance and security risk at the same time.

## 9. Cart and checkout

- [ ] **Check whether cart fragments (`wc-cart-fragments`) load on every page.** That AJAX request runs uncached on each page view; WooCommerce documents best practices for limiting it.
- [ ] **Evaluate the Store API for add-to-cart and mini-cart updates.** Before caching catalog pages across sessions, verify that the shared HTML is session-neutral and that cart responses are excluded from shared caching.
- [ ] **Time each AJAX call on checkout: `update_order_review`, shipping calculation, coupon, payment.** Checkout feels slow when one of these is slow, not the page itself.
- [ ] **Check live shipping rate APIs and cache their results where the provider allows it.** Each address change can trigger several remote calls.
- [ ] **Check payment gateway scripts and API timeouts.** Payment scripts are external and can block rendering or order placement.
- [ ] **Review checkout field plugins, address validation and fraud tools for extra requests.** Every add-on in checkout adds latency at the most valuable step.
- [ ] **Test with a real cart: several products, a coupon, a logged in customer.** Simple test carts hide slow tax, discount and shipping logic.
- [ ] **Test successful, declined and retried payments on staging.** Check the return from the gateway, webhook delivery, final order status and duplicate orders. Review CDN and origin logs for blocked checkout or callback requests.
- [ ] **Check that order placement does not wait on slow synchronous tasks (ERP push, CRM, emails).** Non critical work can be queued after the order is saved.
- [ ] **Send order emails in the background.** In WP Mail SMTP Pro, enable [Optimize Email Sending](https://wpmailsmtp.com/docs/a-complete-guide-to-miscellaneous-settings/#Optimize_Email_Sending) under Settings → Misc. Verify that system cron runs and check how long a test order email takes to arrive.
- [ ] **Compare classic shortcode checkout and the Checkout block on staging if you plan to switch.** Extensions you rely on may behave differently.

## 10. Front end, images and CDN

- [ ] **Track Core Web Vitals: LCP, INP and CLS.** web.dev defines "good" as LCP up to 2.5 s, INP up to 200 ms and CLS up to 0.1 at the 75th percentile.
- [ ] **Audit third party scripts: chat, tracking, reviews, A/B tests, heatmaps.** They often cost more main thread time than the store itself.
- [ ] **Load non critical scripts with `defer` or after consent and interaction.** Fewer blocking scripts improve both LCP and INP.
- [ ] **Check for tracking requests on every page view.** In DevTools → Network, check whether PixelYourSite Free or another analytics plugin sends an extra event request to WordPress on each page load, including cached pages. Remove redundant calls and retest purchase tracking.
- [ ] **Consider server-side tracking to reduce browser work.** Move supported tags to an edge service such as [Cloudflare Zaraz for WooCommerce](https://imado.co/blog/cloudflare-zaraz-for-woocommerce). Compare browser requests and JavaScript work before and after, and verify consent and purchase deduplication.
- [ ] **Serve images in modern formats with correct sizes and `srcset`.** Oversized product images are the most common LCP problem on catalog pages.
- [ ] **Do not lazy load the main product or hero image.** Lazy loading the LCP image delays it.
- [ ] **Set width and height on images, embeds and banners.** Reserved space prevents layout shifts.
- [ ] **Use a CDN for static assets and, if your setup supports it, for cached HTML.** Shorter distance to the visitor lowers latency for international stores.
- [ ] **Offload public media to object storage.** Serve product images and their `srcset` variants from a custom media domain backed by [Cloudflare R2](https://developers.cloudflare.com/r2/buckets/public-buckets/) or similar storage. Confirm that image URLs use the media domain and repeat requests hit the CDN cache.
- [ ] **Limit web fonts and preload the ones used above the fold.** Fonts block text rendering and can shift layout.
- [ ] **Check heavy product filters and search for front end and back end cost.** Faceted search on large catalogs often needs a dedicated index.

## 11. Logging and monitoring

- [ ] **Keep `WP_DEBUG_DISPLAY` off on production and log errors to a file instead.** Displayed notices leak information and add output to every page.
- [ ] **Review PHP error logs and WooCommerce logs (WooCommerce \> Status \> Logs) for repeated errors.** Thousands of warnings per minute slow the site and hide real problems.
- [ ] **Turn off verbose debug logging in payment, shipping and sync plugins after troubleshooting.** Debug logs grow fast and write on every request.
- [ ] **Set up uptime and response time monitoring for home, product and checkout.** You want to know about a slow checkout before customers tell you.
- [ ] **Correlate a spike in 502 or 504 errors with origin logs.** Match timestamps across proxy logs, PHP-FPM slow logs and APM traces. Check whether slow payment or shipping APIs are holding workers open.
- [ ] **Use the WooCommerce System Status Report when asking for help.** It gives support teams versions, settings and active plugins in one place.

## 12. Measure after and keep it fast

- [ ] **Repeat the same measurements from section 1 under the same conditions.** Same pages, same device profile, same cache state.
- [ ] **Write down every change and its measured effect.** A change log makes rollbacks and future audits much faster.
- [ ] **Watch field data for at least 28 days after major changes.** Chrome UX Report data is a rolling 28 day window.
- [ ] **Set release thresholds for checkout regressions.** Repeat the staging load test with the same traffic mix and cache states. Set per-step p95 and order-success targets from the baseline and expected peak traffic.
- [ ] **Re-run this checklist after major WooCommerce, theme or hosting changes.** Performance is a habit, not a one time project.

## Sources and further reading

- [WooCommerce server requirements](https://woocommerce.com/document/server-requirements/)
- [WooCommerce performance best practices](https://developer.woocommerce.com/docs/best-practices/performance/)
- [Configuring caching plugins for WooCommerce](https://developer.woocommerce.com/docs/best-practices/performance/configuring-caching-plugins)
- [High Performance Order Storage](https://developer.woocommerce.com/docs/features/orders/high-performance-order-storage/)
- [Best practices for the cart fragments API](https://developer.woocommerce.com/2023/06/16/best-practices-for-the-use-of-the-cart-fragments-api/)
- [WooCommerce Store API](https://developer.woocommerce.com/docs/apis/store-api/)
- [Store API cart endpoint](https://developer.woocommerce.com/docs/apis/store-api/resources-endpoints/cart)
- [WooCommerce System Status Report](https://woocommerce.com/document/understanding-the-woocommerce-system-status-report/)
- [Action Scheduler](https://actionscheduler.org/)
- [WordPress performance: caching](https://developer.wordpress.org/advanced-administration/performance/cache/)
- [WordPress performance: optimization](https://developer.wordpress.org/advanced-administration/performance/optimization/)
- [WordPress performance: PHP](https://developer.wordpress.org/advanced-administration/performance/php/)
- [Options API and large autoloaded options (WordPress 6.6)](https://make.wordpress.org/core/2024/06/18/options-api-disabling-autoload-for-large-options/)
- [Transients API](https://developer.wordpress.org/apis/transients/)
- [Hooking WP-Cron into the system task scheduler](https://developer.wordpress.org/plugins/cron/hooking-wp-cron-into-the-system-task-scheduler/)
- [Debugging in WordPress](https://developer.wordpress.org/advanced-administration/debug/debug-wordpress/)
- [Query Monitor](https://querymonitor.com/)
- [PHP-FPM configuration](https://www.php.net/manual/en/install.fpm.configuration.php)
- [MariaDB InnoDB buffer pool](https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-buffer-pool)
- [PHP supported versions](https://www.php.net/supported-versions.php)
- [Web Vitals](https://web.dev/articles/vitals)
- [Interaction to Next Paint](https://web.dev/articles/inp)
- [Time to First Byte](https://web.dev/articles/ttfb)
- [Chrome UX Report](https://developer.chrome.com/docs/crux)
- [PageSpeed Insights](https://pagespeed.web.dev/)
- [WooCommerce test orders](https://woocommerce.com/document/managing-orders/testing-orders/)
- [HPOS migration checklist for large stores](https://developer.woocommerce.com/docs/features/orders/high-performance-order-storage/guide-large-store/)
- [PHP-FPM status metrics](https://www.php.net/manual/en/fpm.status.php)
- [Redis key eviction](https://redis.io/docs/latest/develop/reference/eviction/)
- [Grafana k6 thresholds](https://grafana.com/docs/k6/latest/using-k6/thresholds/)

## Contributing

Found something missing or outdated? Open an issue or a pull request. Please link to official documentation or a reproducible test for every new item.

## License

This checklist is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it, also commercially, as long as you give appropriate credit with a link to [IMADO](https://imado.co/) and this repository.

## About IMADO

[IMADO](https://imado.co/) is a WordPress and WooCommerce development team based in Poland, working with stores, brands and agencies for 10+ years across 350+ projects and 60+ agencies and brands. This checklist is maintained by the IMADO team.

- [WooCommerce development](https://imado.co/services/woocommerce-development)
- [WordPress speed optimization](https://imado.co/wordpress-speed-optimization)
- [Plugin load optimization (conditional plugin loading)](https://imado.co/services/wordpress-plugin-load-optimization)
- [WooCommerce maintenance](https://imado.co/services/maintenance-woocommerce)
- [Emergency WordPress support](https://imado.co/emergency-wordpress-support)
