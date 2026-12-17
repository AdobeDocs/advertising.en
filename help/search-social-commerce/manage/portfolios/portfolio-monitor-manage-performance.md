---
title: Monitoring and managing portfolio performance
description: Learn how to monitor actual and predicted portfolio performance, adjust strategies, and identify growth opportunities.
feature: Search Portfolios, Search Optimization
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
---
# Monitoring and managing portfolio performance

After you launch a portfolio, continue to monitor actual and predicted performance, analyze trends, and adjust its settings as needed. Depending on the service level agreement, the Adobe Account Team, agency team, or advertiser performs these tasks.

The available optimization controls depend on the portfolio type and campaign bid strategies. For feature applicability, see "[About portfolios](portfolio-about.md)." For execution times, see "[Automated bid cycles for portfolios](portfolio-automated-bid-cycles.md)."

## Monitor performance issues {#monitor-issues}

Review custom alerts daily for current or potential issues with accounts, campaigns, and portfolios. When an alert is triggered, specified recipients receive an email notice, and the alert appears in the [!UICONTROL Triggered Alerts] view of the [!UICONTROL Custom Alerts] panel.

Configure alerts for conditions relevant to your goals, such as high cost without conversions or active campaigns without spend. Allow for normal reporting and attribution delays when choosing the evaluation period. An alert identifies a condition, not its cause. See "[Manage custom alerts](/help/search-social-commerce/common-tasks/alerts-manage.md)."

## Monitor actual performance {#monitor-actual}

Review portfolio performance daily, using seven-day average trends for spend and ROI to evaluate alignment with short- and long-term goals. Include all conversion metrics in the portfolio's objective when configuring reports.

### Portfolio performance

* Use the [!UICONTROL Portfolios] view to compare portfolios and drill down into their ad networks, accounts, campaigns, and child entities. Use portfolio groups to view combined performance. See "[About portfolios](portfolio-about.md)" and "[Manage portfolio groups](portfolio-group-manage.md)."

* Review portfolio details for actual and predicted metrics, model accuracy, and target versus actual spend. See "[View portfolio performance details](portfolio-details.md)."

* Run a configurable "[[!UICONTROL Portfolio Report]](/help/search-social-commerce/reports/management/basic-advanced/portfolio-report.md)" to compare results over time and include the conversion metrics in the objective.

### Keyword performance

For portfolios with CPC campaigns, review impressions, clicks, CPC, RPC, and conversions to identify positive and negative trends:

* Drill down to keywords from portfolio details, or filter the [!UICONTROL Keywords] view to the applicable campaigns or ad groups.

* Run a "[[!UICONTROL Keyword Report]](/help/search-social-commerce/reports/management/basic-advanced/keyword-report.md)" for a portfolio or campaign, including all conversion metrics in the objective.

Review your top five or ten keywords each week for changes in market trends. To focus a report on top performers, sort by the metric most important to your objective and limit the rows. For example, sorting by orders in descending order and limiting the report to 100 rows shows the 100 keywords with the most orders.

### Ad performance

Review performance in the [!UICONTROL Ads] view for the relevant accounts, campaigns, or ad groups. Run an "[[!UICONTROL Ad Variation Report]](/help/search-social-commerce/reports/management/basic-advanced/ad-variation-report.md)" to compare ads, including all conversion metrics in the objective.

### Geographical performance

Use the "[[!UICONTROL Geo Distribution Report]](/help/search-social-commerce/reports/management/basic-advanced/geo-distribution-report.md)" to evaluate the estimated geographical distribution of paid clicks and available conversion data for campaigns in selected portfolios or accounts. Include all conversion metrics in the objective. Use this information to evaluate geographical targeting opportunities.

## Monitor predicted performance {#monitor-predicted}

Review predicted performance at least weekly and adjust settings when forecasts or actual results indicate a problem or opportunity. Access to simulations and reports depends on your permissions.

### Simulations

Portfolio simulations estimate the traffic and objective value expected at the current spend target and at lower and higher targets. Review weekly simulations at least once a week, and use custom simulations to evaluate changes to spending strategies and other settings before applying them.

See "[About simulations](/help/search-social-commerce/plan/simulations/simulation-about.md)" and "[Run and download simulations from the [!UICONTROL Portfolios] view](portfolio-create-simulation.md)."

### Model accuracy {#model-accuracy}

Compare actual results with forecasts over at least the last seven days to account for day-of-the-week trends:

| Forecast | Acceptable seven-day deviation | Corresponding actual-to-forecast range |
| --- | --- | --- |
| Cost | 10% | Actual spend is 90%-110% of forecasted spend. |
| Revenue | 15% | Actual revenue is 85%-115% of forecasted revenue. |

