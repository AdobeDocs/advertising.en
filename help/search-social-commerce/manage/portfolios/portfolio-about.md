---
title: (New UI) About portfolios
description: Learn how portfolios use objectives, forecasting models, and spend management to optimize campaign performance.
feature: Search Portfolios, Search Optimization
exl-id: 8d023c22-a1dd-4608-8c72-0a61f055e7e5
TQID: 'https://experienceleague.adobe.com/w-NpuD1q3atytkO8AL-ekUWzwhX3NHH-byW9ZIY7WdU'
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: ebef6e6f-6552-40b6-b842-0c5256698a4e
    internal-label: Predictive modeling
---
# (New UI) About portfolios

*Beta feature*

A portfolio is a set of ad campaigns or ad sets, including their associated keywords and ads, that Search, Social, & Commerce manages collectively to achieve a single business objective. All campaigns in a portfolio use the same currency.

Some user roles can create and configure portfolios. Depending on the portfolio type, the portfolio settings may include the portfolio objective, the assigned campaigns, the spending strategy, any portfolio-level bidding constraints, and the modeling and optimization parameters. When you are ready for Search, Social, & Commerce to begin optimization for a portfolio, change the status to "optimized."

You can optionally group portfolios into [portfolio groups](portfolio-group-manage.md) so that you can view composite data for the entire group.

For an overview of setup and ongoing management, see "[Overview of launching and managing portfolios](portfolio-launch-manage.md)." For guidance on evaluating results and adjusting your strategies, see "[Monitoring and managing portfolio performance](portfolio-monitor-manage-performance.md)."

## How portfolios work {#how-portfolios-work}

### The portfolio theory approach {#portfolio-theory}

Like an investment portfolio, an advertising portfolio combines assets with different performance characteristics. Portfolio theory uses mathematical models to maximize the overall return by weighing the risk and return of each asset. Search, Social, & Commerce applies this approach using AI-driven models to evaluate the combination of bids, budgets, and bid strategy targets across campaigns and their bid units.

