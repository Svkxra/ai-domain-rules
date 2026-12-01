# AI service domain rules

Separate domain-only routing lists for ChatGPT/OpenAI, Claude/Anthropic, and OpenRouter. No credentials, subscription URLs, proxies, or routing policies are included.

Use the `.list` files as Shadowrocket `RULE-SET` inputs or as Mihomo rule providers with `behavior: classical` and `format: text`. Assign each set to your preferred policy in your own config. A domain suffix covers the named domain and its subdomains.

These are deliberately narrow lists. Shared CAPTCHA, payment, package registry and CDN services are out of scope, as are direct-IP traffic (e.g. some voice connections) and third-party model gateways. These lists are not exhaustive firewall allowlists.

Sources: [OpenAI network recommendations](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps), [Anthropic network requirements](https://code.claude.com/docs/en/network-config#network-access-requirements), [OpenRouter developer platform](https://openrouter.ai/developers), [Mihomo rule-provider documentation](https://wiki.metacubex.one/en/config/rule-providers/).