Investigate larger deviations. Review the portfolio's model accuracy trends and underlying bid unit forecasts and history in "[View portfolio performance details](portfolio-details.md)." The advertiser-level "[[!UICONTROL Forecast Accuracy Report]](/help/search-social-commerce/reports/management/model-accuracy/forecast-accuracy-report.md)" lets you compare daily forecast accuracy across portfolios.

### Budget distribution across portfolios

For optimized and active portfolios with the same objective and currency, use the [!UICONTROL Spend Planner] to evaluate the budget distribution. See "[Using the [!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md)."

## Adjust portfolio strategies {#adjust-strategies}

Use actual and predicted performance, changing business goals, and market conditions to decide which settings need adjustment. For instructions, see "[Edit a portfolio](portfolio-edit.md)."

### Adjust the budget using simulations {#adjust-budget}

Before changing key portfolio settings, use simulations to estimate the effect on conversions and other performance measures. If market conditions have changed since the data used in the simulation, compare actual results with simulated results and account for the difference when planning.

* *Long-term planning:* Combine current simulations with several years of historical portfolio, keyword, and ad data to identify traffic trends and seasonality in clicks, CPC, and conversion rates. Incorporate future business initiatives and market growth into yearly projections. Revise the projections quarterly and use them to guide monthly budget allocations.

* *Short-term planning:* Review within-month and within-week trends. When demand or conversion rates vary by day, use a supported spending strategy that allocates higher budgets to stronger periods. For example, demand for short-term loans may peak in the middle and at the end of a month, while travel demand may vary by day of the week.

Adjust the portfolio's spending strategy or target when the current allocation no longer supports its goals.

### Adjust the objective {#adjust-objective}

Analyze the sales funnel to determine whether the conversion metric weights still reflect their relative value to the business. For objectives with multiple conversion metrics, ask the Adobe Account Team to help calculate appropriate weights using regression analysis.

Add or remove metrics when business priorities change. Pre-conversion metrics can help identify the value of profitable tail terms; share available pre-conversion data with the Adobe Account Team for analysis. When applicable, adjust the objective's click value to change the weight of clicks relative to conversions.

See "[Edit an objective](/help/search-social-commerce/goals/objectives/objective-edit.md)." To assign a different objective to the portfolio, see "[Edit a portfolio](portfolio-edit.md)."

### Adjust modeling parameters {#adjust-modeling}

For background on learning, half-lives, and date exclusions, see "[About portfolios](portfolio-about.md#forecasting-models)." For configuration details, use the Optimization Guide available from within Search, Social, & Commerce.

#### Learning and zero impression exposure

If the portfolio type and campaign bid strategies support learning and zero impression exposure, consider adjusting these settings in the following situations:

* You add new bid units.

* Cost or revenue model coverage is low for CPC or eCPC bid units.

* Individual bid units have low bids and no cost models.

Reduce the learning budget when untested bid units consume too much spend without producing conversions. Compare actual and predicted costs for tail terms with fewer than one click per day to determine whether learning is diverting budget from established performers.

#### Cost and revenue model half-lives

A shorter half-life makes a model respond faster to recent changes but can make performance more erratic. A longer half-life retains more historical information.

Consider reducing the cost model half-life when:

* Competition, market trends, seasonality, or ad network algorithms change.

* The portfolio budget changes significantly or frequently, or campaigns repeatedly hit their budget caps.

* Ads, landing pages, or pricing change, including during promotions.

* Abnormal search activity occurs.

Consider reducing the revenue model half-life when ads, landing pages, pricing, competition, or market trends change. Avoid making it so short that useful conversion information for tail terms is lost.

Consider increasing the revenue model half-life when conversion data is delayed or temporarily missing because of feed or parsing issues. Investigate and resolve the underlying data issues as well.

#### Exclude atypical or missing data

Consider excluding dates from cost or revenue forecasts when:

* Clicks, impressions, or revenue are atypical during a temporary event and shouldn't affect future optimization.

* Click or revenue feed data has been missing for more than 24 hours.

A single atypical day may have little effect when the corresponding model half-life is long. Evaluate the impact before excluding it.

## Identify growth opportunities {#growth-opportunities}

### Expand or prune the bid unit set {#bid-unit-set}

In addition to changes driven by product offerings and natural growth, review whether the portfolio's bid units support its goals.

#### Add bid units or change match types

Consider expanding the bid unit set when:

* A search term matched to an existing broad match keyword produces multiple conversions per week. Consider adding it as a keyword. Use the "[[!UICONTROL AdWords Search Query Report]](/help/search-social-commerce/reports/management/specialty/adwords-search-query-report.md)" or "[[!UICONTROL Bing Ads Search Query Report]](/help/search-social-commerce/reports/management/specialty/bing-ads-search-query-report.md)" to identify search terms, and evaluate conversion data where available.

