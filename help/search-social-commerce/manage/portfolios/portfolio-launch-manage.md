---
title: Overview of launching and managing portfolios
description: Learn the initial setup and ongoing management tasks for launching and optimizing portfolios.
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
# Overview of launching and managing portfolios

Adobe Advertising works with each advertiser to set up the data required to launch new portfolios. After launch, the Adobe Account Team, agency team, or advertiser monitors the portfolios and adjusts their components and settings as needed to meet the advertiser's goals. Responsibility for these tasks depends on the service level agreement.

Launching a portfolio means changing its status to optimized so that Search, Social, & Commerce begins optimizing it. The actions performed depend on the portfolio type and campaign bid strategies; see "[About portfolios](portfolio-about.md#optimization-by-bid-strategy)."

Use the [portfolio lifecycle workflow](#portfolio-workflow) for initial setup and ongoing management. For guidance specific to portfolios with campaign- and ad group-level optimization, see the [optimization considerations](#campaign-ad-group-optimization).

## Portfolio lifecycle workflow {#portfolio-workflow}

### Initial setup and launch {#initial-setup}

After campaign data is available in Adobe Advertising, use the following workflow. The linked topics provide detailed instructions and requirements.

1. Create a business objective unless you'll use an existing one. See "[Create an objective](/help/search-social-commerce/goals/objectives/objective-create.md)."

1. Create the portfolio, assign its objective and campaigns, and configure its settings. See "[Create a portfolio](portfolio-create.md)" and "[Portfolio settings](portfolio-settings.md)."

   For portfolios with campaign- and ad group-level optimization, also review "[About portfolios](portfolio-about.md#conversion-data)" for conversion data requirements and the [launch considerations](#launch-considerations) below.

1. (Optional; eligible bid units in legacy keyword-level portfolios) Set up bidding constraints. See "[Manage constraints](/help/search-social-commerce/goals/constraints-manage.md)."

1. Gather click and revenue data and establish a performance baseline before optimization. See "[Establish a baseline for portfolio performance](portfolio-establish-baseline.md)."

1. Adjust the portfolio settings if the baseline analysis indicates changes are needed. See "[Edit a portfolio](portfolio-edit.md)."

1. Review the launch requirements, then change the active portfolio's status to **[!UICONTROL Optimized]**. See "[Change the status of a portfolio](portfolio-change-status.md)."

### Ongoing management {#ongoing-management}

After launch, continue to evaluate results and adjust the portfolio as needed:

* Monitor performance issues daily using custom alerts. Review portfolio performance, included campaign entities, and reports to evaluate trends.

* Review predicted performance and simulations at least weekly, and investigate significant differences between actual and predicted performance.

* Adjust the portfolio budget, objective, modeling parameters, and included bid units when business goals or market conditions change.

* For eligible legacy keyword-level portfolios, review and adjust bidding constraints as needed.

* (Optional) Use portfolio groups to view combined performance data. Groups affect reporting only, not optimization. See "[Manage portfolio groups](portfolio-group-manage.md)."

For monitoring cadence, reports, and guidance on making these changes, see "[Monitoring and managing portfolio performance](portfolio-monitor-manage-performance.md)."

#### Change the portfolio status as needed {#manage-status}

Change the portfolio status to pause or resume modeling and optimization, or delete an inactive portfolio when it is no longer needed.

For instructions, see "[Change the status of a portfolio](portfolio-change-status.md)." For the complete status definitions, see "[About portfolios](portfolio-about.md#portfolio-status)."

#### Understand when changes take effect {#execution-timing}

For bid, bid adjustment, and campaign budget execution times, see "[Automated bid cycles for portfolios](portfolio-automated-bid-cycles.md)."

## Considerations for portfolios with campaign- and ad group-level optimization {#campaign-ad-group-optimization}

The following launch and testing considerations supplement the [initial setup and launch](#initial-setup) and [ongoing management](#ongoing-management) workflow for portfolios with campaign- and ad group-level optimization. For guidance on when to use these optimization levels, see "[About portfolios](portfolio-about.md#when-to-use)."

### Launch considerations {#launch-considerations}

Initially, use a daily spending strategy with a spend target based on recent actual spend and a campaign budget multiplier of 1.5-2.0. A multiplier isn't a hard spending limit; use a lower value if the market is volatile or the budget isn't flexible. See "[About portfolios](portfolio-about.md#campaign-budgets)" for how campaign budget limits are calculated.

Within the ad network, disable shared budgets and shared bid strategies for campaigns assigned to the portfolio.

Before enabling optimization, follow "[Establish a baseline for portfolio performance](portfolio-establish-baseline.md)."

### Testing optimization {#testing}

Use a pretest and posttest comparison to distinguish the effect of a bid strategy change from the effect of portfolio optimization.

#### [!DNL Google Ads] {#testing-google}

1. Test changing the campaign bid strategy from CPC to smart bidding outside of portfolios.

1. Compare smart bidding campaigns outside of portfolios with campaigns in portfolios with campaign- or ad group-level optimization.

>[!IMPORTANT]
>
>Don't use a test setup in which the control and experiment campaigns share a budget or changing one campaign's budget changes both budgets. Search, Social, & Commerce needs to manage campaign budgets independently to test portfolio optimization.

#### [!DNL Microsoft Advertising] {#testing-microsoft}

When testing objective upload, compare performance before and after the campaigns begin optimizing to the uploaded objective metrics. Measure changes in ROI and conversion rate for those metrics in the ad network.

Avoid seasonal periods, large budget changes, and changes unrelated to the test so that the comparison isolates the effect of using the uploaded metrics.

For objective upload setup, see "[Enable uploading of objectives to ad networks](/help/search-social-commerce/goals/objectives/objective-upload-to-networks.md)."

>[!MORELIKETHIS]
>
>* [About portfolios](portfolio-about.md)
>* [Create a portfolio](portfolio-create.md)
>* [Establish a baseline for portfolio performance](portfolio-establish-baseline.md)
>* [Edit a portfolio](portfolio-edit.md)
>* [Change the status of a portfolio](portfolio-change-status.md)
>* [Monitoring and managing portfolio performance](portfolio-monitor-manage-performance.md)
>* [Automated bid cycles for portfolios](portfolio-automated-bid-cycles.md)
