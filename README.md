# WordPress Page Caching: What 1 Million Websites Reveal

Summary tables from the WPThin study, published 23 December 2026.

**Read the study: https://wpthin.com/studies/wordpress-page-caching/**

We checked 1,010,136 WordPress home pages, on sites with a detected cache plugin, between 12 and 21 December 2026. These are the figures printed in the study, and nothing more.

## 1. Overall result

| Result | Home pages | Share |
|---|---|---|
| Cached | 888,246 | 87.9% |
| Uncached | 88,324 | 8.7% |
| Inconclusive | 33,566 | 3.3% |
| All tested | 1,010,136 |  |

File: [`1-overall-result.csv`](1-overall-result.csv)

## 2. Cache plugins

| Detected plugin | Sites checked | Share of all sites | Cached home page |
|---|---|---|---|
| LiteSpeed Cache | 470,754 | 46.6% | 97% |
| WP-Optimize | 30,185 | 3.0% | 90% |
| WP Rocket | 239,547 | 23.7% | 88% |
| FlyingPress | 3,294 | 0.3% | 85% |
| WP Super Cache | 113,835 | 11.3% | 84% |
| WP Fastest Cache | 47,588 | 4.7% | 83% |
| W3 Total Cache | 102,584 | 10.2% | 53% |
| Other plugins | 2,349 | 0.2% | not published |

File: [`2-cache-plugins.csv`](2-cache-plugins.csv)

## 3. Hosting networks

| Hosting network | Sites tested | Share of sample | Cached home page | Most common detected plugin |
|---|---|---|---|---|
| Hostinger | 225,592 | 22.3% | 96.8% | LiteSpeed Cache |
| OVH | 45,171 | 4.5% | 88.7% | WP Rocket |
| Hetzner | 40,239 | 4.0% | 87.0% | LiteSpeed Cache |
| IONOS | 22,521 | 2.2% | 87.3% | WP Rocket |
| Oracle | 17,100 | 1.7% | 65.2% | WP Rocket |
| Namecheap | 16,006 | 1.6% | 87.7% | LiteSpeed Cache |
| Amazon | 11,151 | 1.1% | 78.8% | WP Rocket |
| Combell | 10,142 | 1.0% | 67.6% | WP Rocket |
| DigitalOcean | 9,701 | 1.0% | 87.3% | WP Rocket |
| O2switch | 9,570 | 0.9% | 87.9% | WP Rocket |

File: [`3-hosting-networks.csv`](3-hosting-networks.csv)

## 4. Response times (TTFB)

| Group | Cached (median) | Uncached (median) |
|---|---|---|
| All sites | 62 ms | 680 ms |
| WooCommerce stores | 59 ms | 1,150 ms |

File: [`4-response-times-ttfb.csv`](4-response-times-ttfb.csv)

## 5. WooCommerce

| Group | Cached home page |
|---|---|
| WooCommerce stores | 91% |
| Other WordPress sites | 87% |

File: [`5-woocommerce.csv`](5-woocommerce.csv)

## 6. One or more cache plugins

| Cache plugins detected | Cached home page |
|---|---|
| One | 88% |
| Two or more | 80% |

File: [`6-one-or-more-cache-plugins.csv`](6-one-or-more-cache-plugins.csv)

## Before you quote these figures

- Read each table on its own. The groups overlap (one site can be in several tables), so figures from different tables cannot be combined or subtracted.
- The study shows what we observed. It is not a ranking of plugins or hosts, and it does not show what caused a result.
- A cached page may have come from the host or another cache, not the plugin.
- Percentages are rounded and may not add up to 100.
- The method and the limits are in the [study](https://wpthin.com/studies/wordpress-page-caching/).

## Credits

Site list: [HTTP Archive](https://httparchive.org/). Hosting networks: this product includes GeoLite2 data created by MaxMind, available from https://www.maxmind.com.

When you use these figures, please credit [WPThin](https://wpthin.com/) and link to the study. Questions: speed@wpthin.com
