---
title: Brands Management
description: Learn how to use Brands Management to create brands, configure markets, manage URLs and connections, and organize prompts.
---

# Brands Management

Brands Management is the central place to configure and manage the brands you monitor in Adobe Brand Visibility. From here, you can create brands, configure the markets where your brand is monitored, manage websites and aliases, organize prompts, and track other brands in your market.

Every Brand Presence, Prompt Strategy, Prompt Library, and Opportunity in Adobe Brand Visibility is associated with a brand.

![Brands Management page listing active and pending brands](/help/dashboards/assets/brands-management-overview.png)

## Create a brand {#create-a-brand}

A brand represents the business, product, or organization that you want to monitor in AI-generated responses.

During the trial experience, you'll create a single brand as part of onboarding. Enhanced editions support creating and managing multiple brands from Brands Management.

To create a brand:

1. Navigate to **Configuration** > **Brands Management**.
1. Select **Create Brand**.
1. Enter the brand name.
1. Optionally provide a description.
1. Select the industry.
1. Associate the brand with a website.
1. Select **Create**.

You can also save a brand as **Pending** before activating it if it requires additional review.

![Add a brand wizard showing the Basics step with brand name, description, and industry](/help/dashboards/assets/brands-management-create-brand.png)

## Configure markets {#configure-markets}

Markets define where Adobe Brand Visibility measures your Brand Presence.

Each market includes:

* Country or region
* Language
* Website

You can configure multiple markets for each brand to monitor how your brand appears across different regions and languages.

Enhanced editions also allows you to optionally add a starter set of prompts powered by Semrush, when creating a market.

![Add market dialog with country, language, market site, and an option to add Semrush-powered suggested prompts](/help/dashboards/assets/brands-management-configure-markets.png)

## Manage Brand URLs {#manage-brand-urls}

Use the **URLs** tab to manage the websites associated with your brand.

Brand URLs determine which websites Adobe Brand Visibility associates with your brand when monitoring Brand Presence and generating insights.

Each URL has one of the following states:

| Status | Description |
|---|---|
| **Onboarded** | The domain has been registered with Adobe Brand Visibility. Adobe Brand Visibility can analyze the site's content, generate onsite optimization opportunities, and connect CDN-based capabilities such as Agentic Traffic and Referral Traffic. |
| **Site not registered** | The URL is associated with the brand for citation tracking only. Adobe Brand Visibility does not analyze the site's content or generate onsite opportunities until the domain is onboarded. |

### Add a URL {#add-a-url}

Add a URL to associate an additional website with your brand.

Adding a URL enables Adobe Brand Visibility to recognize citations and mentions for that website as part of your Brand Presence. However, adding a URL alone does **not** onboard the domain for content analysis.

Examples include:

* Regional websites
* Product websites
* Microsites
* Social profiles
* Earned content sources

### Onboard a domain {#onboard-a-domain}

Onboarding a domain registers it with Adobe Brand Visibility for content analysis and optimization.

When a domain is onboarded, Adobe Brand Visibility can:

* Crawl and analyze your website content.
* Generate onsite optimization opportunities.
* Connect CDN log forwarding.
* Surface Agentic Traffic and Referral Traffic insights.
* Measure the impact of deployed optimizations.

During the **trial**, you onboard **one domain** as part of the trial activation and onboarding process. This domain becomes the primary website used for content analysis throughout the trial.

In the **enhanced experience**, you can onboard additional domains from the **URLs** tab. If a URL shows **Site not registered**, you will need to onboard the domain to unlock onsite analysis and optimization capabilities.

>[!NOTE]
>
>A URL can be associated with a brand without being onboarded. In this state, Adobe Brand Visibility uses the URL for citation tracking, but onsite analysis, optimization opportunities, and CDN-based capabilities are unavailable until the domain is onboarded.

## Manage connections {#manage-connections}

After a domain has been onboarded, you can configure additional connections for that URL.

To manage connections:

1. Navigate to **Configuration** > **Brands Management**.
1. Select a brand.
1. Open the **URLs** tab.
1. Select an onboarded URL.
1. Click **Manage connections**.

The available connections depend on the selected URL.

![Onboarded URL row with the Manage connections button highlighted](/help/dashboards/assets/brands-management-manage-connections-button.png)

![Manage connections dialog with CDN Configuration, Google Search Console, and Analytics tabs](/help/dashboards/assets/brands-management-manage-connections-modal.png)

### CDN Configuration {#cdn-configuration}

Configure your CDN to enable website analysis and AI traffic capabilities.

From the CDN Configuration tab, you can:

* Verify that Adobe Brand Visibility can access your public pages.
* Configure CDN log forwarding to enable Agentic Traffic and Referral Traffic insights.
* Configure routing to support edge-based optimization deployments. See [Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md) for more details.

Connection status and setup progress are displayed for each capability. For more details, see [BYOCDN Log Forwarding](/help/overview/log-forwarding/log-forwarding-overview.md).

### Google Search Console {#google-search-console}

Connect Google Search Console to enrich Adobe Brand Visibility with search performance data.

After connecting your account, Adobe Brand Visibility can use Google Search Console metrics to provide additional context for optimization opportunities and search performance. For more details, see [Google Search Console](/help/dashboards/customer-configuration.md#google-console).

### Analytics {#analytics}

Connect your analytics provider to measure the business impact of AI-driven traffic.

Supported providers include:

* [Adobe Analytics](/help/dashboards/adobe-analytics-integration.md)
* [Google Analytics 4](/help/dashboards/google-analytics-integration.md)

Analytics integrations enable reporting on referral traffic, engagement, conversions, and revenue attributed to AI-generated traffic.

## Manage aliases {#manage-aliases}

Aliases represent alternate names for your brand that may appear in AI-generated responses.

For example, you might configure abbreviations, product names, or commonly used brand variations as aliases. Mentions of these aliases are attributed to the parent brand when calculating Brand Presence.

![Brand Aliases tab showing no aliases configured](/help/dashboards/assets/brands-management-aliases.png)

## Manage Categories {#manage-categories}

Categories organize prompts for a brand across its markets. They provide a consistent way to organize, filter, and report on related prompts, regardless of the market in which they are tracked.

Each category contains a collection of prompts grouped by a common theme.

* In the **trial experience**, prompts are organized within **Topics**.
* In the **enhanced experience**, **Topics** are renamed to **Subcategories**, providing a more flexible organizational structure while maintaining the same relationship to Categories.

Use the **Categories** tab to:

* Create and manage categories.
* Create and manage topics (trial) or subcategories (enhanced).
* View the number of prompts assigned to each category.
* View the markets where prompts in the category are tracked.

### Create a category {#create-a-category}

To create a category:

1. Navigate to **Configuration** > **Brands Management**.
1. Select the brand you want to manage.
1. Open the **Categories** tab.
1. Select **Add Category**.
1. Enter a category name.
1. Save your changes.

>[!NOTE]
>
>Categories are available in both the trial and enhanced experiences. In the enhanced experience, **Topics** are renamed to **Subcategories**. Existing topics are preserved and appear as subcategories within their corresponding category after upgrading.

![Manage your Categories tab with a list of categories, prompt counts, and markets](/help/dashboards/assets/brands-management-categories.png)

## Track other brands {#track-other-brands}

You can configure additional brands to provide context for your Brand Presence.

For each tracked brand, specify:

* Brand name
* Website

Tracking other brands enables Brand Presence to compare your performance against other brands within the same market.

![Other brands tracking tab with options to upload a CSV or add another brand](/help/dashboards/assets/brands-management-track-other-brands.png)
