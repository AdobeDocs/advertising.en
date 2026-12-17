---
title: Establish a baseline for portfolio performance
description: Learn how to evaluate historical data, model coverage, and simulations before launching a portfolio.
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
# Establish a baseline for portfolio performance

Before you launch a portfolio, you or the Adobe Account Team should establish a performance baseline. Search, Social, & Commerce uses historical cost and conversion data to forecast performance, so it needs enough reliable data to build models and evaluate the portfolio's potential at its current budget or performance target.

1. Gather data and begin modeling:

   * Confirm that click and conversion tracking is implemented and that the metrics in the objective are available. See "[About tracking for Search, Social, & Commerce](/help/search-social-commerce/tracking/tracking-about.md)."

   * Set the portfolio to **[!UICONTROL Active]** to model data without optimization. See "[Change the status of a portfolio](portfolio-change-status.md)."

   * In the portfolio settings, use [!UICONTROL Start Modeling From] to select the first date with complete data, or leave it blank to begin modeling when the portfolio becomes active. Exclude dates with inaccurate or incomplete data as needed.

   * Allow enough time to collect representative data. For advertisers using Adobe Advertising pixel-based conversion tracking, collect data for at least 14 days. Use at least two weeks of data when evaluating simulations before launch.

   If you supply historical revenue feed data for existing ad network accounts, Search, Social, & Commerce retrieves historical click data when it synchronizes with those accounts.

1. (CPC and eCPC bid units) Evaluate whether enough bid units have cost and revenue models:

   * [Cost model coverage](/help/search-social-commerce/glossary.md#c-d) indicates the bid units with enough exposure to build cost models.

   * [Revenue model coverage](/help/search-social-commerce/glossary.md#q-r) indicates the bid units with revenue models.

   The appropriate coverage depends on the portfolio's budget, size, and campaign mix; there isn't one minimum percentage for every portfolio. For example, a portfolio with a daily budget of 10,000 USD and only 10 modeled bid units may be a poor launch candidate unless it contains only brand terms. A portfolio with millions of bid units but only 1% cost model coverage and 0.05% revenue model coverage may also need more exposure before launch.

   Review individual bid unit forecasts and historical performance using "[View portfolio performance details](portfolio-details.md)."

1. (CPC and eCPC bid units) Investigate inadequate model coverage:

   * *Low exposure:* Give relevant keywords enough impressions and clicks at representative bid levels without repeatedly hitting campaign budget caps. Increase bids gradually and monitor the results.

   * *Low cost model coverage:* Check whether low bids or limited market volume are preventing exposure. Review the portfolio's learning and zero impression exposure settings. The current controls are [!UICONTROL Set Learning Budget] and [!UICONTROL Manually manage zero impression bid units]; their applicability differs. See "[About portfolios](portfolio-about.md#learning-and-exposure)."

   * *Low revenue model coverage:* If the portfolio has thousands of bid units that are still being evaluated, allow at least another week before rechecking coverage. If campaign budgets are restricting traffic, review [!UICONTROL Automatically adjust campaign budget limits]. If bids are too low, review learning and exposure settings.

   * *Low revenue potential:* Consider removing ineffective bid units, adding relevant ones, or adding negative keywords. See "[Monitoring and managing portfolio performance](portfolio-monitor-manage-performance.md#bid-unit-set)."

   Learning and automatic budget adjustments take effect during optimization. An active portfolio continues modeling data without optimizing bids or budgets.

1. Monitor actual performance using a "[[!UICONTROL Portfolio Report]](/help/search-social-commerce/reports/management/basic-advanced/portfolio-report.md)." Include all conversion metrics in the portfolio's objective.

1. Run a custom simulation using the portfolio's current settings to estimate baseline performance at the current budget or target.

   Running a custom simulation requires the [!UICONTROL Create Simulation] permission. See "[Run and download simulations from the [!UICONTROL Portfolios] view](portfolio-create-simulation.md#run-simulation)."

   Compare the projections with the advertiser's historical results and expectations. If projected performance is lower than expected, investigate and resolve the issue before launch. You may need to test different parameters in another simulation and then adjust the portfolio settings.

1. (Multiple active or optimized portfolios with the same objective and currency) Use the [!UICONTROL Spend Planner] to evaluate the budget distribution across the portfolio set. See "[Using the [!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md)."

When the baseline supports the planned strategy and the portfolio meets the launch requirements, change its status to **[!UICONTROL Optimized]**. See "[Overview of launching and managing portfolios](portfolio-launch-manage.md#initial-setup)."

>[!MORELIKETHIS]
>
>* [About portfolios](portfolio-about.md)
>* [Overview of launching and managing portfolios](portfolio-launch-manage.md)
>* [Portfolio settings](portfolio-settings.md)
>* [View portfolio performance details](portfolio-details.md)
>* [Run and download simulations from the [!UICONTROL Portfolios] view](portfolio-create-simulation.md)
>* [Monitoring and managing portfolio performance](portfolio-monitor-manage-performance.md)
