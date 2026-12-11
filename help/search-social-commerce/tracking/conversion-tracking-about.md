---
title: Conversion tracking options for Search, Social, & Commerce
description: Learn about conversion tracking options for Search, Social, & Commerce.
exl-id: 263da6a4-8d72-4882-8784-290a3be6f8fa
feature: Search Tracking
TQID: 'https://experienceleague.adobe.com/Zv-ncIkpwqM24hoF9I2T8Er9Qf8R0j2fJSSk4jI7HSo'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 2206c6aa-b5c2-51b3-88e0-706d57048fe4
    internal-label: Search Tracking
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
---
# Conversion tracking options for Search, Social, & Commerce

Search, Social, & Commerce can use conversion data that's tracked in the following ways:

* **Adobe Advertising-tracked conversions:** The advertiser inserts an Adobe Advertising conversion-tracking tag on each conversion page. The tag sends the conversion data to a tracking server. You can use either the legacy third-party pixel or the newer first-party pixel. See "[Comparison of each conversion tracking method](#conversion-tracking-comparison)" and "[Generate and implement an Adobe Advertising conversion-tracking tag](/help/search-social-commerce/goals/conversions/conversion-tag-generate.md)."

* **Adobe Analytics conversions:** The advertiser uses Adobe Analytics tracking for all conversions. This option requires an Adobe Advertising-Adobe Analytics integration. See "[Adobe Analytics conversion tracking](conversion-tracking-analytics.md)" for more information.

* **[!DNL Google Analytics] conversions:** The advertiser uses the [!DNL Google Analytics] tag to track all conversions. See "[[!DNL Google Ads] conversion data in Search, Social, & Commerce](google-conversion-data.md)" for more information about the conversions that are automatically synced.

