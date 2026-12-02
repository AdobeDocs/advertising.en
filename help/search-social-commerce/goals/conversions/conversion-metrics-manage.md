---
title: Manage an advertiser's conversion metrics
description: Learn how you can use the conversion metrics that Adobe Advertising tracks for an advertiser.
feature: Conversions
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# (New UI) Manage an advertiser's conversion metrics

*Beta feature*

An advertiser's [conversion](/help/search-social-commerce/glossary.md#c-d) metrics are used throughout Adobe Advertising:

* In Search, Social, & Commerce, data for the conversion metrics can be displayed in columns in campaign, portfolio, and objective management views and in reports. Users with sufficient access privileges can also use conversion metrics to create objectives, which are used to optimize portfolios.

* (Advertisers with Advertising DSP) In DSP, you can include conversion metrics in campaign management views, custom objectives, and custom reports. You can also use conversion metrics to create [custom objectives](/help/dsp/admin/custom-objectives-manage.md), which are used to optimize packages.

Available metrics include:

* Conversion metrics that Adobe Advertising tracks for an advertiser.

* [Conversion and site engagement metrics synced from Adobe Analytics](/help/integrations/analytics/analytics-data-in-advertising.md).

* [Site events synced from Adobe Customer Journey Analytics](/help/integrations/customer-journey-analytics/overview.md).

* Cconversions tracked by [!DNL Google Ads] and conversions tracked by [!DNL Microsoft Advertising] universal event tracking tags.

