---
title: AEM Content AI Crawler
description: Information for website owners about the Adobe AEM Content AI crawler.
---

# AEM Content AI Crawler

Adobe Content AI helps customers ingest, structure, index, and retrieve content for search and AI-powered experiences. AEM Content AI Crawler fetches the web content that a customer has configured for this process so Adobe can keep the customer's Content AI source current.

The crawler respects site access controls. Verified identity does not override `robots.txt`, authentication, WAF rules, or other restrictions set by the website owner.

## Recognizing the crawler

The crawler's `robots.txt` token is `AdobeAEMContentAI`.

Direct HTTP requests use:

```text
AdobeAEMContentAI/1.0 (+https://developer.adobe.com/aem-content-ai/bot/)
```

For pages that require a browser, the same crawler token is included in the Chromium User-Agent:

```text
Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36 AdobeAEMContentAI/1.0 (+https://developer.adobe.com/aem-content-ai/bot/)
```

> The standardized User-Agent is being rolled out across Content AI acquisition paths. The examples above show the target identity format; an observed User-Agent can be verified with Web Bot Auth once signing is enabled for that request.

## Web Bot Auth

Crawler requests may be signed using HTTP Message Signatures and Web Bot Auth. Signed requests use the `Signature-Agent` value:

```text
https://content-ai-crawler.adobe.io
```

Verify the signature against the public key directory:

[https://content-ai-crawler.adobe.io/.well-known/http-message-signatures-directory](https://content-ai-crawler.adobe.io/.well-known/http-message-signatures-directory)

The directory contains public verification keys only. A User-Agent value by itself can be copied and should not be treated as proof of origin.

## Allowing or blocking the crawler

To block the crawler from the entire host, add this to the host's `robots.txt`:

```text
User-agent: AdobeAEMContentAI
Disallow: /
```

To exclude only part of a site, use a path-specific `Disallow` rule. You can also use `Crawl-delay` in the same group to request slower crawling.

The crawler follows the matching `AdobeAEMContentAI` group. If no specific group exists, it follows the `*` group.

Allow or block rules still need to be reflected in your WAF or bot-management policy where applicable. A verified bot identity provides recognition, but it does not guarantee access to a website.

## How we crawl

The crawler uses configured entry pages, discovered links, sitemaps, and redirect targets. It checks website crawl policies, paces requests to a host, and observes `429` and `503` `Retry-After` responses with bounded retries. A configurable browser path is available for pages that require JavaScript rendering.

Credentials configured for a customer source are limited to that source and are not forwarded to unrelated redirect origins.

## Contact

For allowlisting, verification, or unexpected crawler traffic, contact [content-ai-team@adobe.com](mailto:content-ai-team@adobe.com). Include the affected domain, timestamps, and relevant access-log entries. Do not send credentials, cookies, tokens, or other sensitive data.
