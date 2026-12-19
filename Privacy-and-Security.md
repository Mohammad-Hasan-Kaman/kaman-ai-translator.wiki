# Privacy and security

- No account system, no author server, no telemetry. Your book text goes only to the AI provider you configured.
- API keys stay on your PC, encrypted with Windows DPAPI, and are sent only to your configured provider.
- The app never sees or stores your Google or Anthropic password. Sign-in happens on the provider's official page; see [Providers and your API key](Providers-and-Your-API-Key.md).
- Remote network paths enforce TLS 1.2 or newer with certificate and hostname verification. A local server at plain `http://localhost` stays plain HTTP on your own machine, as those servers expect.
- Download the installer only from this repository's releases page; each release publishes exactly one asset, the Windows installer. It is not code-signed, so Windows SmartScreen may warn.
- Whole-book translation uses many requests. Watch your provider quota and balance; maximum-quality mode adds a targeted review pass only for sections the checks flag. The app stops on quota errors instead of retrying and shows the live request count. Claude is a paid API, and the app shows a rough cost estimate before a long translation.
- Only translate books you have the right to translate, and follow your provider's terms of service and region rules.

## The built-in secure connection

**No separate VPN is needed.** This is a book-translation app, not a VPN. It does not route your whole computer, your browser, or any other program anywhere. The optional secure connection carries only this app's own traffic: requests to the provider you configured, the "Get key" page window, short connection/route checks, and the manual core update when you run it — for example where a provider is filtered or sanctioned. Your own connection is tried first, and local servers stay direct by default; the optional localhost tunnel setting is only for 9Router. You can turn the secure connection fully off in Settings, or set it to Automatic, Always secure, or Always direct. Bundled Aether and Psiphon are unmodified and keep their own licenses; see the [README](https://github.com/Mohammad-Hasan-Kaman/kaman-ai-translator#readme) and [SECURITY.md](https://github.com/Mohammad-Hasan-Kaman/kaman-ai-translator/blob/main/SECURITY.md).