* (When [you've configured a specific [!DNL Google Analytics] account, property, and view combination as a data source](/help/search-social-commerce/legacy-ui/admin/data-sources/data-source-about.md) for Search, Social, & Commerce) Conversions tracked by [!DNL Google Analytics].

* Conversions from custom feeds.

From the list of conversion metrics that are available, each user with access to the advertiser's data can customize the metrics they see available for management views and reports, including or omitting specific metrics as they choose. You can either use a metric name exactly as it is spelled in the retrieved data or change the name that's shown in column headings for readability.

>[!IMPORTANT]
>
>By default, none of an advertiser's conversion metrics &mdash; except for conversions tracked by [!DNL Google Ads], [!DNL Google Analytics], and [!DNL Microsoft Advertising] universal event tracking tags &mdash; are available for inclusion in campaign and portfolio management views, objectives, and reports. To make a conversion metric available, you must explicitly make it available.
>
>New conversions tracked by [!DNL Google Ads], [!DNL Google Analytics], and [!DNL Microsoft Advertising] universal event tracking tags are always automatically available.

>[!TIP]
>
>Once the advertiser (or the ad network) stops collecting a conversion metric, [hide it from management views and reports](#conversion-metrics-change-available) unless you want to use it for viewing historical data.

## View the conversion metrics tracked for an advertiser

1. In the main menu, click **[!UICONTROL Goals] > [!UICONTROL Conversions]**.

1. Click the **[!UICONTROL Other Networks]** tab.

All conversion metrics that have been gathered for the advertiser, and any different display names assigned to them, are listed. Each metric row includes the source of the metric.

## Change the display name for a conversion metric

For example, if you collect registration data using a conversion metric named *reg*, then you can optionally change the display name to see it displayed as "Registrations."

You can't delete an existing display name.

>[!NOTE]
>
>For [metrics from [!DNL Google Analytics]](/help/search-social-commerce/legacy-ui/admin/data-sources/data-source-about.md), any manual changes to the display name are overwritten if you update or reauthenticate the integration. Similarly, any name changes within [!DNL Google Analytics] are ignored unless you [update](/help/search-social-commerce/legacy-ui/admin/data-sources/data-source-edit.md) or [reauthenticate](/help/search-social-commerce/legacy-ui/admin/data-sources/data-source-reauthenticate.md) the integration.

1. In the main menu, click **[!UICONTROL Goals] > [!UICONTROL Conversions]**.

1. Click the **[!UICONTROL Other Networks]** tab.

1. Filter the list [from the toolbar](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-toolbar.md) or from a [column heading](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-column-heading.md).

1. In the **[!UICONTROL Conversion Display Name]** column for the metric, hold the cursor over the metric name, and click **...** > **[!UICONTROL Rename]**.

1. Enter the name that should be displayed, and then click **[!UICONTROL Apply]**.
   
   Display names must be unique and can't include the following special characters: `\"<'>&`

## Change the conversion metrics available in management views, objectives, and reports {#conversion-metrics-change-available}

>[!NOTE]
>
>When you hide a conversion metric that previously was available, it's removed from any derived metrics that contain the conversion metric.

1. In the main menu, click **[!UICONTROL Goals] > [!UICONTROL Conversions]**.

1. Click the **[!UICONTROL Other Networks]** tab.

   All conversion metrics that have been gathered for the advertiser, and any different names that have been specified for display, are listed.

1. (Optional) Filter the list [from the toolbar](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-toolbar.md) or from a [column heading](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-column-heading.md).

1. Change the conversion metrics available for management views and reports:

   * To show or hide a single metric, click the switch in the **[!UICONTROL Visibility]** column to change the setting.
   
   * To show or hide multiple metrics, do the following:
   
     1. Select the check box next to each conversion metric.
     
        For tips on selecting multiple rows, see "[Select multiple rows](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)."

     1. In the bulk actions toolbar, click ![Visibility](/help/search-social-commerce/assets/visible.png "Visibility") to show the metrics or ![Visibility off](/help/search-social-commerce/assets/visibility-off.png "Visibility off") to hide the metrics.
     
     1. (To hide metrics) In the confirmation message, click **[!UICONTROL Confirm]** to hide the metrics, including removing them from any derived metrics that contain the metrics.

## Manage conversion visibility and source reports

You can download the following information about your tracked conversions: the synced metric name, the display name for the metric within Search, Social, & Commerce management views and reports, whether the metric is visible in management views and reports, the conversion ID, and the metric source. Download the data to a file in [!DNL Microsoft Excel] workbook (XLSX file) format.

### Generate a report with the filtered data rows

1. In the main menu, click **[!UICONTROL Goals] > [!UICONTROL Conversions]**.

1. Click the **[!UICONTROL Other Networks]** tab.

1. Specify the conversions whose data you want to download:

   * To download data for specific rows, select the check boxes next to the rows.
   
   * To download data for all rows, you don't need to select any check boxes. All rows are included by default.

1. In the toolbar above the data table, click ![Download Report](/help/search-social-commerce/assets/download.png "Download Report") **[!UICONTROL Reports]**.

1. In the [!UICONTROL Grid Reports] settings, enter a unique report name, and then click **[!UICONTROL Generate]**.

   By default, the file is named "conversionsReport_YYYYMMDD_NNNN," where "NNNN" is the sequential job number (such as "conversionsReport_20260402_1326).

   The file is added to the [!UICONTROL Recently Generated] list.

1. (Optional) To download the file once it's completed, click ![Download](/help/search-social-commerce/assets/download.png "Download") next to the file name.

   The file is downloaded according to your browser's normal procedure.

### Download a completed report

1. In the main menu, click **[!UICONTROL Goals] > [!UICONTROL Conversions]**.

1. Click the **[!UICONTROL Other Networks]** tab.

1. In the toolbar above the data table, click ![Download Report](/help/search-social-commerce/assets/download.png "Download Report") **[!UICONTROL Reports]**.

1. In the [!UICONTROL Recently Generated] list in the [!UICONTROL Grid Reports] dialog, click ![Download](/help/search-social-commerce/assets/download.png "Download") next to the file name.

   The file is downloaded according to your browser's normal procedure.

### Delete a completed report

1. In the main menu, click **[!UICONTROL Goals] > [!UICONTROL Conversions]**.

1. Click the **[!UICONTROL Other Networks]** tab.

1. In the toolbar above the data table, click ![Download](/help/search-social-commerce/assets/download.png "Download") **[!UICONTROL Reports]**.

1. In the [!UICONTROL Recently Generated] list in the [!UICONTROL Grid Reports] dialog, click ![Delete](/help/search-social-commerce/assets/delete-new.png "Delete") next to the file name.

<!--
>[!MORELIKETHIS]
>
>* 
-->
