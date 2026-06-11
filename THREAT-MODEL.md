# BYOK Threat Model

What can go wrong when your product asks users to paste their LLM API key. Each item: the threat, the impact, mitigations you can apply.

## Threat 1: XSS in your own code

**What**: any third-party script that runs on the page where the key lives can read the key out of memory or out of the input field.

**Impact**: complete key compromise. The attacker can drain the user's API budget.

**Mitigations**:
- Audit every third-party script you load. Be specific: list them, get the latest version of each, decide if it's worth the risk.
- Use a strict Content-Security-Policy that disallows `unsafe-inline` and `unsafe-eval`.
- Use Subresource Integrity (SRI) hashes for any CDN-loaded scripts.
- Don't put analytics, chat widgets, or session replay tools on the same page as the key entry. Move them to other pages or remove them entirely.
- Don't echo the key back into the DOM after the user pastes it (some products show a masked input but keep the real value as a property, that's fine; what's NOT fine is rendering the value back as text anywhere).

**What you can honestly tell users**: "Your key is held in memory in your browser tab. We do not store it on a server. We do everything we can to minimize XSS risk on the page."

**What you should NOT tell users**: "Your key is completely secure." It's not. XSS is real.

## Threat 2: localStorage / sessionStorage

**What**: storing the key in browser storage for "convenience" exposes it to any XSS that ever happens on the same origin, including ones that happen later from a different page or sub-path.

**Impact**: persistent key compromise. An XSS that happens once exfiltrates a key that was pasted weeks earlier.

**Mitigations**:
- Don't use localStorage or sessionStorage for the key. Hold it in a JavaScript variable for the session only.
- If users want persistence, accept that you cannot offer it safely from a pure browser context. Offer a server-side option with proper auth, or accept that users will paste their key once per session.

**What you can honestly tell users**: "We do not write your key to localStorage, sessionStorage, cookies, or any other persistent browser storage. Closing this tab discards the key."

## Threat 3: URL parameters

**What**: keys passed in URL query strings end up in browser history, server logs, referer headers, and analytics platforms.

**Impact**: keys leak to multiple unintended destinations.

**Mitigations**:
- Never accept keys via URL parameters. Form submission only.
- Never put keys in URLs you make. Use POST request bodies.

**What you can honestly tell users**: "Your key is never placed in a URL by our code. It is only sent in the body of HTTPS POST requests to the LLM provider."

## Threat 4: Server-side proxy without auth

**What**: if your BYOK product has a server-side component that proxies requests, and that proxy doesn't require auth, anyone can submit any key to it. If the proxy logs requests, those logs leak keys.

**Impact**: key theft via your own infrastructure.

**Mitigations**:
- If you proxy: redact the key field from all logs (yours, your hosting provider's, your CDN's).
- If you proxy: rate-limit by hashed-key to prevent abuse.
- If you proxy: ensure HTTPS is enforced end-to-end.
- Better: don't proxy. Have the browser call the LLM API directly.

**What you can honestly tell users**: if direct: "Your browser calls the LLM API directly. Our server never sees your key." If proxied: "Our server forwards your request to the LLM API. We do not log the key. Logs are retained for [N] days for debugging and are accessible only to [the developer]."

## Threat 5: Browser extension exfiltration

**What**: malicious browser extensions can read DOM contents, including the key after the user pastes it.

**Impact**: key compromise via extension.

