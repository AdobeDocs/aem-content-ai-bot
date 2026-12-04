---
title: AEM Content AI Crawler
description: Information for website owners about the Adobe AEM Content AI crawler.
---

<Superhero slots="heading, text" />

# AEM Content AI Crawler

The AEM Content AI acquisition crawler collects web content that Adobe customers have configured for use with Adobe AEM Content AI. The collected content supports customer-specific content indexing, discovery, and search experiences.

## How Content AI uses your site

Customers configure the public websites and paths they want Adobe Content AI to acquire. The crawler reads the configured entry points, follows allowed links and sitemaps, and refreshes content when requested by the customer.

The resulting content is processed and indexed for the customer's Content AI use. A customer configuration does not override the website owner's access policy.

## Recognizing the crawler

The crawler's product token in `robots.txt` is:

```text
AdobeAEMContentAI
```

Every direct HTTP request is intended to identify itself with the following User-Agent:

```text
AdobeAEMContentAI/1.0 (+https://developer.adobe.com/aem-content-ai/bot/)
```

When the crawler needs a browser to render a page, the browser's Chromium User-Agent prefix can vary. The `AdobeAEMContentAI/1.0` token and link to this page are retained in that User-Agent.

<InlineAlert slots="text" variant="info" />

The standardized User-Agent is being rolled out across Content AI acquisition paths. A User-Agent can be copied, so use Web Bot Auth when a signed request is available.

### Verifying requests with Web Bot Auth

Crawler requests can be signed using HTTP Message Signatures and Web Bot Auth. Signed requests carry the following `Signature-Agent` value:

```text
https://content-ai-crawler.adobe.io
```

Verify the signature against Adobe's public key directory:

[https://content-ai-crawler.adobe.io/.well-known/http-message-signatures-directory](https://content-ai-crawler.adobe.io/.well-known/http-message-signatures-directory)

The directory contains public verification keys only. It never contains private signing keys.

## Blocking or limiting the crawler

To block the crawler from an entire host, add this rule to the host's `robots.txt`:

```text
User-agent: AdobeAEMContentAI
Disallow: /
```

To exclude only part of a site, use a path-specific `Disallow` rule. To slow crawling, add a `Crawl-delay` value to the same group.

The crawler follows the matching `AdobeAEMContentAI` group. If that group is not present, it follows the `*` group.

WAF and bot-management products can have separate rules. If you use one, make sure its allow or deny policy matches the access you want. Recognition through Web Bot Auth or User-Agent does not override a website owner's policy.

## How we crawl

The crawler starts from URLs configured by an Adobe customer and can discover additional content from page links and sitemaps. It can use either direct HTTP requests or a browser-based path when a page requires JavaScript rendering.

Before requesting a URL, the crawler checks the applicable host's `robots.txt` policy. Redirect destinations are handled as separate requests and checked again before they are fetched. Customer-specific credentials and other sensitive headers are not forwarded to an unrelated redirect origin.

Requests to the same host are paced using `Crawl-delay` when it is present. If a site responds with `429` or `503` and a valid `Retry-After` header, the crawler waits for the requested cooldown and uses bounded retries instead of continuing immediately. Other hosts are handled independently.

If a site blocks access or repeatedly challenges requests, the crawler respects the resulting response rather than bypassing the control. Website owners can restrict or stop acquisition through `robots.txt`, WAF policy, authentication, or contact with the AEM Content AI team.

## Contact

For allowlisting, verification, or unexpected crawler traffic, contact [content-ai-team@adobe.com](mailto:content-ai-team@adobe.com). Include the affected domain, timestamps, requested URLs, and relevant access-log entries. Do not send credentials, cookies, tokens, or other sensitive data.
