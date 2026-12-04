---
title: AEM Content AI Crawler
description: Information for website owners about the Adobe AEM Content AI acquisition crawler.
---

# AEM Content AI Crawler

The AEM Content AI acquisition crawler collects web content that Adobe customers have configured for use with Adobe AEM Content AI. The collected content is used to support customer-specific content indexing, discovery, and search experiences.

This page explains how the crawler identifies itself, how website owners can control access, and how to contact Adobe about crawler traffic.

## Crawler identity

The crawler is operated by Adobe as part of AEM Content AI.

| Property | Value |
| --- | --- |
| Crawler name | AEM Content AI Crawler |
| Operator | Adobe |
| Contact | [content-ai-team@adobe.com](mailto:content-ai-team@adobe.com) |

> The crawler's stable User-Agent token is being standardized across the Content AI crawling paths. The final User-Agent string will be published here when that rollout is complete. Website owners should not depend on a partial or generic User-Agent value for allowlisting.

## Why the crawler visits a website

Content AI typically crawls a website or other supported source after an Adobe customer configures that source for acquisition. The crawler may:

* Read a configured website entry point.
* Discover pages from links and sitemaps.
* Fetch publicly available HTML pages and supported documents.
* Retrieve dynamically rendered pages when the configured acquisition mode requires a browser.
* Refresh previously acquired content when a customer requests an update.

The crawler does not bypass website access controls. A customer configuration does not override the website owner's robots rules, WAF policy, authentication requirements, or other access restrictions.

## Crawling policies

The crawler applies crawl-policy controls to website and redirect requests.

### robots.txt

The crawler evaluates `Allow` and `Disallow` directives in `robots.txt` before fetching website content. Rules are evaluated for the host being requested.

If you do not want AEM Content AI to retrieve a portion of your site, configure an exclusion in your site's `robots.txt`. The final crawler-specific User-Agent token will be documented here; until then, contact the AEM Content AI team for help with an identity-specific policy.

### Crawl-delay

When `Crawl-delay` is present for the matching robots rule, the crawler uses that delay to pace requests to the host. Crawler pacing is adjusted for worker replica count to reduce bursts as processing scales.

### Rate-limit responses

When a website returns HTTP `429` or `503` with a valid `Retry-After` header, the crawler applies a host-local cooldown and bounded retries. Traffic to other hosts is not affected by that cooldown.

### Redirects

Redirect destinations are evaluated as separate requests. The crawler applies the destination host's robots policy, pacing, cooldown, and credential-forwarding rules before requesting it. Authentication headers and customer-specific secrets are not forwarded to an unrelated origin.

## How to verify a request

Verification material will be published only after it is confirmed against the production crawler infrastructure.

| Verification method | Current status |
| --- | --- |
| Stable crawler User-Agent | Standardization is in progress. The final value is not yet published. |
| Published egress IP addresses | Not yet published. An IP allowlist must not be inferred from current cloud or hosting ranges. |
| Web Bot Auth | Request-signing support has been implemented, but public verification material must be confirmed and published before site owners rely on it. |
| Forward-confirmed reverse DNS | Not yet published. |

Do not approve crawler traffic based solely on a copied User-Agent string. When verification endpoints or confirmed IP ranges become available, this page will provide the canonical references.

## How to allow or block the crawler

### Allow access

If AEM Content AI should be able to acquire content from your website:

* Confirm that the configured Content AI source URL is correct.
* Permit the required paths in `robots.txt`.
* Allow the crawler through any WAF or bot-management rules that apply to the requested source.
* If the website requires authentication, configure only the required credentials in AEM Content AI through an authorized customer workflow.
* Contact [content-ai-team@adobe.com](mailto:content-ai-team@adobe.com) if you need help distinguishing expected crawler traffic from other automated traffic.

Allowing or recognizing the crawler does not require bypassing security controls that your organization needs. Apply the narrowest rules required for the agreed source paths.

### Block or restrict access

Website owners remain in control of their sites. If you do not want the crawler to access some or all of your site:

* Add an appropriate `Disallow` directive to `robots.txt`.
* Use a `Crawl-delay` directive when you want requests to be paced more conservatively.
* Configure your WAF or bot-management policy to deny or rate-limit the approved Content AI source.
* Contact Adobe if expected crawler traffic continues to request paths excluded by your published policy.

Changes to `robots.txt` may take time to be observed because the crawler caches policy data. Include the affected domain, path, timestamp, and representative request details when reporting a policy issue.

## Troubleshooting

When contacting Adobe, include:

* The affected domain and requested URL.
* The relevant time range and timezone.
* Access-log entries showing the crawler request.
* The response status and WAF or bot-management rule that matched, if available.
* The applicable `robots.txt` rule.
* Whether access should be allowed, restricted, or blocked.

Do not include authentication credentials, private keys, cookies, tokens, or sensitive customer data in the request.

## Contact

For questions about AEM Content AI crawler behavior, allowlisting, verification, or crawl-policy issues, contact [content-ai-team@adobe.com](mailto:content-ai-team@adobe.com).
