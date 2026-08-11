---
title: Adobe Analytics Integration
description: Learn how to connect Adobe Analytics with Adobe Brand Visibility to measure AI-driven discovery, site engagement, and business outcomes in the Referral Traffic dashboard.
feature: Referral Traffic
autotag-review: '2026-07-15T16:46:49.693Z'
TQID: 'https://experienceleague.adobe.com/H0p8HV2bf1KuKYqF1ByAF2BpGlb4YScsWDQU5mMkTRY'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: e69d5a42-0217-4ca5-9396-a9a826a170da
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---

# Adobe Analytics Integration

The Adobe Analytics integration connects Adobe Brand Visibility with your organization's Adobe Analytics data so you can measure how AI-driven discovery translates into real website engagement and business outcomes. After the integration process is complete, the data will be available in the **Referral Traffic** dashboard under the **Business Impact** tab.

By linking analytics data with AI visibility insights, Adobe Brand Visibility helps you track:

* User engagement on AI-referred pages.
* Conversion signals tied to AI discovery journeys.
* Performance impact of GEO optimizations.

This integration bridges the gap between AI visibility measurement and business performance analytics. Teams can now see not only where the brand appears in AI responses, but what happens after users arrive.

## Availability {#availability}

>[!IMPORTANT]
>
>The Adobe Analytics integration is included in the paid Adobe Brand Visibility offer. Customers using the free trial will not be able to connect Adobe Analytics until they upgrade to a paid offer.

## Connect Adobe Analytics to the Referral Traffic dashboard {#connect}

The connection flow starts from the [Referral Traffic](/help/dashboards/referral-traffic.md) dashboard as follows:

### Before you start {#before-you-start}

* The Adobe Analytics integration requires the paid Adobe Brand Visibility offer.
* Sign in with an Adobe account that has access to Adobe Analytics in the same IMS organization as the site you are configuring.
* Your Adobe Analytics product access must include the report suite you want to connect.
* You must have permission to manage configuration in Adobe Brand Visibility.

You do not need to create an Adobe Developer Console project or provide a technical account, Client ID, or Client Secret. Adobe Brand Visibility uses your existing Adobe sign-in to discover the Adobe Analytics companies and report suites you already have access to.

1. Open the [Referral Traffic](/help/dashboards/referral-traffic.md) dashboard. The default view is **Traffic Insights**.