Unlike rule-based approaches that evaluate individual [bid units](/help/search-social-commerce/glossary.md#a-b) independently, a portfolio approach considers how each bid unit affects the performance of the entire portfolio.

Because campaigns and bid units may spend different amounts or achieve different returns, an individual bid unit doesn't have to meet the portfolio's target on its own. For example, one keyword may have a higher cost per transaction than the portfolio target if its contribution, together with the other bid units, helps the portfolio achieve a higher overall return while meeting the portfolio-wide target.

### Portfolio objectives {#portfolio-objectives}

The objective specifies the conversion metrics to track and optimize and their relative weights. Search, Social, & Commerce uses these metrics to build click and revenue models and evaluates performance using the total weighted conversions, called the portfolio's *objective value*.

For example, an online magazine might value basic online subscriptions at 20 USD, premium online subscriptions at 40 USD, and print subscriptions at 30 USD. Weights of 1, 2, and 1.5, respectively, represent those relative values.

The objective and the spending strategy work together: the objective defines what to maximize, and the spending strategy defines the budget or performance target, such as a monthly budget or target ROI. The campaign bid strategy determines which objective types and weights are supported. You can use the same objective for multiple portfolios, each with its own spending strategy.

For more information, see "[About objectives](/help/search-social-commerce/goals/objectives/objective-about.md)."

### Tying clicks to conversions {#clicks-to-conversions}

Search, Social, & Commerce uses click and conversion data to model performance and optimize portfolio bids, campaign budgets, and bid strategy targets, as applicable to the portfolio type and campaign bid strategies. Accurate tracking and complete conversion data are essential to these models.

For tracking options, see "[About tracking for Search, Social, & Commerce](/help/search-social-commerce/tracking/tracking-about.md)." For conversion and attribution data supplied through integrations, see "[Overview of [!DNL Analytics for Advertising]](/help/integrations/analytics/overview.md)" and "[Overview of the integration between Adobe Advertising and [!DNL Adobe Customer Journey Analytics]](/help/integrations/customer-journey-analytics/overview.md)."

## Optimization levels and bid-strategy support {#optimization-by-bid-strategy}

The optimization level determines how Search, Social, & Commerce manages the portfolio. The campaign or ad group bid strategy determines which actions Search, Social, & Commerce and the ad network perform.

### Optimization levels {#portfolio-types}

* *Campaign-level optimization:* Search, Social, & Commerce optimizes campaign budgets and supported cost per acquisition (CPA) or return on ad spend (ROAS) targets at the campaign level, as well as bids for CPC campaigns.

* *Ad group-level optimization:* Search, Social, & Commerce optimizes supported CPA or ROAS targets at the ad group level. Campaign budgets are still managed at the campaign level, and bids can be optimized for CPC campaigns.

* *Keyword-level optimization:* Search, Social, & Commerce optimizes keyword-level bids and campaign budgets. This is the legacy optimization level.

Campaign- and ad group-level optimization combine Search, Social, & Commerce models with the ad networks' bidding technologies. For smart bidding campaigns, the ad network controls auction-time bids using signals such as the search term, language, and operating system.

Campaign- or ad group-level optimization is recommended even when the portfolio contains only CPC campaigns. For configuration details and considerations when changing the optimization level, see "[Portfolio settings](portfolio-settings.md)."

### When to consider campaign- or ad group-level optimization {#when-to-use}

Consider these optimization levels when:

* A portfolio's performance has plateaued or declined.

* You want to test smart bidding using familiar Search, Social, & Commerce controls.

* You want to use smart bidding with third-party automation and oversight.

* The account contains many broad match keywords.

### Support by bid strategy {#bid-strategy-support}

The following table lists the supported actions for each campaign or ad group bid strategy. The bid unit column identifies the supported optimization level by ad network. Portfolios with campaign- and ad group-level optimization can also optimize keyword bids for CPC campaigns, so the portfolio's optimization level and an individual campaign's bid unit aren't necessarily the same.

For campaigns with manual CPC bidding, Search, Social, & Commerce can optimize bids directly. For campaigns with automated bidding, the ad network controls final bids, while Search, Social, & Commerce can optimize supported campaign budgets and bid strategy targets.

>[!NOTE]
>
>"Smart bidding" and "automated bidding" often are used interchangeably, but they're not the same thing. Smart bidding refers only to [!DNL Google Ads] and [!DNL Microsoft Advertising] automated bidding strategies that use auction-time bidding, which means that the ad network optimizes for conversions or conversion values at the time of each auction.

<!-- Add "Frequency of Bidding (or other actions, like adjusting campaign budget or bid adjustment values?) -->

| Bid Strategy | Smart Bidding? | Keyword-/Product Group-Level Bid? | Support Level | Objective Type | Bid Unit | What Does Adobe Set? | What Does the Ad Network Set? |
|---|---|---|---|---|---|---|---|
| Manual CPC ([!DNL Google Ads]-only option) | &mdash; | Yes | Create, Edit, Optimize | Single or multi-property objective with any weight value | Keyword + Match Type + Campaign | Keyword bid, campaign budget, bid adjustment values | n/a |
| ECPC (Enhanced CPC) | Yes | Yes | Create, Edit, Optimize | Single or multi-property objective with any weight value | Keyword + Match Type + Campaign | Keyword bid, campaign budget | Adjusts bids in real time |
| Maximize Clicks[^1] | &mdash; | &mdash; | Create, Edit, Optimize | None; optimizes towards clicks only | Campaign | Campaign budget | Adjusts bid in real time to maximize clicks within the budget |
| Maximize Conversions<br>(with or without TCPA) | Yes | &mdash; | Create, Edit, Optimize | Single-property objective using a weight of 1 | Campaign or ad group ([!DNL Google Ads])<br>Campaign only ([!DNL Microsoft Advertising]) | Campaign budget, Target CPA when set<br>TCPA can be a standalone bid strategy in [!DNL Microsoft Advertising]) | Adjusts bid in real time to maximize orders/leads within the budget, meeting a CPA goal when the target is set |
| Maximize Conversion Value<br>(with or without TROAS) | Yes | &mdash; | Create, Edit, Optimize | Multi-property objective with any weight value, or single-property objective with a weight value greater than 1 (to represent a monetary value) | Campaign or ad group ([!DNL Google Ads])<br>Campaign only ([!DNL Microsoft Advertising]) | Campaign budget, Target ROAS when set<br>TROAS can be a standalone bid strategy in [!DNL Microsoft Advertising]) | Adjusts bids in real time to maximize revenue/profit within the budget, meeting an ROAS goal when the target is set |
| Target Impression Share | &mdash; | &mdash; | Create, Edit | n/a | n/a | n/a - can't be assigned to a portfolio | Adjusts bids in real time to meet an impression share goal |

