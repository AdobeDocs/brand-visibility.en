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

## Manage custom tags {#manage-custom-tags}

>[!IMPORTANT]
>
>Custom tags are available only to paying Adobe Brand Visibility customers.

Custom tags let you label the prompts in your Prompt Library with your own terms. You can then find, filter and manage groups of prompts that matter to your team, beyond the Category and Subcategory that every prompt already has.

You can create and maintain tags for each brand in **Brands Management**. You assign them to prompts either in the **Prompt Library** or while you track new prompts from **Visibility Overview**, **Prompt Research** and **Market Comparison**.

### What are custom tags? {#what-are-custom-tags}

A custom tag is a label that you define and attach to prompts. Each prompt can carry several tags and the same tag can be used on multiple prompts.

Tags can have two levels:

* **Tag**: a top-level label, for example Product line.
* **Sub-tag**: a label nested under a tag, for example Product line › Espresso and Product line › Cold brew.

Tags belong to a brand. When you create a tag, you choose the brand markets (country and language) where it is available.

#### Custom tags compared with categories {#custom-tags-compared-with-categories}

Presented below is a short comparison between categories and custom tags:

|  | Category and Subcategory | Custom tags |
|---|---|---|
| **Purpose** | Group prompts by a common area of focus. | Label prompts by any dimension your team needs. |
| **Required** | Every prompt has one category. The subcategory is optional. | Optional. |
| **How many per prompt** | One category and at most one subcategory. | Several tags per prompt. |
| **Where you manage them** | **Categories** tab in Brands Management. | **Tags** tab in Brands Management. |

Use custom tags to:

* Group prompts in the way that suits your team (independent of their category).
* Filter the Prompt Library to the prompts that belong to a specific group.
* Apply or remove a label on multiple prompts at once.
* Keep your organization's terms when you import or export prompts as CSV.
* Label new prompts while you track them, so they are organized from the start.

### How custom tags work {#how-custom-tags-work}

* An administrator creates the tags and sub-tags for a brand in **Brands Management**.
* Users assign tags to prompts in the **Prompt Library**: one prompt at a time, either in bulk or through CSV import.
* When you track new prompts from **Visibility Overview**, **Prompt Research** or **Market Comparison**, you can add tags in the same dialog.
* In the Prompt Library, the **Tags** column shows each prompt's tags and the **Tags** filter narrows the list to prompts that have the tags you choose.

Keep in mind the following when working with custom tags:

* To create, edit or delete tags, go to **Configuration** > **Brands Management**, open a brand and select the **Tags** tab.
* To assign tags to prompts and filter by tag, go to **Prompt Management** > **Prompt Library**.

You need permission to edit the brand configuration to manage tags or change the tags on prompts. Users without permission can see tags but cannot change them. 

### Manage tags in Brands Management {#manage-tags-in-brands-management}

The **Tags** tab lists every tag for the brand. For each tag, the table shows:

* **Name**: the tag name. Expand a tag to see its sub-tags.
* **Prompts**: the number of prompts that use the tag. For a tag with sub-tags, this includes prompts tagged with its sub-tags.
* **Markets**: the markets where the tag is available.
* **Actions**: edit or delete the tag.

Use the search field above the table to find a tag by name.

![Tags tab in Brands Management listing tags and sub-tags with prompt counts, markets, and edit and delete actions](/help/dashboards/assets/brands-management-tags-tab.png)

#### Create a tag {#create-a-tag}

To create a tag:

1. Go to **Configuration** > **Brands Management**.
1. Select the edit icon on the brand.
1. Select the **Tags** tab.
1. Select **Add tag**.
1. In **Name**, enter the tag name.
1. In **Markets**, select the markets where the tag should be available. **All markets** is selected by default.
1. Leave **Parent tag** set to **None (top-level tag)**.
1. Select **Save**.

