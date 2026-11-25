# byok-security-checklist

A security threat model for "Bring Your Own Key" (BYOK) products. Lists the attack vectors, the mitigations, and what you can and cannot honestly tell users.

## What this is

If you ship a product where users paste an API key (Anthropic, OpenAI, Google, anything), this is the list of things that can go wrong and what to do about them. Companion to the implementations in [byok-patterns](https://github.com/0xelitesystem/byok-patterns).

## Files

- [`THREAT-MODEL.md`](THREAT-MODEL.md), the full threat model with mitigations
- [`USER-FACING-COPY.md`](USER-FACING-COPY.md), honest paragraphs you can put on your "is this safe?" page

## Why this exists

The BYOK pattern looks simple. The user pastes their key, your code calls the LLM API, the user pays the LLM provider directly. No secrets stored on your server.

The pattern is more nuanced than that. Where exactly is the key during the request? What XSS surface does your page have? If you have a third-party analytics script, has the user consented to that script having access to the key? If you have a Service Worker, what happens to the key in there? When the user clicks "Save my key for later," where does it actually go?

Most BYOK products handle these questions by ignoring them. This checklist is for the products that don't want to.

## More

Part of a catalog of single-file browser tools and plain-language references, all MIT licensed and dependency-free: [0xelitesystem.github.io](https://0xelitesystem.github.io/). Built by [elitesystem.ai](https://elitesystem.ai).

## License

MIT for the documentation.

## Related

- [byok-patterns](https://github.com/0xelitesystem/byok-patterns), three deeply-built BYOK reference implementations
- [single-file-saas-template](https://github.com/0xelitesystem/single-file-saas-template), ship a SaaS in one HTML file
- [csp-header-visual-builder](https://github.com/0xelitesystem/csp-header-visual-builder), build CSP headers visually
