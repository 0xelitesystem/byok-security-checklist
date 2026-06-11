# User-Facing Security Copy

Honest paragraphs you can put on your "Is this safe?" or "How do you handle my API key?" page. Replace `{{ PLACEHOLDER }}` markers with your specifics.

## Short version (footer or sidebar)

> Your {{ PROVIDER }} API key is held in memory in your browser tab only. It is never sent to our servers, never written to localStorage or cookies, and is discarded when you close this tab.

## Medium version (FAQ entry)

> **How do you handle my {{ PROVIDER }} API key?**
>
> Your key is held in a JavaScript variable in your browser tab for the duration of your session. It is sent only to {{ PROVIDER }} (`{{ PROVIDER_DOMAIN }}`) over HTTPS, in the headers of API requests. We do not write it to localStorage, sessionStorage, cookies, or any URL. We do not log it on a server (we have no server logs because the request goes from your browser directly to {{ PROVIDER }}).
>
> Closing this tab discards the key. Refreshing the page discards the key.

## Long version (security page)

> **Where your API key lives**
>
> When you paste your {{ PROVIDER }} API key, it is stored in a JavaScript variable inside your browser tab. It is not written to:
>
> - localStorage or sessionStorage
> - cookies
> - URL parameters
> - our server (we do not have one for this purpose)
> - any third-party service
>
> The key is used only to call {{ PROVIDER }}'s API directly from your browser. You can verify this by opening your browser's DevTools, switching to the Network tab, and watching the requests. The only requests that include the `x-api-key` header go to `{{ PROVIDER_DOMAIN }}`.
>
> **What persists across sessions**
>
> Nothing. Closing the tab or refreshing the page discards the key. You will need to paste it again next time.
>
> We make this trade for security. Persisting the key would mean writing it somewhere on your device that an XSS attack could later steal it from. Forcing re-entry per session is a small inconvenience that significantly reduces the attack surface.
>
> **What we cannot protect against**
>
> Honest list:
>
> - **Browser extensions** can read what you type into web pages. If you have a malicious extension installed, it can read your key.
> - **Network sniffing on a compromised network** is mitigated by HTTPS but the certificate authority chain matters. Use a trusted network.
> - **Phishing**. If someone clones our page and you paste your key into the clone, your key goes to them. Always check the URL: ours is `{{ YOUR_DOMAIN }}`.
> - **Screen sharing or screenshots**. We mask the input field but if you share your screen, anything you type is visible.
>
> **If your key is compromised**
>
> Revoke it immediately at {{ PROVIDER_CONSOLE_URL }} and generate a new one. {{ PROVIDER }} should not be liable for charges made to a revoked key from that point forward.
>
> **Why we don't offer a "remember my key" option**
>
> Because remembering means storing, and storing in a browser context exposes the key to XSS that may happen later. We've decided the convenience is not worth the risk. If you need persistence, run the tool offline (download the source and run locally) or set up a server-side proxy with proper authentication.

## Things you should NOT say

These are common but misleading or wrong. Avoid:

- **"Your key is encrypted in your browser."**
  Misleading. There's no useful encryption when the key has to be in plaintext to make API calls. Either you don't store it (good) or you store it in plaintext (current "encryption" of localStorage is just obfuscation).

- **"Your key is 100% secure."**
  Not true. Nothing is 100% secure. Be specific about what you protect against and what you don't.

- **"We use military-grade encryption."**
  Marketing fluff. Don't.

- **"We never see your key."**
  True if direct browser-to-LLM. Misleading if you proxy. Be specific.

- **"Industry-leading security practices."**
  Vague. Describe what you actually do.

## What good security copy reads like

- Specific (lists what you do and don't do)
- Verifiable (user can confirm with DevTools)
- Honest about limits (lists what you cannot protect against)
- Free of vendor-pitch language

If your security copy could be on any product's page, it's not specific enough.