1. Select the **Business Impact** tab. If no analytics provider is connected, a banner appears: **Connect to See Business Impact**, with **Connect to Analytics**.

   ![Referral Traffic, Business Impact tab with Connect to See Business Impact banner](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. Select **Connect to Analytics**, which will automatically route you to **Brands Management > Analytics**. In the Analytics Provider picker, select **Connect Adobe Analytics**.

   ![Analytics Provider picker in Brands Management, with Adobe Analytics, Google Analytics 4, and Customer Journey Analytics](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. Select **Connect with Adobe Analytics**. If prompted, sign in with the Adobe account that has access to the site's IMS organization and Adobe Analytics report suites.

   ![Adobe Analytics connection step with the Connect with Adobe Analytics button](/help/dashboards/assets/brands-management-analytics-connect.png)

1. If more than one Adobe Analytics company is available through your account, select the company that owns the report suite you need, then select **Continue**. If only one eligible company is available, Adobe Brand Visibility skips this step.

   ![Adobe Analytics company picker showing the available companies](/help/dashboards/assets/brands-management-analytics-choose-company.png)

1. Review the suggested **Report Suite** and **Page URL Dimension**, then select **Save & Enable**. Please note the following:

   * Adobe Brand Visibility preselects recommended values when possible; you can change either selection.
   * The standard **Page** dimension is available as the default.
   * If you choose a different report suite, Adobe Brand Visibility loads that suite's available page-dimension options.

   ![Report suite and Page URL dimension review screen with Save & Enable](/help/dashboards/assets/brands-management-analytics-review-settings.png)

1. After saving, the configuration shows the **Connected** status. You can return to the Referral Traffic dashboard with **Go to Referral Traffic Dashboard**. In **Referral Traffic** on the **Business Impact** tab, the status should appear as **Connected to Adobe Analytics**.

   ![Adobe Analytics configuration showing the Connected status, report suite, and page URL dimension](/help/dashboards/assets/brands-management-analytics-connected.png)

### If your company or report suite is missing {#troubleshooting}

The connection flow reflects the signed-in user's existing Adobe Analytics access; it does not grant additional access.

* Confirm that you signed in with the correct Adobe account and IMS organization.
* Ask an Adobe Analytics Product Admin or System Admin to verify your product assignment, product-profile permissions, and report-suite access.
* After access changes, sign out and sign back in if needed, then select **Connect with Adobe Analytics** again.

### After you connect {#after-connect}

* Adobe Brand Visibility backfills the **last four full calendar weeks** and the **current calendar week to date**.
* After backfill, data is refreshed **daily** with a pull of the **full prior day**.

>[!NOTE]
>
>The backfill may take a couple of hours to complete.

## See Business Impact in Action

AI visibility is only part of the story. To understand whether your optimization efforts are driving business results, you need to know what happens after visitors arrive on your site.

This video introduces the **Business Impact** view, which combines Adobe Brand Visibility with Adobe Analytics to show how AI-referred traffic translates into engagement, conversions, and revenue - helping you measure the true value of your AI presence.

>[!VIDEO](https://video.tv.adobe.com/v/3492503/?learn=on){transcript=true}

## How it works {#how-it-works}

### Configuration

During setup, you define which report suite and page dimension Adobe Brand Visibility uses for the Adobe Analytics ingestion. The page dimension can be the standard `variables/page` mapping or a custom `eVar`, depending on your report suite.

### How LLM traffic is identified

LLM-originated traffic is identified by using the Adobe Analytics [Referrer type — Conversational AI tools](https://experienceleague.adobe.com/en/docs/analytics/components/dimensions/referrer-type#conversational-ai-tools).

### Data ingested {#data-ingested}

The following data is ingested by Adobe Brand Visibility:

**Dimensions**

* Referrer domain
* Referrer type
* Country
* Device type
* Selected page dimension

**Metrics**

* Page views
* Visits
* Visitors
* Entries
* Exits
* Bounces
* Single-page visits
* Time spent
* Carts
* Cart additions
* Cart removals
* Cart views
* Checkouts
* Orders
* Revenue
* Units

### How Adobe Brand Visibility uses this data

This dataset powers Adobe Brand Visibility insights for:

* Page-level LLM traffic performance.
* Referrer performance across LLM sources.
* Regional and device-level trends.
* Downstream commerce outcomes.

## Frequently asked questions {#faq}

Q: Is the Adobe Analytics integration available during the trial?

No. The integration is available only to paid Adobe Brand Visibility customers.

Q: What data is collected or stored?

See the [Data ingested](#data-ingested) chapter above. Adobe Brand Visibility works with aggregated metrics from the Adobe Analytics APIs authorized by your organization not the raw hit-level data.

Q: How is data ingested?

Your organization authorizes Adobe Brand Visibility to query Adobe Analytics APIs. Referral traffic aligned to LLM sources is consumed through those APIs.

Q: How often is data refreshed?

Data is refreshed **daily** (full prior day after backfill completes).

Q: Is raw hit-level data stored in Adobe Brand Visibility?

No. Only **aggregated** metrics are used to understand traffic patterns and trends.

Q: Are full URLs, query strings or page content stored?

Full URLs used for the selected page dimension can be ingested; query strings and page content are not ingested for this integration.

Q: Are user identifiers (ECID, IP address, cookie IDs) stored?

 No.

Q: How long is data retained?

Keep in mind that retention policies may evolve. Currently, data is stored indefinitely.

Q: Is data encrypted in transit and at rest?

Currently, data is encrypted in transit not at rest. This may change in future updates.

Q: Is historical data backfilled?

Yes. After a successful setup, the last four full calendar weeks and the current calendar week are backfilled. See also [After you connect](#after-connect).
