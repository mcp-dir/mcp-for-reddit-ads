---
name: mcp-for-reddit-ads
description: Manage the user's own Reddit ad accounts (Reddit Ads API v3): performance reports for any period (reddit_ads_get_report), accounts/campaigns/ad groups/ads (reddit_ads_list_*, reddit_ads_get_account), pause/activate (reddit_ads_update_status) and budgets (reddit_ads_update_budget). Writes need the user's explicit confirmation: show the preview (old vs new) and apply only after they agree. Amounts are in the account currency. Remote server at https://api.mcp.ai/p_reddit_ads.
---

# MCP for Reddit ads — REST API skill

Você tem acesso à **MCP for Reddit ads** REST API na MCP.AI.

> Gerencie as suas contas de anúncio do Reddit pelo Claude, ChatGPT, Cursor ou pelo seu agente pela Ads API oficial do Reddit, entrando com o login do próprio Reddit (sem senha na mcp.ai). O agente lê campanhas, grupos e anúncios (com motivo de recusa), traz impressões, alcance, cliques, gasto, CTR, CPC e CPM de qualquer período, pausa ou ativa e muda orçamento. Toda mudança mostra uma prévia e só roda depois da sua confirmação. Um login libera todas as contas de anúncio do seu business. Hospedado: uma URL, nada para instalar.

## Base URL

```
https://api.mcp.ai/api/reddit_ads
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/reddit_ads/get/account \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/reddit_ads/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (8)

#### `reddit_ads_get_account`

Dados da conta: moeda, fuso, aprovação e janelas de atribuição. _(POST /api/reddit_ads/get/account)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Which connected Reddit ad account (id or name) when there is more than one. See reddit_ads_list_accounts. |

#### `reddit_ads_get_report`

Relatório por conta, campanha, grupo ou anúncio: impressões, alcance, cliques, gasto, CTR, CPC e CPM, por período. _(POST /api/reddit_ads/get/report)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `level` | string | Não | account, campaign (default), ad_group or ad. (account, campaign, ad_group, ad) |
| `start_date` | string | Não | YYYY-MM-DD. Default: 7 days ago. |
| `end_date` | string | Não | YYYY-MM-DD, inclusive. Default: yesterday. |
| `by_day` | boolean | Não |  |
| `fields` | string[] | Não | Override metrics, e.g. ["IMPRESSIONS","CLICKS","SPEND","REDDIT_LEADS","VIDEO_STARTED"]. |
| `campaign_ids` | string[] | Não |  |
| `ad_group_ids` | string[] | Não |  |
| `ad_ids` | string[] | Não |  |
| `page_size` | integer | Não | Items per page (default 100). |
| `page_token` | string | Não | next_page_token from the previous call. |
| `account` | string | Não | Which connected Reddit ad account (id or name) when there is more than one. See reddit_ads_list_accounts. |

#### `reddit_ads_list_accounts`

Contas de anúncio do Reddit conectadas (id, nome, moeda). _(POST /api/reddit_ads/list/accounts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Which connected Reddit ad account (id or name) when there is more than one. See reddit_ads_list_accounts. |

#### `reddit_ads_list_ad_groups`

Grupos de anúncios com orçamento, lance, período e segmentação. _(POST /api/reddit_ads/list/ad/groups)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `campaign_id` | string | Não | Only ad groups of this campaign. |
| `ad_group_ids` | string[] | Não |  |
| `page_size` | integer | Não | Items per page (default 100). |
| `page_token` | string | Não | next_page_token from the previous call. |
| `account` | string | Não | Which connected Reddit ad account (id or name) when there is more than one. See reddit_ads_list_accounts. |

#### `reddit_ads_list_ads`

Anúncios com status, motivo de recusa, post e link. _(POST /api/reddit_ads/list/ads)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `campaign_id` | string | Não |  |
| `ad_group_id` | string | Não |  |
| `status` | string | Não | Effective status filter, e.g. ACTIVE, PAUSED, REJECTED, PENDING_APPROVAL. |
| `page_size` | integer | Não | Items per page (default 100). |
| `page_token` | string | Não | next_page_token from the previous call. |
| `account` | string | Não | Which connected Reddit ad account (id or name) when there is more than one. See reddit_ads_list_accounts. |
| `campaign_ids` | string[] | Não | Bulk mode: multiple values for campaign_id |
| `ad_group_ids` | string[] | Não | Bulk mode: multiple values for ad_group_id |

#### `reddit_ads_list_campaigns`

Campanhas com objetivo, status, orçamento e lance. _(POST /api/reddit_ads/list/campaigns)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `campaign_ids` | string[] | Não | Only these campaigns. |
| `page_size` | integer | Não | Items per page (default 100). |
| `page_token` | string | Não | next_page_token from the previous call. |
| `account` | string | Não | Which connected Reddit ad account (id or name) when there is more than one. See reddit_ads_list_accounts. |

#### `reddit_ads_update_budget`

Muda o orçamento de campanhas ou grupos, mostrando o valor antigo e o novo e esperando a sua confirmação. _(POST /api/reddit_ads/update/budget)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `level` | string | Sim |  (campaign, ad_group) |
| `items` | object[] | Sim |  |
| `account` | string | Não | Which connected Reddit ad account (id or name) when there is more than one. See reddit_ads_list_accounts. |

#### `reddit_ads_update_status`

Ativa ou pausa campanhas, grupos ou anúncios, depois que você confirma. _(POST /api/reddit_ads/update/status)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `level` | string | Sim |  (campaign, ad_group, ad) |
| `ids` | string[] | Sim |  |
| `status` | string | Sim | ACTIVE = turn on (spends budget); PAUSED = pause. (ACTIVE, PAUSED) |
| `account` | string | Não | Which connected Reddit ad account (id or name) when there is more than one. See reddit_ads_list_accounts. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_reddit_ads` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
