# Ferramentas

MCP for Reddit ads expõe 8 ferramentas.

### 1. `reddit_ads_list_accounts`
**Input**: `account` (opcional)

List the Reddit ad accounts connected to this MCP: id, name, currency and business.

### 2. `reddit_ads_get_account`
**Input**: `account` (opcional)

Details of a connected Reddit ad account: name, currency, time zone, approval status and attribution windows.

### 3. `reddit_ads_list_campaigns`
**Input**: `campaign_ids` (opcional), `page_size` (opcional), `page_token` (opcional), `account` (opcional)

List campaigns of the ad account: id, name, objective, configured and effective status, budget (goal_value/spend_cap in the account currency), bid and schedule.

### 4. `reddit_ads_list_ad_groups`
**Input**: `campaign_id` (opcional), `ad_group_ids` (opcional), `page_size` (opcional), `page_token` (opcional), `account` (opcional)

List ad groups of the ad account: id, name, campaign, status, budget (goal_type/goal_value in the account currency), bid, schedule and targeting.

### 5. `reddit_ads_list_ads`
**Input**: `campaign_id` (opcional), `ad_group_id` (opcional), `status` (opcional), `page_size` (opcional), `page_token` (opcional), `account` (opcional), `campaign_ids` (opcional), `ad_group_ids` (opcional)

List ads of the ad account: id, name, ad group, campaign, status, rejection reason, post, click URL and preview URL.

### 6. `reddit_ads_get_report`
**Input**: `level` (opcional), `start_date` (opcional), `end_date` (opcional), `by_day` (opcional), `fields` (opcional), `campaign_ids` (opcional), `ad_group_ids` (opcional), `ad_ids` (opcional), `page_size` (opcional), `page_token` (opcional), `account` (opcional)

Performance report for the ad account by account, campaign, ad group or ad: impressions, reach, clicks, spend, CTR, CPC and eCPM by default (money already in the account currency).

### 7. `reddit_ads_update_status`
**Input**: `level`, `ids`, `status`, `account` (opcional)

Turn campaigns, ad groups or ads ON (ACTIVE, starts spending) or OFF (PAUSED).

### 8. `reddit_ads_update_budget`
**Input**: `level`, `items`, `account` (opcional)

Change the budget of campaigns (only with campaign budget optimization) or ad groups, in the ad account currency (daily or lifetime, whichever goal type the item already has).

## Prompts de exemplo

```
Quanto gastei no Reddit Ads nos últimos 7 dias, por campanha, com cliques e CPC?
Quais anúncios do Reddit foram recusados e por quê?
Pause a campanha do Reddit com o maior CPC desta semana
```
