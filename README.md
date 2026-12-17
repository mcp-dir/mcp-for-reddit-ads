# MCP for Reddit ads (Reddit Ads API)

### Your Reddit ad accounts inside Claude, ChatGPT and AI agents, with preview and confirm on every change

> ⚠️ Independent connector by MCP.AI, not affiliated with, sponsored or endorsed by Reddit. Reddit is a trademark of Reddit, Inc., named only to identify the ad platform.

Manage your own Reddit ad accounts from Claude, ChatGPT, Cursor or your own agent through Reddit's official Ads API, signing in with Reddit (no password on mcp.ai). Your agent reads campaigns, ad groups and ads (with rejection reasons), reports impressions, reach, clicks, spend, CTR, CPC and CPM for any period, pauses or turns things on and changes budgets. Every change shows a preview and runs only after you confirm. One sign-in covers every ad account in your business. Hosted: one URL, nothing to install.

- 📊 **Reports**: impressions, reach, clicks, spend, CTR, CPC and CPM (plus leads and video on request), by account, campaign, ad group or ad, for any period
- 🧭 **Account structure**: campaigns, ad groups and ads with budget, bid, schedule, targeting and status
- 🔎 **Rejections**: which ads were rejected, and why
- ⏯️ **Pause/activate**: campaigns, ad groups or ads, with preview and confirm
- 💰 **Budgets**: campaigns or ad groups, in the account currency, with current vs new before you confirm
- 🏢 **Many ad accounts**: one Reddit sign-in covers every account in your business (agencies)
- 🌐 **Mirrored REST API** for your backend, on top of MCP

[Versão em português](README.pt.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `MCP for Reddit ads` and **URL** `https://api.mcp.ai/p_reddit_ads`.

### Cursor

[➕ Install MCP for Reddit ads in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=reddit_ads&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9yZWRkaXRfYWRzIn0=)

### VS Code (Copilot Chat)

[➕ Install MCP for Reddit ads in VS Code](vscode:mcp/install?name=reddit_ads&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_reddit_ads%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_reddit_ads
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
How much did I spend on Reddit Ads in the last 7 days, by campaign, with clicks and CPC?
Which Reddit ads were rejected and why?
Pause the Reddit campaign with the highest CPC this week
```

---

## 8 tools available

| Tool | Description |
|---|---|
| `reddit_ads_list_accounts` | List the Reddit ad accounts connected to this MCP: id, name, currency and business. |
| `reddit_ads_get_account` | Details of a connected Reddit ad account: name, currency, time zone, approval status and attribution windows. |
| `reddit_ads_list_campaigns` | List campaigns of the ad account: id, name, objective, configured and effective status, budget (goal_value/spend_cap in the account currency), bid and schedule. |
| `reddit_ads_list_ad_groups` | List ad groups of the ad account: id, name, campaign, status, budget (goal_type/goal_value in the account currency), bid, schedule and targeting. |
| `reddit_ads_list_ads` | List ads of the ad account: id, name, ad group, campaign, status, rejection reason, post, click URL and preview URL. |
| `reddit_ads_get_report` | Performance report for the ad account by account, campaign, ad group or ad: impressions, reach, clicks, spend, CTR, CPC and eCPM by default (money already in the account currency). |
| `reddit_ads_update_status` | Turn campaigns, ad groups or ads ON (ACTIVE, starts spending) or OFF (PAUSED). |
| `reddit_ads_update_budget` | Change the budget of campaigns (only with campaign budget optimization) or ad groups, in the ad account currency (daily or lifetime, whichever goal type the item already has). |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Billed per connected account. See [docs/precos.md](docs/precos.md) (PT-BR).

---

## Privacy & data protection

- **Sub-processors**: the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is this a Reddit product?**
No. It's an independent MCP.AI connector that uses Reddit's official advertising API, with Reddit's own sign-in. Reddit is a trademark of Reddit, Inc., named only to identify the platform, with no affiliation, sponsorship or endorsement.

**Does it create campaigns or ads?**
No. It reads campaigns, ad groups, ads and reports, pauses or turns them on and changes budgets. Creating campaigns and ads stays in Reddit Ads Manager.

**How much does it cost?**
Free for 10 calls or 24 hours. Then US$5.90 per connected ad account per month (R$ 29,90 in Brazil). Your ad spend is still billed by Reddit.

**Can the AI change my budget on its own?**
No. Before pausing, turning on or changing a budget, the agent shows what will change (old and new amount) and only applies it with your confirmation.

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.


---

## Support

- 📧 [reddit_ads@mcp.ai](mailto:reddit_ads@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/mcp-for-reddit-ads/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_reddit_ads` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
