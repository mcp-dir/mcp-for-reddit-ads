# MCP for Reddit ads

### As suas contas de anúncio do Reddit dentro do Claude, ChatGPT e agentes de IA, com prévia e confirmação em toda mudança

> ⚠️ Conector independente da MCP.AI, sem afiliação, patrocínio nem endosso do Reddit. Reddit é marca de Reddit, Inc., citada só para identificar a plataforma de anúncios.

Gerencie as suas contas de anúncio do Reddit pelo Claude, ChatGPT, Cursor ou pelo seu agente pela Ads API oficial do Reddit, entrando com o login do próprio Reddit (sem senha na mcp.ai). O agente lê campanhas, grupos e anúncios (com motivo de recusa), traz impressões, alcance, cliques, gasto, CTR, CPC e CPM de qualquer período, pausa ou ativa e muda orçamento. Toda mudança mostra uma prévia e só roda depois da sua confirmação. Um login libera todas as contas de anúncio do seu business. Hospedado: uma URL, nada para instalar.

- 📊 **Relatórios**: impressões, alcance, cliques, gasto, CTR, CPC e CPM (e leads e vídeo quando pedir), por conta, campanha, grupo ou anúncio, em qualquer período
- 🧭 **Estrutura da conta**: campanhas, grupos e anúncios com orçamento, lance, agenda, segmentação e status
- 🔎 **Recusas**: quais anúncios foram recusados e por quê
- ⏯️ **Pausar/ativar**: campanhas, grupos ou anúncios, com prévia e confirmação
- 💰 **Orçamento**: campanhas ou grupos, na moeda da conta, com atual × novo antes de confirmar
- 🏢 **Várias contas**: um login do Reddit libera todas as contas do seu business (agências)
- 🌐 **API REST espelhada** para o seu backend, além do MCP

[English version](README.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `MCP for Reddit ads` e **URL** `https://api.mcp.ai/p_reddit_ads`.

### Cursor

[➕ Instalar MCP for Reddit ads no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=reddit_ads&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9yZWRkaXRfYWRzIn0=)

### VS Code (Copilot Chat)

[➕ Instalar MCP for Reddit ads no VS Code](vscode:mcp/install?name=reddit_ads&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_reddit_ads%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_reddit_ads
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Quanto gastei no Reddit Ads nos últimos 7 dias, por campanha, com cliques e CPC?
Quais anúncios do Reddit foram recusados e por quê?
Pause a campanha do Reddit com o maior CPC desta semana
```

---

## 8 ferramentas disponíveis

| Tool | Descrição |
|---|---|
| `reddit_ads_list_accounts` | List the Reddit ad accounts connected to this MCP: id, name, currency and business. |
| `reddit_ads_get_account` | Details of a connected Reddit ad account: name, currency, time zone, approval status and attribution windows. |
| `reddit_ads_list_campaigns` | List campaigns of the ad account: id, name, objective, configured and effective status, budget (goal_value/spend_cap in the account currency), bid and schedule. |
| `reddit_ads_list_ad_groups` | List ad groups of the ad account: id, name, campaign, status, budget (goal_type/goal_value in the account currency), bid, schedule and targeting. |
| `reddit_ads_list_ads` | List ads of the ad account: id, name, ad group, campaign, status, rejection reason, post, click URL and preview URL. |
| `reddit_ads_get_report` | Performance report for the ad account by account, campaign, ad group or ad: impressions, reach, clicks, spend, CTR, CPC and eCPM by default (money already in the account currency). |
| `reddit_ads_update_status` | Turn campaigns, ad groups or ads ON (ACTIVE, starts spending) or OFF (PAUSED). |
| `reddit_ads_update_budget` | Change the budget of campaigns (only with campaign budget optimization) or ad groups, in the ad account currency (daily or lifetime, whichever goal type the item already has). |

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Cobrança por conexão ativa. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Sub-processadores**: o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**É um produto do Reddit?**
Não. É um conector independente da MCP.AI que usa a API oficial de anúncios do Reddit, com o login do próprio Reddit. Reddit é marca de Reddit, Inc., citada só para identificar a plataforma, sem afiliação, patrocínio nem endosso.

**Cria campanhas ou anúncios?**
Não. Lê campanhas, grupos, anúncios e relatórios, pausa ou ativa e muda orçamento. Criar campanha e anúncio continua no Ads Manager do Reddit.

**Quanto custa?**
Grátis por 10 chamadas ou 24 horas. Depois, R$ 29,90 por conta de anúncio conectada por mês (US$ 5,90 fora do Brasil). O gasto com anúncios continua sendo cobrado pelo Reddit.

**A IA pode mexer no meu orçamento sozinha?**
Não. Antes de pausar, ativar ou mudar orçamento, o agente mostra o que vai mudar (valor antigo e novo) e só aplica com a sua confirmação.

**O servidor é open source?**
O servidor é proprietário (hospedado). Este repositório é o wrapper público com manifestos, docs e skills, tudo MIT.


---

## Suporte

- 📧 [reddit_ads@mcp.ai](mailto:reddit_ads@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/mcp-for-reddit-ads/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_reddit_ads` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
