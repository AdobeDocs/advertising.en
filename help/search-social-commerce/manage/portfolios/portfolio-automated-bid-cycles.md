---
title: Automated bid cycles for portfolios
description: Learn when bids, bid adjustments, and campaign budgets may change for optimized portfolios.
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
# Automated bid cycles for portfolios

Search, Social, & Commerce may change bids and automated bid adjustments for CPC campaigns in optimized portfolios at the following times. All times are in the advertiser's time zone.

## Bid and bid adjustment execution {#bid-execution}

| Execution time | Applicable portfolios | Conditions |
| --- | --- | --- |
| 00:00 (midnight) | All eligible optimized portfolios | The regular daily bid execution cycle begins. |
| 07:00-11:00, hourly | Eligible legacy keyword-level portfolios with intraday optimization enabled | Changes are made as needed for bid units in [!DNL Google Ads] and [!DNL Microsoft Advertising] campaigns. |
| 12:00 (noon) | Eligible optimized portfolios | When [!UICONTROL Automatically adjust campaign budget limits] is enabled, spend target changes made by 11:30 may require budget and bid changes between regular execution cycles. For portfolios with intraday optimization, this cycle is skipped when bid changes aren't required. |
| 13:00-17:00, hourly | Eligible legacy keyword-level portfolios with intraday optimization enabled | Changes are made as needed for bid units in [!DNL Google Ads] and [!DNL Microsoft Advertising] campaigns. |

When automatic device, location, or audience bid adjustments are enabled, the relevant adjustments may change at the same execution times.

>[!NOTE]
>
>Bids and bid adjustments aren't changed when trends are stable and consistent with predictions or when changes wouldn't affect revenue. They also aren't changed when the portfolio overspends by more than 20% because of zero impression bidding.

## Campaign budget adjustments {#budget-adjustments}

When [!UICONTROL Automatically adjust campaign budget limits] is enabled, campaign budget adjustments begin at 21:00, before regular bid execution. Changes to the portfolio spend target between regular execution cycles may also require campaign budget adjustments at noon.

For legacy keyword-level portfolios with [!UICONTROL Enable Intraday Model And Optimize], necessary changes to [!DNL Google Ads] and [!DNL Microsoft Advertising] campaign budgets are executed in the following hour, on the hour, instead of waiting until noon. For example, a change made at 10:30 may result in a budget adjustment at 11:00.

Hybrid portfolios have a separate [!UICONTROL Enable Intraday Pacing] option that adjusts campaign budgets multiple times a day. This isn't the legacy intraday bid execution schedule. For applicability and an overview of both options, see "[About portfolios](portfolio-about.md#intraday-bidding)."

You can review bid changes using "[View a portfolio's change history and bid change history](portfolio-view-change-history.md)."

>[!MORELIKETHIS]
>
>* [About portfolios](portfolio-about.md)
>* [Portfolio settings](portfolio-settings.md)
>* [View a portfolio's change history and bid change history](portfolio-view-change-history.md)
>* [Monitoring and managing portfolio performance](portfolio-monitor-manage-performance.md)