[^1]: The [!UICONTROL Maximize Clicks] bid strategy setting on the ad network isn't the same as the Search, Social, & Commerce objective [!UICONTROL Maximize Clicks]. If the bid strategy is [!UICONTROL Maximize Clicks], then you should assign it only to a portfolio with campaign-level or ad group-level optimization, not a portfolio with keyword-level optimization.

### Conversion data requirements for campaign- and ad group-level optimization {#conversion-data}

For portfolios with campaign- and ad group-level optimization, Search, Social, & Commerce and the ad network must optimize to the same conversion metrics. The supported sources depend on the campaigns and objective in the portfolio. Check with your Adobe Account Team if you're unsure which source is best for your organization.

#### [!DNL Google Ads]-tracked conversions {#google-conversions}

For portfolios with campaign- and ad group-level optimization that contain only [!DNL Google Ads] campaigns, you can use an objective containing only [!DNL Google Ads]-tracked conversions, each with a weight of 1. The selected conversions must match those for which [!DNL Google Ads] optimizes the campaigns in the portfolio.

For available metrics and data syncing, see "[[!DNL Google Ads] conversion data](/help/search-social-commerce/tracking/google-conversion-data.md)."

#### [!DNL Microsoft Advertising]-tracked conversions {#microsoft-conversions}

For portfolios with campaign- and ad group-level optimization that contain only [!DNL Microsoft Advertising] campaigns, you can use an objective containing only [!DNL Microsoft Advertising]-tracked conversions, each with a weight of 1. The selected conversions must match those for which [!DNL Microsoft Advertising] optimizes the campaigns in the portfolio.

For available metrics and data syncing, see "[[!DNL Microsoft Advertising] conversion data](/help/search-social-commerce/tracking/microsoft-conversion-data.md)."

#### [!DNL Adobe] and other first-party conversion data {#first-party-conversions}

To use objectives that include Adobe Advertising-tracked conversions, [!DNL Adobe Analytics]-tracked standard and custom metrics, or conversions from first-party enterprise feeds for campaign- and ad group-level optimization, enable objective upload.

These portfolios can include [!DNL Google Ads] and [!DNL Microsoft Advertising] campaigns with CPC and supported automated bidding strategies, as well as CPC campaigns from other ad networks.

For setup and conversion-goal requirements, see "[Enable uploading of objectives to ad networks](/help/search-social-commerce/goals/objectives/objective-upload-to-networks.md)."

## Forecasting and modeling {#forecasting-models}

Search, Social, & Commerce uses forecasting models to estimate campaign performance at different spend levels. The optimization capability uses these forecasts to make allocation decisions, and simulations help you evaluate potential changes before applying them.

The available modeling options depend on the portfolio type. For configuration details, see "[Portfolio settings](portfolio-settings.md)" and the Optimization Guide available from within Search, Social, & Commerce.

### Bid unit forecasts {#bid-unit-forecasts}

Based on historical performance, the optimization capability forecasts cost, traffic, and revenue for bid units at varying spend levels using two types of models:

* *Cost models* predict the bid required to win an auction, the click or impression volume, and the cost per click (CPC) or cost per thousand impressions (CPM), as applicable to the marketing channel.

* *Revenue models* predict the conversion rate and expected return, based on click or impression data and the conversion metrics in the portfolio's objective.

Forecast quality depends on the availability of historical data, the ability to model low-volume bid units, and adaptability to changing conditions. Tail keywords often receive fewer than one click per day and have little data of their own. Search, Social, & Commerce uses finite mixture models to cluster click and revenue data from multiple bid units and build a common model for these low-volume terms.

Models are rebuilt daily to respond to changes in competition, seasonality, user behavior, and ad network algorithms. Campaign targeting, match types, and landing page changes can also affect performance. Model half-lives control how strongly recent data is weighted, and date exclusions prevent atypical data from influencing forecasts.