* Broader or phrase matching could provide relevant additional traffic for an exact match keyword.

* A successful search bid unit exists on one ad network but not another. Use a "[[!UICONTROL Keyword Report]](/help/search-social-commerce/reports/management/basic-advanced/keyword-report.md)" to compare coverage across networks.

* The portfolio can't spend its budget because it has too few bid units or existing bid units have already reached their available traffic potential.

* High-performing bid units were paused or deleted without a business reason. Obtain the advertiser's approval before reactivating them.

>[!NOTE]
>
>* Adding or reactivating bid units can make performance volatile while data is gathered. The system typically adjusts within one to three weeks.
>* In [!DNL Google Ads] and [!DNL Microsoft Advertising] campaigns, changing a keyword's match type deletes the existing keyword and creates a new one.
>* For legacy keyword-level optimization, consider enabling learning and zero impression exposure after adding bid units or changing match types so the new bid units can be tested.

For instructions, see "[Manage keywords](/help/search-social-commerce/manage/keywords/keyword-manage.md)."

#### Add negative keywords

Consider negative keywords for search terms that generate paid traffic but don't lead to conversions. Add a term as a negative only when you're confident it won't produce valuable conversions. If it produces a small number of conversions, consider retaining that traffic with an exact match keyword instead.

#### Remove bid units

Review bid units with high bids but no impressions for removal, unless they support a deliberate brand strategy. Before removing low-performing keywords, check whether they assist conversions for other bid units using the "[[!UICONTROL Keyword Assist Report]](/help/search-social-commerce/reports/management/assist/keyword-assist-report.md)."

### Adjust the brand strategy {#brand-strategy}

Periodically review paid search conversion paths to determine whether brand terms warrant greater exposure. The "[[!UICONTROL Keyword Assist Report]](/help/search-social-commerce/reports/management/assist/keyword-assist-report.md)" shows keyword and placement patterns and their contribution to conversions. Conversion paths can span marketing channels and portfolios.

Use the patterns as evidence for further evaluation, not proof that increasing a bid will cause more conversions:

| Conversion path | Consideration |
| --- | --- |
| Brand keyword followed by non-brand keyword, such as "Acme Shoes" followed by "leather shoes" | The brand term may assist later conversions and warrant greater exposure, even without direct conversion credit. |
| Brand keyword followed by another brand keyword | The pattern alone doesn't indicate a need for additional exposure. |
| Non-brand keyword followed by brand keyword | Users are responding initially to non-brand terms; the pattern alone doesn't indicate a need to raise brand bids. |

For eligible bid units in optimized legacy keyword-level portfolios, constraints can support a brand exposure strategy. They override the optimizer's bidding decisions, so assess their effect on portfolio performance. See "[Manage constraints](/help/search-social-commerce/goals/constraints-manage.md)."

### Adjust geographical targeting {#geographical-targeting}

Use the "[[!UICONTROL Geo Distribution Report]](/help/search-social-commerce/reports/management/basic-advanced/geo-distribution-report.md)" to identify regions with stronger conversion performance. For example, if a campaign converts substantially better in California, consider more focused targeting for that region.

Update geographical targets using the campaign settings and, where supported, ad group settings. Applicable ad group settings override campaign settings. See "[Manage campaigns](/help/search-social-commerce/manage/campaigns/campaign-manage.md)."

>[!CAUTION]
>
>Sudden market changes can make other regions profitable. Evaluate trends before excluding regions, and combine geographical targeting with locally relevant keywords and ads.

### Adjust site targeting {#site-targeting}

Use the "[[!UICONTROL Domain Referral Report]](/help/search-social-commerce/reports/management/basic-advanced/domain-referral-report.md)" to evaluate referring domains and available conversion data. If an ad network's partner sites or specific websites consistently generate traffic without conversions, consider excluding them using the applicable campaign or ad group controls.

Use caution when excluding sites because content and market conditions can change their value quickly. For the available settings, see "[Manage campaigns](/help/search-social-commerce/manage/campaigns/campaign-manage.md)."

>[!MORELIKETHIS]
>
>* [About portfolios](portfolio-about.md)
>* [Overview of launching and managing portfolios](portfolio-launch-manage.md)
>* [Edit a portfolio](portfolio-edit.md)
>* [View portfolio performance details](portfolio-details.md)
>* [Run and download simulations from the [!UICONTROL Portfolios] view](portfolio-create-simulation.md)
>* [Manage custom alerts](/help/search-social-commerce/common-tasks/alerts-manage.md)
