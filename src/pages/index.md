---
title: AEM Content AI Crawler
description: Information for website owners about the Adobe AEM Content AI crawler.
---

# AEM Content AI Crawler

The AEM Content AI acquisition crawler collects web content that Adobe customers have configured for use with Adobe AEM Content AI. The collected content supports customer-specific content indexing, discovery, and search experiences.

## How Content AI uses your site

Customers configure the public websites and paths they want Content AI to ingest. Adobe Content AI makes that content available to the customer's search experiences, agents, and other AI-powered applications.

The crawler reads the configured entry points, follows allowed links and sitemaps, and refreshes the content when the customer requests an update. A customer configuration does not override the website owner's access policy.

## Recognizing the crawler

Use the `AdobeAEMContentAI` token in `robots.txt` rules. The crawler's User-Agent contains that same token:

`AdobeAEMContentAI/1.0 (+https://developer.adobe.com/aem-content-ai/bot/)`

When a browser is required, the Chromium version and platform prefix can vary while the `AdobeAEMContentAI/1.0` token and this page URL remain part of the User-Agent.

For reliable verification, use Web Bot Auth rather than relying only on the User-Agent, which can be copied.

### Verifying requests with Web Bot Auth

The crawler signs its fetch and navigation requests using HTTP Message Signatures and Web Bot Auth. The `Signature-Agent` value is:

`https://content-ai-crawler.adobe.io`

Verify each signature with the keys in [Adobe's public Web Bot Auth key directory](https://content-ai-crawler.adobe.io/.well-known/http-message-signatures-directory).

The directory contains public verification keys only. It never contains private signing keys.

## Blocking or limiting the crawler

To block the crawler from an entire host, add this rule to the host's `robots.txt`:

```text
User-agent: AdobeAEMContentAI
Disallow: /
```

To exclude only part of a site and limit its crawl rate, use a path-specific rule:

```text
User-agent: AdobeAEMContentAI
Disallow: /private/
Crawl-delay: 5
```

The crawler follows the matching `AdobeAEMContentAI` group. If that group is not present, it follows the `*` group.

When the next acquisition run detects an updated `Disallow` rule, the affected URL is no longer requested and its previously ingested content is removed from the Content AI index.

WAF and bot-management products can have separate rules. If you use one, make sure its allow or deny policy matches the access you want. Recognition through Web Bot Auth or User-Agent does not override a website owner's policy.

## How we crawl

The crawler starts from URLs configured by an Adobe customer and can discover additional content from page links and sitemaps. It can use either direct HTTP requests or a browser-based path when a page requires JavaScript rendering.

Before requesting a URL, the crawler checks the applicable host's `robots.txt` policy. Redirect destinations are handled as separate requests and checked again before they are fetched. Customer-specific credentials and other sensitive headers are not forwarded to an unrelated redirect origin.

Requests to the same host are paced using `Crawl-delay` when it is present. If a site responds with `429` or `503` and a valid `Retry-After` header, the crawler waits for the requested cooldown and uses bounded retries instead of continuing immediately. Other hosts are handled independently.

If a site blocks access or repeatedly challenges requests, the crawler respects the resulting response rather than bypassing the control. Website owners can restrict or stop acquisition through `robots.txt`, WAF policy, authentication, or contact with the AEM Content AI team.

## Contact

For allowlisting, verification, or unexpected crawler traffic, contact [content-ai-team@adobe.com](mailto:content-ai-team@adobe.com). Include the affected domain, timestamps, requested URLs, and relevant access-log entries. Do not send credentials, cookies, tokens, or other sensitive data.