![Add tag dialog with the name Product line, all markets selected, and no parent tag](/help/dashboards/assets/brands-management-tags-add-tag.png)

#### Create a sub-tag {#create-a-sub-tag}

Follow the steps to create a tag, and in **Parent tag** select the tag that the new sub-tag belongs to.

![Add tag dialog with the name Espresso and Product line selected as the parent tag](/help/dashboards/assets/brands-management-tags-add-sub-tag.png)

#### Tag name rules {#tag-name-rules}

When adding a tag name, be aware of the following rules: 

* A name can be up to 100 characters long.
* Names can contain letters, numbers, spaces and these characters: `. & - $ + ' # , ?`
* Any other character is replaced with a space. If this changes the name, the dialog shows how it will be saved, for example `Will be saved as "Espresso Ristretto"`.
* Some names are reserved for built-in prompt labels and cannot be used: category, tag, intent, origin, type and source.

#### Edit a tag {#edit-a-tag}

To edit a tag:

1. On the **Tags** tab, select the edit icon next to the tag.
1. Change the **Name**, the **Markets** or the **Parent tag**.
1. Select **Save**.

You can move a sub-tag to a different parent tag, or make it a top-level tag by selecting **None (top-level tag)**. A tag that has sub-tags cannot be moved under another tag.

When you rename a tag, the prompts that use it keep the tag and show the new name.

>[!IMPORTANT]
>
>If you clear a market in **Markets**, the tag and its sub-tags are permanently deleted in that market. Prompts in that market lose the tag. Adobe Brand Visibility will ask you to confirm before removing the market.

![Edit tag dialog showing a name that will be saved with a slash replaced by a space](/help/dashboards/assets/brands-management-tags-edit-tag.png)

#### Delete a tag {#delete-a-tag}

To delete a tag:

1. On the **Tags** tab, select the delete icon next to the tag.
1. Review the confirmation message. It lists the markets the tag is deleted from, any sub-tags that are deleted with it and the number of prompts that use it.
1. Select **Delete**.

Deleting a tag removes it from all prompts that use it. The prompts themselves are not deleted and they keep their other tags. Deleting a tag also deletes all of its sub-tags.

![Delete tag confirmation dialog listing the market and the number of prompts that use the tag](/help/dashboards/assets/brands-management-tags-delete-tag.png)

### Assign tags in the Prompt Library {#assign-tags-in-the-prompt-library}

To assign tags in the Prompt Library, go to **Prompt Management** > **Prompt Library** and select the brand and market. The **Tags** column shows the tags on each prompt. When a prompt has more tags than fit in the column, select **+ more** to see them all.

![Prompt Library with a Tags column, a Tags filter, and Assign tags and Remove tags buttons](/help/dashboards/assets/brands-management-tags-prompt-library.png)

#### Add tags to one prompt {#add-tags-to-one-prompt}

To add tags to a specific prompt:

1. In the prompt's row, select **Edit**.
1. In **Tags**, search for a tag and select it. Repeat to add more tags.
1. To remove a tag, select the **x** on its label.
1. Select **Save**.

You can also add tags when you create a prompt with **Add prompt**.

![Edit prompt dialog with the Tags field and two tags selected](/help/dashboards/assets/brands-management-tags-edit-prompt.png)

#### Create a tag while you edit a prompt {#create-a-tag-while-you-edit-a-prompt}

If the tag you need does not exist yet, you can create it without leaving the dialog:

1. Under **Tags**, select **Create tag**.
1. In the **New tag** panel, enter a **Name** and, for a sub-tag, choose a **Parent tag**.
1. Select **Create tag**. The new tag is added to the prompt.

A tag created this way is available in the current market. To make it available in other markets, edit it in **Brands Management**.

![Edit prompt dialog with the New tag panel open](/help/dashboards/assets/brands-management-tags-create-tag-inline.png)

#### Add or remove tags on many prompts {#add-or-remove-tags-on-many-prompts}

