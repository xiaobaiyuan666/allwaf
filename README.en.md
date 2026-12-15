<div align="center">

<img src="./docs/cover.svg" width="100%" alt="ALLWAF Personal Edition · Self-hosted CDN and Web Application Firewall">

# ALLWAF Personal Edition

Speed up and protect your websites on servers you control.

[Project site (中文)](https://xiaobaiyuan666.github.io/allwaf/) · [Features](#features) · [Compare editions](#compare-editions) · [Releases](https://github.com/xiaobaiyuan666/allwaf/releases) · [Feedback](https://github.com/xiaobaiyuan666/allwaf/issues) · [简体中文](./README.md)

</div>

> **Preparing for open source**  
> We plan to keep the Personal Edition free. This repository is a preview. Source code, installation packages and license terms have yet to be published. The beta license on our website is for the Commercial Edition.

## Features

Run a blog, an image gallery and an API under one control plane. Give each site its own cache policy, certificates and access rules. The control plane manages configuration, while edge nodes serve requests. Both run on your servers.

Here is what we plan to include in the Personal Edition.

| Task | What you can do |
| --- | --- |
| Serve images and downloads | Cache by path, purge a URL or directory after an update, and check cache hits |
| Enable HTTPS | Import certificates or automate issuance and renewal, and check the connection to your origin |
| Protect sign-in pages and APIs | Set WAF rules, rate limits and browser challenges. Review blocked requests and resolve false positives |
| Manage multiple sites and nodes | Group nodes, configure DNS routing, check availability and set up failover |
| Investigate traffic changes | Review request logs, origin responses and bandwidth usage, and receive node alerts |

[How the control plane and edge nodes work together (Chinese) →](https://allwaf.com/how)

## Compare editions

Both editions share the same CDN and WAF core. Personal Edition is for managing your own websites. Commercial Edition adds the tools to provision and bill services for customers.

| Capability | Personal · planned | Commercial |
| --- | :---: | :---: |
| Edge nodes, caching, HTTPS, WAF and rate limiting | ✓ | ✓ |
| Multiple websites, DNS routing, logs and alerts | ✓ | ✓ |
| Separate customer accounts, subaccounts and resource isolation | — | ✓ |
| Service plans, quotas and expiration dates | — | ✓ |
| Usage billing, payments, renewals and refunds | — | ✓ |
| Hosting platform integrations, resellers and branded portals | — | ✓ |

For your own sites, start with Personal Edition. If customers need to sign in, view their usage, purge their own cache and renew their plans, explore Commercial Edition.

[Commercial features](https://allwaf.com/business) · [Licensing and pricing](https://allwaf.com/license) · [ALLWAF website](https://allwaf.com/) (Chinese)

## Releases and feedback

We will publish the source and installation instructions here when the Personal Edition is ready. Follow [Releases](https://github.com/xiaobaiyuan666/allwaf/releases) for updates.

What are you planning to host? Tell us about your deployment in [Issues](https://github.com/xiaobaiyuan666/allwaf/issues/new). Please use example domains and omit origin addresses, credentials, private keys and unredacted logs.