You can examine individual keyword forecasts from "[View portfolio performance details](portfolio-details.md)."

### Portfolio simulations {#portfolio-simulations}

Portfolio-level forecasts, called *simulations*, estimate the trade-off between spend and the business objective. They show the expected cost, clicks, objective value, and conversion metrics at multiple spend levels and the corresponding budgets or targets. Use them to evaluate how much budget may be needed to achieve a performance target and the return you might expect at that budget.

Weekly simulations use the portfolio's current settings. Custom simulations can evaluate different spending strategies and other settings without changing the portfolio itself. Simulation results are predictions, not guarantees.

For details and instructions, see "[About simulations](/help/search-social-commerce/plan/simulations/simulation-about.md)" and "[Run and download simulations from the [!UICONTROL Portfolios] view](portfolio-create-simulation.md)."

For optimized and active portfolios with the same objective and currency, the [!UICONTROL Spend Planner] uses weekly simulation data to recommend the optimal budget distribution. See "[Using the [!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md)."

### Keyword learning and exposure {#learning-and-exposure}

Learning and exposure options help test new or under-tested bid units instead of allocating the entire budget to established performers:

* *Learning* uses [!UICONTROL Set Learning Budget] to allocate a percentage of the portfolio's spend target to testing unlearned bid units. This option applies to campaign-level and legacy keyword-level optimization.

* *Zero impression exposure* uses [!UICONTROL Manually manage zero impression bid units] to increase bids for CPC bid units that lack enough data to generate cost models, using specified increments, intervals, and bid limits. Spending can exceed the allotted learning budget.

### Intraday optimization {#intraday-bidding}

Intraday optimization helps respond to changes during the current day. The available options depend on the portfolio type and campaign bid strategies:

* [!UICONTROL Enable Intraday Pacing] adjusts campaign budgets multiple times a day without permanently changing the portfolio's daily spend target. It applies to portfolios with campaign- and ad group-level optimization that contain only [!DNL Google Ads] and [!DNL Microsoft Advertising] smart bidding campaigns.

* [!UICONTROL Enable Intraday Model And Optimize] retrieves additional click and cost data, updates models, and adjusts bids as needed during the day. It applies to [!DNL Google Ads] and [!DNL Microsoft Advertising] campaigns in legacy keyword-level portfolios.

For execution times, see "[Automated bid cycles for portfolios](portfolio-automated-bid-cycles.md)."

### Cost and revenue model half-lives {#model-half-lives}

Model half-lives control how quickly the models respond to changing market conditions by weighting each cost event or conversion according to its age. Data from one half-life ago receives half the weight of the newest data.

For example, with a revenue model half-life of 30 days, revenue from 30 days ago receives 50% of the weight of the newest revenue, and revenue from 60 days ago receives 25%. A shorter half-life responds more quickly to recent changes; a longer half-life retains more influence from older data.

### Excluding dates from models {#exclude-model-dates}

Use [!UICONTROL Date Exclusions] to exclude atypical or missing data from cost or revenue models for the current portfolio or all portfolios in the account. Removing an exclusion resumes using that data in the models.

For guidance on adjusting learning, half-lives, and exclusions, see "[Monitoring and managing portfolio performance](portfolio-monitor-manage-performance.md#adjust-modeling)."

## Spend management {#spend-management}

Spend management options depend on the portfolio type and campaign bid strategies.

### Spending strategies {#spending-strategies}

Spending strategies can optimize the objective value while trying to spend a specified amount daily, weekly, monthly, or according to budgets for individual days of the week or month. Other strategies optimize the objective value while trying to meet a return on investment (ROI), cost per transaction (CPT), or marginal CPT target. For performance-target strategies, you can configure minimum and maximum daily spend targets.

### Optimized campaign budgets {#campaign-budgets}

Search, Social, & Commerce can automatically adjust individual campaign budget limits to manage spending across the portfolio. It estimates daily campaign spend from historical performance and the bid landscape. You can specify a minimum campaign budget and a multiplier for predicted spend.

The campaign budget limit set on the ad network is the larger of:

* Predicted campaign spend multiplied by the configured multiplier.

* The minimum campaign budget limit.

### Network spend share {#network-spend-share}