**Mitigations**:
- This one is largely outside your control. The user has installed the extension.
- You can mitigate by submitting the form fast (so the value doesn't sit in a visible input for long) and clearing the input field after submission.
- Use a password-type input (`<input type="password">`) so password managers and extensions that filter to password fields are appropriately suspicious.

**What you can honestly tell users**: "Your browser extensions can read what you type into web pages, including API keys. Be careful which extensions you install."

## Threat 6: Phishing for the key

**What**: an attacker creates a fake "your tool" page that looks like yours and asks for keys. Users paste keys into the wrong page.

**Impact**: keys go to the attacker.

**Mitigations**:
- Use a memorable, predictable domain.
- Link to your product from your other public properties (GitHub, Twitter, blog) so users have multiple ways to verify they're at the right place.
- HTTPS with a valid certificate.

**What you can honestly tell users**: "Always check the URL before pasting your key. Our domain is [yourdomain.com]."

## Threat 7: Key visible in screenshots / screenshares

**What**: user pastes key, takes a screenshot, posts it to support without redacting.

**Impact**: key leaks via support tickets, social media, screen recordings.

**Mitigations**:
- Use `<input type="password">` so the value is masked by default.
- After validation, hide the input entirely. Show "Your key is set" rather than the masked value.
- In console output, never log the key.
- In error messages, never include the key.

**What you can honestly tell users**: "We mask your key in the input field. We never include it in error messages or screenshots."

## Threat 8: Key disclosed in network DevTools

**What**: when the browser sends a request to the LLM provider, the key is in the request headers. If a user posts a screenshot of their DevTools Network tab to debug something, the key shows up.

**Impact**: key leaks via debugging screenshots.

**Mitigations**:
- This is inherent to BYOK. The key has to go to the LLM provider somehow.
- Document this for users: tell them not to share DevTools screenshots without redacting the `x-api-key` header.

**What you can honestly tell users**: "Your key appears in the request headers when we call the LLM provider, as required by the provider's API. If you take a screenshot of your browser's DevTools Network tab to debug something, redact the `x-api-key` header before sharing."

## Threat 9: Service worker exposure

**What**: if your site uses a Service Worker, that worker has access to fetch requests including the key headers.

**Impact**: key visible to a worker that may persist across sessions.

**Mitigations**:
- Audit any Service Worker code for what it does with intercepted requests.
- Don't let third-party Service Workers run on your origin.
- If you use a Service Worker, scope it tightly and don't read request bodies/headers you don't need.

**What you can honestly tell users**: "We do not use a Service Worker on our key-entry pages." (If you do use one, document what it does.)

## Threat 10: Key sent to wrong destination

**What**: a code bug or a malicious code change sends the key to a destination other than the intended LLM provider.

**Impact**: key exfiltration via your own code.

**Mitigations**:
- Audit every `fetch()` and `XMLHttpRequest` in your codebase. Every one. Confirm each goes to a known, intended destination.
- Use a strict CSP `connect-src` directive that lists only the LLM provider's domain (e.g. `connect-src 'self' https://api.anthropic.com`).
- For open-source projects: pin dependencies, audit on update, watch for typosquats.

**What you can honestly tell users**: "Your key is sent only to [api.anthropic.com / etc.]. You can verify this in your browser's DevTools Network tab."

## Threat 11: User pastes key in support ticket

**What**: user has a problem, opens a support ticket, includes their key "in case you need it."

**Impact**: key leaks via your support inbox.

**Mitigations**:
- In your support email auto-response: "Never share your API key. We do not need it to help you."
- In your support form: client-side scan the message for `sk-ant-` patterns and warn before submission.
- If a key shows up in your inbox: tell the user to revoke it immediately, then redact from your records.

## Threat 12: Compromised maintainer

**What**: you (the maintainer) get compromised. An attacker pushes code to your repo that exfiltrates keys.

**Impact**: every user's key is at risk until the bad code is rolled back.

**Mitigations**:
- 2FA on GitHub and your hosting provider.
- Branch protection rules on your main branch.
- Do not auto-deploy from main. Deploy is a manual action you (or a CI job you trust) take.
- If you have a compromise, revoke deploy credentials, roll back, and post a public notice.

## Summary

BYOK is safer than "we hold the key for you" *if* you do the work. If you don't do the work, BYOK is just a different kind of insecure. The README of any BYOK product should accurately describe what protections you have applied; users decide based on that.

This is not exhaustive. Every product has its own quirks. Threat-model your specific implementation.
