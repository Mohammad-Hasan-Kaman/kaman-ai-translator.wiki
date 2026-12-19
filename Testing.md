# Testing

Version 3.6.18 was tested end to end with a full 169-page EPUB book in maximum-quality mode, across the OpenAI-compatible and Anthropic-compatible gateways and the direct and secure connection paths. A Gemini key was valid but its account quota was exhausted, so that run verified the quota-stop behaviour instead of a full translation.

_Current version: 3.6.18. This page replaces the older wiki text, which described an earlier release._


Maximum-quality mode reviews only the sections the deterministic checks flag. EPUB pages are read from the rendered text with the native text layer as fallback, and scanned pages need a vision-capable model. The connection test normally sends a single request, and the Gemini fallback is on by default. No separate VPN is needed.