For portfolios with campaigns on at least two supported ad networks, [!UICONTROL Network spend share] sets minimum and maximum budget shares by network. It supports daily, weekly, day-of-week, day-of-month, and monthly spending strategies and is available only when [!UICONTROL Manually set campaign budget limits] is disabled.

When Search, Social, & Commerce automatically adjusts campaign budgets, network spend constraints operate within the configured campaign budget multiplier and minimum campaign budget settings.

### Optimized bid adjustments for CPC campaigns {#bid-adjustments}

For eligible CPC campaigns in optimized portfolios, Search, Social, & Commerce can automatically adjust bids by device, supported audience targets at the campaign or ad group level, and [!DNL Google Ads] location targets at the campaign level.

Audience and location exclusions aren't optimized. Each adjustment type is calculated separately using performance data for the applicable ad network. Adjustments are normally updated during [daily bid cycles](portfolio-automated-bid-cycles.md), or more frequently when intraday optimization applies.

### Brand exposure {#brand-awareness}

Brand keywords may assist conversions after a later click on a non-brand keyword, even without receiving direct conversion credit. Evaluate conversion paths to identify terms that may warrant greater exposure. For eligible bid units in optimized legacy keyword-level portfolios, constraints can support brand exposure but override the optimizer's bidding decisions. For evaluation guidance, see "[Monitoring and managing portfolio performance](portfolio-monitor-manage-performance.md#brand-strategy)."

## Portfolio statuses {#portfolio-status}

A portfolio can have the following statuses:

<!-- **Link to include file for "Portfolio status"** -->

{{$include /help/_includes/search-portfolio-status.md}}

## The [!UICONTROL Portfolios] view

The [!UICONTROL Portfolios] view lists all existing portfolios in the filtered view, with customizable performance data. You can [customize the columns within the view](/help/search-social-commerce/common-tasks/data-views/custom-default-views-manage.md) and filter data to include specific portfolios [from the toolbar](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-toolbar.md) or from the [column heading](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-column-heading.md).

### Available actions {#available-actions}

* [Create a portfolio](portfolio-create.md)

* [Duplicate a portfolio](portfolio-duplicate.md)

* Edit settings:

  * [Rename a portfolio](portfolio-rename.md)

  * [Edit the full portfolio settings](portfolio-edit.md)

  * Edit some settings, including the portfolio status, directly within the portfolio row.

  * [Bulk edit portfolio settings using bulksheet files](portfolio-bulksheets.md)

* Drill down into the ad networks, accounts, campaigns, ad groups, and ads included in the portfolio, and optionally drill down into the keywords for an included campaign. To begin, click the portfolio name. The information is first listed by ad network in the filtered [!UICONTROL Networks] view. Click an ad network to see the included accounts in the filtered [!UICONTROL Accounts] view, click an account to see the campaigns in the filtered [!UICONTROL Campaigns] view, and so on.

  To open a list of the keywords in the [!UICONTROL Keywords] view from the filtered [!UICONTROL Campaigns] view, click the value in the [!UICONTROL Keywords] column.

* Open a list of all constraints for the portfolio, including the constraint level and type. To view the constraint list, click [!UICONTROL Yes] in the [!UICONTROL Constraints] column. This option is available when a portfolio or its associated campaigns and child campaign entities are configured with any constraints that affect spending (including network, campaign budget, target, CPC limits, or bid unit constraints).

* [View a performance graph across all portfolios in the view](portfolio-view-performance-graph.md)

* [View portfolio performance details](portfolio-details.md)

* [Run a custom simulation or download weekly simulations](portfolio-create-simulation.md)

* [View a portfolio's change history](portfolio-view-change-history.md)

* [Download data in the [!UICONTROL Portfolios] view](portfolio-view-report.md)

* [Add a portfolio to a portfolio group and manage portfolio groups](portfolio-group-manage.md)

>[!MORELIKETHIS]
>
>* [Overview of launching and managing portfolios](portfolio-launch-manage.md)
>* [Monitoring and managing portfolio performance](portfolio-monitor-manage-performance.md)
>* [Create a portfolio](portfolio-create.md)
>* [Duplicate a portfolio](portfolio-duplicate.md)
>* [Edit a portfolio](portfolio-edit.md)
>* [Manage data view reports from the [!UICONTROL Portfolios] view](portfolio-view-report.md)