Use **Assign tags** and **Remove tags** to change the tags on many prompts in one step.

1. Choose the prompts:
   * To change specific prompts, select their checkboxes. The buttons show how many prompts are selected, for example **Assign tags (4)**.
   * To change every prompt in the current view, do not select any checkboxes. The change applies to all prompts that match your current search and filters.
1. Select **Assign tags** or **Remove tags**.
1. The dialog confirms how many prompts the change applies to. Select the tags to add or remove.
1. Select **Assign** or **Remove**.

When the update finishes, the dialog shows how many prompts were updated, unchanged or failed and lists any failed prompts with the reason. If the whole update fails, select **Try again**.

![Assign tags dialog with a tag selected for 4 prompts](/help/dashboards/assets/brands-management-tags-assign-tags.png)

![Tags updated dialog showing the number of prompts updated, unchanged, and failed](/help/dashboards/assets/brands-management-tags-assign-tags-result.png)

#### Filter prompts by tag {#filter-prompts-by-tag}

To filter prompts by tag:

1. In the Prompt Library, open the **Tags** filter.
1. Select one or more tags.

The list shows prompts that have **any** of the selected tags. When you select a tag that has sub-tags, the list also includes prompts tagged with those sub-tags. To remove a tag from the filter, select the **x** on its label.

#### Import and export tags with CSV {#import-and-export-tags-with-csv}

* **Export CSV** includes a **tags** column with each prompt's tags.
* **Import CSV** reads an optional **tags** column. The other columns are **prompt** and **category** (required) and **subcategory** (optional).

In the **tags** column:

* Separate tags with a semicolon (`;`).
* Write a sub-tag as `Tag > Sub-tag`.

For example: `Product line > Espresso; Campaign > Holiday 2026`

If a tag in the file does not exist yet, it will be created during the import.

### Assign tags when you track prompts {#assign-tags-when-you-track-prompts}

When you track a topic from **Visibility Overview**, **Prompt Research** or **Market Comparison**, you can tag the new prompts in the same step. You no longer need to open the Prompt Library afterwards to tag them.

1. Open **Visibility Overview**, **Prompt Research** or **Market Comparison**.
1. In a topic or prompt row, select **Track**.

   ![Market Comparison topics table with a Track button on each row](/help/dashboards/assets/brands-management-tags-market-comparison-track.png)

1. In the dialog, select the prompts to add, then choose the **Brand**, **Market**, **Language** and **Category**. The **Tags** field appears after you choose the brand and market.
1. In **Tags**, select one or more tags. You can also select **Create tag** to create a new tag.
1. Select **Add prompts**.

![Add topic to configuration dialog with the Tags field and a tag selected](/help/dashboards/assets/brands-management-tags-track-dialog.png)

Keep these points in mind:

* The selected tags are applied to **all** the prompts you add in that step. To give prompts different tags, either track them separately or change their tags later in the Prompt Library.
* Tags are specific to a brand and market. If you change the brand or market in the dialog, the selected tags are cleared.
* If a prompt you track is already in your Prompt Library, its tags are replaced with the tags you select in the dialog. If you select no tags, its existing custom tags are removed.

### Custom tag limits {#custom-tag-limits}

| Limit | Value |
|---|---|
| Tag name length | 100 characters |
| Tag levels | Tag and one level of sub-tag |
| Tags per prompt | 50, including the prompt's category and subcategory |
| Tags in one Prompt Library filter | 50 |

For more information about the Prompt Library, see [Prompt Library](/help/dashboards/prompt-management.md#prompt-library).

## Track other brands {#track-other-brands}

You can configure additional brands to provide context for your Brand Presence.

For each tracked brand, specify:

* Brand name
* Website

Tracking other brands enables Brand Presence to compare your performance against other brands within the same market.

![Other brands tracking tab with options to upload a CSV or add another brand](/help/dashboards/assets/brands-management-track-other-brands.png)
