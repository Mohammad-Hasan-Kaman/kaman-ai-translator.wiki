# Troubleshooting

- **Mouse cursor looks wrong** (for example a text cursor where an arrow should be): close the app completely and open it again. If it keeps happening, report it in an issue with your Windows version and what you clicked just before it changed — do not include your API key or screenshots showing it.
- **"Model is busy" message:** the provider is overloaded. Wait a little and try again, or pick another model in Settings. The Gemini fallback-model option is on by default, so the app tries the fallback chain automatically and reports it.
- **Quota error:** translation stops on purpose to protect your quota. Check your provider account, then resume — finished pages are kept.
- **Connection test fails:** check the base URL, key and model in Settings, then run **Test connection** again. The test normally sends a single request, shows which model actually answered and reports plain errors, never raw server text.
- **Provider unreachable:** no separate VPN is needed — leave the connection mode on Automatic so the app can open its secure route when the provider is filtered or sanctioned in your region; the badge shows the real route. If your provider is reachable directly, you never need this feature.
- **Slow pages:** maximum-quality mode adds a targeted review pass only for sections the checks flag; fast mode usually uses one request per section. A busy or small model can also produce weaker output; always review important translations.
- **Scanned pages:** image reading needs a vision-capable model.