* **[!DNL ChatGPT Ads] conversions:** The advertiser [creates and implements a [!DNL ChatGPT Ads] pixel](/help/search-social-commerce/goals/conversions/conversion-pixel-chatgpt-create.md) and [creates conversion events](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md) for the ad account. [!DNL ChatGPT Ads]-tracked conversions, click-through conversions, and view-through conversions are available in the [[!UICONTROL Campaigns] view](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-view-about). This setup is separate from [landing page suffix-based tracking and [!DNL Analytics] reporting](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#account-details).

* **Advertiser-tracked conversions:** (Search, Social, & Commerce clients only) The advertiser provides Search, Social, & Commerce a feed file with any combination of online and offline conversion data. See "[Conversion tracking using an EF ID feed](feed-efid.md)" and "[Conversion tracking using a transaction ID feed](feed-transaction-id.md)."

## Comparison of each conversion tracking method {#conversion-tracking-comparison}

As browser cookie policies continue to become stricter, it's important to understand your current tracking capabilities and to identify your best options for the longer term.

| Tracking Method | Description | Limitations | Benefits | Recommended? |
|----|----|----|----|----|
| Adobe Analytics | Advertisers with [Adobe Analytics for Advertising](https://experienceleague.adobe.com/docs/advertising/integrations/analytics/overview.html) automatically import their [!DNL Analytics] standard and custom events to Adobe Advertising for reporting and optimization. | <ul><li>[!DNL Safari] allows only a seven-day conversion lookback, which is reset on repeat site visits during the lookback window.</li><li> Expect similar limitations in [!DNL Chrome] in 2024.</li></ul> | <ul><li>Seamless integration with [!DNL Analytics]</li> <li>See paid search data in [!DNL Analytics] Analysis Workspace</li><li>Benefits beyond paid search</li></ul> | Yes |
| Legacy Adobe Advertising Pixel | Advertisers add legacy Adobe Advertising image or JavaScript pixels to their conversion pages. The pixel fires when a user who clicked an ad reaches the page. This method relies on third-party cookies. | <ul><li>[!DNL Safari] blocks all conversion tracking using this method.</li><li>Expect similar limitations in [!DNL Chrome] in 2024.</li></ul> | The pixel is already implemented. However, you still must [implement the additional ITP mapping tag](itp-conversion-mapping-tag.md).<br><br>Recommendation: Switch to the first-party pixel. | No |
| Adobe Advertising First-party Pixel | Advertisers do the following: <ul><li>Implement the JavaScript library for the [Adobe Experience Cloud ID (ECID) Service](https://experienceleague.adobe.com/docs/id-service/using/intro/overview.html) across their entire site.</li><li>Add the Adobe Advertising [JavaScript tags with ITP mapping](itp-conversion-mapping-tag.md) to any page that could be a landing page from a search click (ideally, on all pages, since landing pages may change over time). The tag allows Adobe Advertising to track a conversion event that occurs on a page that's converts large numbers to scientific notation the landing page.</li><li>Add the Adobe Advertising [JavaScript conversion tracking tag v3](format-conversion-tag-jsv3.md) to conversion pages.</li></ul> | <ul><li>[!DNL Safari] allows only a seven-day conversion lookback, which is reset on repeat site visits during the lookback window.</li><li>Expect similar limitations in [!DNL Chrome] in 2022.</li></ul> | [!DNL Safari] tracks conversions during the seven-day lookback. Because the lookback is reset on repeat site visits during the lookback window, the limitation doesn't affect all [!DNL Safari] users. | No |
| EFID Feed | The advertiser's search accounts are set up to generate destination URLs/final URLs with Adobe Advertising unique IDs (tokens). When a user clicks an ad, Adobe Advertising creates a unique ID (`EFID`) and displays it at the end of the final URL. The advertiser's client system captures the EFID as a unique identifier for conversions that result from the click and sends it to Adobe Advertising in a revenue feed that includes the EFID, transaction date, and conversion metric. Adobe Advertising then uses the EFID to match the conversion to the original click. | <ul><li>The advertiser must have a way to capture the EFID and send automated feeds to Adobe Advertising daily.</li><li>Conversions can be tracked for up to 180 days (per Adobe Advertising) or according to the limits of the advertiser's system.</li></ul> | <ul><li>This method uses first-party conversion data, so it's not affected by third-party cookie limitations.</li><li>Online and offline conversions can be sent in one feed.</li><li>No code changes or tags are required for the site.</li></ul> | Yes |
| Transaction ID Feed [combo feed] | Advertisers add Adobe Advertising pixels that include a parameter for a unique transaction ID (`ev_transid=&lt;transid&gt;`) to their webpages, and Adobe Advertising captures the unique Transaction ID that's created when the pixel fires. The advertiser's client system also captures the [!UICONTROL Transaction ID] and sends Adobe Advertising a revenue feed for offline conversions with matching [!UICONTROL Transaction ID] values | <ul><li>If the advertiser is using the legacy pixel, which [!DNL Safari] blocks from firing, then the ID isn't captured to use for offline data.</li><li>The feed isn't automated.</li></ul> | <ul><li>If you implement the first-party pixel, then the [!UICONTROL Transaction ID] is captured in [!DNL Safari].</li><li>Provides tracking of offline/approved conversion events.</li></ul> | No |
| [!DNL Google] Conversions | Conversions tracked with [!DNL Google Analytics] tags are automatically imported to Adobe Advertising via an API connection. Each conversion name has a `&quot;GGL_&quot;` prefix. | <ul><li>[!DNL Google] typically doesn't track offline data.</li><li>[!DNL Microsoft Advertising] conversions aren't included.</li></ul> | [!DNL Google] uses machine learning to extrapolate "[modeled conversions](https://support.google.com/google-ads/answer/10081327)." | No |

<!--
| [!DNL Microsoft Advertising] Conversions | Conversions tracked with [!DNL Microsoft Advertising] universal event tags (UET) are automatically imported to Adobe Advertising via an API connection. Each conversion name has a &quot;???&quot; prefix. | [!DNL Microsoft Advertising] typically doesn't track offline data. [!DNL Google] conversions aren't included. | ?? | No |
-->

>[!MORELIKETHIS]
>
>* [About Adobe Advertising conversion-tracking tags](/help/search-social-commerce/tracking/conversion-tracking-advertising.md)
>* [Adobe Analytics conversion tracking](/help/search-social-commerce/tracking/conversion-tracking-analytics.md)
>* [Conversion tracking using an EF ID feed](/help/search-social-commerce/tracking/feed-efid.md)
>* [Conversion tracking using a transaction ID feed](/help/search-social-commerce/tracking/feed-transaction-id.md)
