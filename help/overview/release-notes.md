---
title: Release Notes
description: Review the release notes for Adobe Brand Visibility, including new features, enhancements, and bug fixes for each release.
autotag-review: '2026-09-04T18:57:21.759Z'
TQID: 'https://experienceleague.adobe.com/Is6-9GeRsgT-OURiwEVBQw7dktz0DpBGgs4OIrWbUKc'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: c898dfb2-0885-42fb-b2af-b2d756752646
    internal-label: Best practices
  - id: ce425a62-d677-4226-bccd-fea5dcf04388
    internal-label: Prompt management
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
topic_v2:
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: f8667931-f646-4dd3-af2a-b9d0cb8098ad
    internal-label: Taxonomy
---

# Release Notes

Adobe Brand Visibility is updated regularly with new features, enhancements and bug fixes. Review the release notes below to learn what is changed in each release.

## 2026-12-02

**What's new:**

* **Prompt Limits**
  * Adobe Brand Visibility now enforces prompt limits based on the customer's contracted prompt allocation, shared across all brands and markets within their organization. Customers can view prompt usage, remaining capacity, and allocation breakdowns by brand and market directly in the Prompt Library. In-product banners in the Prompt Library alert customers when they are approaching or have reached their prompt limit. Once the limit is reached, customers must delete existing prompts or purchase additional prompt capacity before they can add or import new prompts.

## 2026-11-30

**What's new:**
* **MCP & Ask ABV**
  * **ABV MCP Server for paying customers** - Connect Adobe Brand Visibility to external AI assistants such as ChatGPT, Claude, and Microsoft Copilot to access brand visibility insights, analyze performance across AI platforms, identify optimization opportunities, and take action directly within your preferred AI assistant.
  * **Ask ABV for paying customers** - Introducing an in-product conversational AI assistant that enables users to explore brand visibility data, uncover insights, understand performance drivers, and identify actionable recommendations using natural language. Users can also upload documents, PDFs, and images to provide additional context for their analysis. Save frequently used analyses as private, reusable recipes by asking the assistant to save them, and rerun them by name to streamline recurring analysis workflows.
* **Enhanced Overview page**
  * A redesigned Overview dashboard helps customers understand how their brand is performing across AI platforms, what may be driving performance changes, and where to focus next. Customers can explore referral traffic trends alongside optimization deployments and external AI events, investigate performance changes using Ask ABV, and discover recommended actions based on their latest prompt strategy, brand claims, and optimization opportunities.
* **Custom Dashboards**
  * Paying customers can build personalized dashboards that bring together metrics across brand presence, sentiment, competitive performance, agentic traffic, referral traffic, and optimization opportunities. Customers can leverage preconfigured dashboards or build their own with customizable visualizations, dimensions, filters, and event annotations to meet their unique analysis and reporting needs.
* **Brand Claims Fact-checking**
  * Identify inaccurate or misleading claims made by ChatGPT about your brand. Fact-checking automatically validates claims against brand-owned content and authoritative third-party sources, provides supporting evidence, and surfaces onsite and offsite optimization recommendations to address inaccuracies. Available to paying customers.

## 2026-11-20

**What's new:**

* **Opportunities**
  * **Execution Briefs for Offsite Opportunities** – Offsite recommendations for Reddit, YouTube, and cited third-party sources now come with execution briefs covering what to do and why it matters with supporting evidence for Community and PR team. Briefs can be copied or downloaded to share with the teams doing the work.
  * **Content Freshness Opportunity** – Refresh outdated content with target keywords and links to relevant product pages, and deploy updates with Optimize at Source.
  * **H1 & Metatags Opportunity** – Optimize H1s, meta titles and meta descriptions around target keywords for clearer content discovery and deploy updates with Optimize at Source.
* **Agentic Traffic**
  * **Personal agent tracking** – Customers using Adobe managed CDN (Fastly) now get insights into traffic from personal agents, including ChatGPT Agent and Meta Muse, providing visibility into which website pages these agents access, traffic volumes, and request success rates to help brands understand agent activity.
* **Integrations**
  * **Easier analytics connections** – Google Search Console and GA4 connection flows open sign-in tabs reliably and provide clearer connection errors.
* **Prompt Library and Prompt Strategy**
  * **Market-specific recommendations** – Prompt Strategy now groups and filters suggestions by generation market, keeps accept/dismiss decisions market-specific where supported, and aligns Prompt Library health tiles with the selected market.
  * **Default markets** – Users with brand configuration permissions can star a default market, which opens automatically unless a different market is explicitly selected.
* **AI Visibility**
  * **Site-only visibility** – Eligible domains can exclude subdomains from supported AI Visibility analyses and exports, with root-domain-only metrics clearly labeled and unsupported scopes explained.
  * **Selective topic exports** – AI Visibility, Market Comparison, and Prompt Research now let you collect topics across pages and export only the selected topics.

## Bug-fixes

* Multiple localization fixes.

## 2026-10-30

**What's new:**

* **Overview**
  * A dedicated Getting Started page now brings setup progress and the tutorial library together, replacing the setup banner on Overview, so you can track setup and find tutorials in one place.
* **Prompt Library**
  * **Tracked CSV imports** – Prompt CSV imports now run as a tracked background job for every organization, and previously accepted imports can be recovered, so accepted imports aren't lost mid-way.
  * **Optional categories** – Categories are now optional when adding, editing, and importing prompts, so you can add prompts without assigning one first.
* **Prompt Strategy**
  * **Redesigned Topic intent alignment card** – The card now shows minimum-data requirements and more actionable gap assessments, with drilldowns to the prompts behind each result, so you can see why a topic scores the way it does and what to add.
* **Opportunity Workspace**
  * **Extended experiment reporting** – Experiment reports now show progress for automatic measurement extensions, with selectable reports, window-specific results, and PDF export.
  * **Improved prompts CSV** – You can now download all improved prompts as a CSV from performance reports, so you can review or reuse them outside the app.
  * **Impact Measurement for TOC and Summaries** – In Opportunity Workspace, the Impact Measurement Engine now measures TOC and Summaries optimizations, tracking citation-rate changes after deployment, so you can see whether those optimizations are improving your AI visibility.

## Bug-fixes

* Fixed AI Visibility showing as a percentage or a share of other models' scores; it now displays as a 0–100 score with changes in points.
* Fixed a crash when creating a tag inside Add Prompts in Prompt Library.
* Multiple localization fixes.

## 2026-10-23

**What's new:**

* **Prompt Library**
  * **Custom tags for paying customers** – Custom tags in Prompt Library are now available to all paying Adobe Brand Visibility customers so you can tag prompts to organize large prompt libraries around your own taxonomy.
* **Opportunities & Opportunity Workspace**
  * **Experiment completion notifications** – In Opportunity Workspace, you're now notified when an experiment completes, with a link straight to its results, so you don't have to keep checking back.

## Bug-fixes

* Fixed nested tag hierarchies in Prompt Library CSV files being corrupted by spreadsheet encoding.
* Fixed URL Inspector using the wrong brand for requests from regional sites that share a hostname.
* Fixed Summarization opportunities showing incorrect High Potential URL filtering and counts, and removed the display cap on the list. Deployment and rollback limits now count unique URLs.
* Fixed rolled-back suggestions in Opportunity Workspace incorrectly returning to the Fixed status.
* Multiple localization fixes.


## 2026-10-09

**What's new:**

* **Brand Claims**
  * **Search in All Claims** – In Brand Claims, search claim text from the All Claims list, with counts, filters, and pagination staying in sync, so you can jump straight to a specific claim.
* **AI Visibility**
  * **Choose prompts before tracking** – When you track a topic in AI Visibility, you can now pick the individual prompts to add instead of adding every prompt automatically, so tracking covers only the prompts you want.
* **Prompt Strategy**
  * **Safer suggestion actions** – On Prompt Strategy suggestion cards, Track all now appears ahead of Dismiss, so you're less likely to dismiss a suggestion by accident.
* **Prompt Library**
  * **Clearer background progress** – Prompt imports, writes, and deletions now show more reliable status while the work continues in the background, so you can tell whether your changes are still processing or done.
  * **Safer prompt deletion** – The deletion confirmation now warns that historical data will be permanently removed, and a redesigned feedback card lets you optionally explain why you're deleting, so you know what you're giving up before you confirm


## 2026-10-03

**What's new:**

* **AI Visibility**
    * **Explicit monthly snapshots** – A month selector replaces rolling date ranges, with month-over-month KPI comparisons and a "Data through" indicator for the current month, so what you select matches how the underlying data is calculated.
* **Agentic Traffic & Referral Traffic**
    * **Persistent custom date ranges** – Custom week selections, including partial weeks, now stay intact across refreshes and shared URLs, so a shared link opens to the exact dates you chose.
* **Opportunities & Opportunity Workspace**
    * **Clearer optimization checks** – In an experiment's URL list, optimized pages now show a green check and pages not confirmed as optimized show an orange warning with the HTTP status code, so you can see which pages still need attention.

### Bug-fixes

* Fixed removed competitors lingering in AI Visibility; they now disappear immediately from Market Comparison and Historical Comparison, with a loading overlay while metrics refresh.
* Fixed the Agentic Traffic and Referral Traffic dashboards falling back to stale weeks and unexpectedly selecting Custom Weeks instead of using the current available data.
* Fixed Prompt Strategy crashing entirely when a competitor domain was missing.
* Fixed Opportunity Workspace content diff previews failing on stale download links; they now report missing source files.
* Fixed deployed optimizations being labelled "Not Optimized" when their source content changed or Last-Modified headers were missing; they now stay "Optimized" with an explanatory warning.
* Multiple localization fixes

## 2026-09-26

**What's new:**

* **Brand Claims**
  
  * Report-level feedback – On a Brand Claims report, a claim cluster, or inline from the Top Claims / All Claims lists, you can now rate a claim thumbs-up/down with a comment, so the claims surfaced get more accurate over time.  

* **AI Visibility**
  
  * Persistent model selection – Your chosen AI model now carries across the AI Visibility, Prompt Research, and Competitor Research tabs, so you're not re-selecting it every time you switch views. 

  * Root-domain data indicator – In AI Visibility and Monthly Audience, a "Root domain data" badge appears when you've selected a subdomain or subfolder, so you don't mistake root-level numbers for data scoped to your selection. 

* **URL Inspector**

  * Multi-model platform filter – The platform filter now supports multi-select with an "All models" view so you can compare citation behavior across models. 

  * Platform logos in citation details – Citation detail views show each AI platform's logo instead of a code list, so you can identify a citation's source at a glance. 

  * Offsite opportunities from cited URLs – Third-party URLs cited by AI platforms, shown in URL Inspector's citation list, now surface an optimization badge linking to the matching Offsite Opportunity, so you can act on the gap directly instead of tracking it down separately. 

* **Agentic Traffic**

  * Meta AI and GitHub Copilot platforms – Both are now selectable in the Agentic Traffic platform filter, so their traffic is attributed correctly instead of folding into an "other" bucket. 

* **Prompt Strategy**

  * Optional dismiss reason – When dismissing a suggested prompt in Prompt Suggestions, you can now note why, so future suggestions get better calibrated instead of repeating the same rejected ones. 

  * On-demand Search Console refresh – From Prompt Suggestions, pull a fresh GSC data set on demand instead of waiting on the schedule, with an accurate cooldown timer instead of a hardcoded "10 minutes." 

* **Prompt Library**

  * Unlimited tag nesting – In the Prompt Library's tag filter and picker (including CSV tag import/export), custom tags now support arbitrarily deep nesting, so your taxonomy isn't capped by the tool's structure. 

* **Opportunities & Opportunity Workspace**

  * Add experiment prompts to your library – From an experiment's performance report, promote prompts with a proven citation-rate lift straight into your Prompt Library, so winning prompts get reused instead of staying buried in a one-off report. 

  * Cancel an in-progress optimization – From a running geo experiment, cancel it mid-flight with a confirmation dialog showing what gets rolled back, so a bad experiment doesn't have to run to completion before you can stop it. 

  * Content Opportunities CSV export – The FAQ, Readability, Summarization, and TOC opportunity sections now export suggestion-level CSV, so you can analyze or share recommendations outside the app. 

**Bug fixes:**

* Fixed a case where switching organizations could briefly show the wrong organization's data. 

* Fixed the filter popover Apply button rendering off-screen on short/mobile-height windows. 

* Multiple localization fixes.

* Fixed trial-gated opportunity cards showing fully blurred instead of visible-but-locked, so trial customers can see what they'd unlock before upgrading. 

* Tag creation, renaming, and deletion now automatically retry on a transient server hiccup instead of surfacing an error you had to manually retry. 

* Fixed coverage-gap prompt recommendations loading from the wrong data source and showing up empty. 

* Fixed subfolder-tracked brands incorrectly scoping to the parent domain's data, which was overstating or misattributing visibility for product-line-specific brands. 

## 2026-09-19

**What's new:**

* **Custom Tags in Early Access for paying customers** – Custom tags with bulk operations let paying customers organize large prompt libraries around their own taxonomy instead of the tool's default categories. 
* **Multi-select platform filter in Agentic and Referral Traffic** – Filter by more than one platform at once across both dashboards.

**Bug fixes:**

* Fixed Brand Claims localization issues.

## 2026-09-12

**What's new:**

* **On-demand Brand Claims for trial customers** – Trial customers can trigger a Brand Claims run themselves.   
* **Source column in Prompt Library CSV exports** – Prompt exports now include the underlying source value directly, so customers doing downstream analysis don't have to cross-reference the app to know where a prompt came from. 
* **Expanded agentic bot classification** – Several newly identified bots are now classified, with "Research" merged into "Chatbots," so agentic traffic reporting attributes visits correctly instead of lumping them into a catch-all bucket. 

**Bug fixes:**

* Fixed the Market Comparison "Mentioned" column always showing a static count instead of brands with actual mentions — customers were seeing misleading competitor data. 
* Fixed the Overview sentiment chart plotting by prompt count instead of mention count.
* Fixed GSC prompt cards being silently dropped after taxonomy migration — some customers were missing prompts with no indication why.
* Fixed the error-page country filter showing raw codes instead of full country names.
* Fixed sub-path sites re-prompting for CDN/Analytics setup instead of inheriting it from the domain root, and a related stuck-spinner bug.
* Fixed the Brand Presence Citations KPI showing 0 despite valid underlying citations — customers likely assumed their content wasn't being cited at all.

* Fixed the Top URL Performers description always showing a hardcoded count of 10 instead of the real number.

## 2026-09-02

**What's new:**

* **Brand Claims** – Go beyond understanding whether your brand appears in AI-generated responses to uncover what AI systems are actually saying about it. Brand Claims surfaces the perceptions taking shape around your brand, highlights the ones that matter most, and reveals the sources influencing them. From there, you can understand what’s driving the narrative and turn those insights into strategies and opportunities to strengthen how your brand is represented in AI experiences. 

## 2026-08-20

**What's new:**

* **Simplified Mentions and Citations Metrics for Paying Customers** - The metrics **Responses with Mentions** and **Responses with Citations** are renamed to **Mentions** and **Citations**. Individual occurrence counting is removed in favor of simpler, response-based counts.

## 2026-08-04

**What's new:**

* **Adobe Brand Visibility is now Generally Available** - LLM Optimizer is rebranded as Adobe Brand Visibility, with a unified enterprise workflow. See [What's New in Adobe Brand Visibility](/help/overview/whats-new.md).
* **[AI Visibility](/help/dashboards/ai-visibility.md)** - Real-time brand presence across AI search, powered by Semrush Enterprise AIO data, with competitive benchmarking.
* **Self-Service Brand & Domain Onboarding** - Manage multiple brands as a paying customer, or a single domain as a trial user. See [Quickstart](/help/overview/quick-start.md).
* **Prompt Strategy** - High-impact prompts sourced from Semrush, Google Search Console, Synthetic Personas, and Citation Attempts. See [Prompt Management](/help/dashboards/prompt-management.md).
* **[Brand Presence](/help/dashboards/brand-visibility-overview.md)** - Continuous monitoring of Share of Voice, Brand Visibility, and Source Visibility metrics.
* **[Opportunity Workspace](/help/dashboards/opportunities/opportunity-workspace.md)** - Organize optimization strategy with deployment tracking and lifecycle management.
* **[Impact Measurement Engine](/help/dashboards/opportunities/impact-measurement-engine.md)** - Measure the effectiveness of Recover Content Visibility optimizations by tracking citation rate changes.

## 2026-08-01

**What's new:**

* Announced the Adobe Brand Visibility launch on August 3, with upgraded [AI Visibility](/help/dashboards/ai-visibility.md), Prompt Strategy, Brand Presence metrics, and [Opportunity Workspace](/help/dashboards/opportunities/opportunity-workspace.md) features.

## 2026-06-05

**What's new:**

* **[Referral Traffic](/help/dashboards/referral-traffic.md) Insights Enhancements** - Model and platform changes are now visualized with vertical markers and hover tooltips, including a marker for the May 7 ChatGPT linking update.
* **[Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md): Claude Support** - Content optimization workflows now support Claude models.
* **CDN Onboarding Enhancements** - Fastly support expanded for [AEM Cloud Service Managed CDN](/help/dashboards/optimize-at-edge/aemcs-managed-cdn.md) with WAF-protected domains, using 1-click onboarding.

## 2026-05-22

**What's new:**

* **Preview Mode Enhancements** - Locked [opportunities](/help/dashboards/opportunities-overview.md) display experience previews across all opportunity types.
* **PDF Export Expansion** - PDF export is now available for [Reddit](/help/dashboards/opportunities/reddit-sentiment-analysis.md), [YouTube](/help/dashboards/opportunities/youtube-sentiment-analysis.md), and [Cited Analysis](/help/dashboards/opportunities/cited-sentiment-analysis.md) opportunities.
* **Prompting Strategy Checklist** - A five-step guided setup covering CDN, Google Search Console, web analytics, manual prompt upload, and prompt suggestions. See [Quickstart](/help/overview/quick-start.md).
* **[Customer Configuration](/help/dashboards/customer-configuration.md) Improvements** - Automatic brand market addition during CSV upload, a new CSV preview step, and AWS region selection for [BYOCDN log forwarding](/help/overview/log-forwarding/log-forwarding-overview.md).

## 2026-05-09

**What's new:**

* **[Google Analytics integration](/help/dashboards/google-analytics-integration.md)** - Now generally available for paying customers to measure [Referral Traffic](/help/dashboards/referral-traffic.md).
* **[Brand Presence](/help/dashboards/brand-visibility-overview.md) Enhancements** - Sentiment Movers now includes a Region column, Insights Tables are reordered by metric value, the Market Landscape legend is filtered, and data outage periods are visualized.
* **[Opportunities](/help/dashboards/opportunities-overview.md): CSV Export** - Export 4xx/5xx/403 error opportunity data grouped by URL and User Agent.

## 2026-04-25

**What's new:**

* **Brand-Centric Experience Enhancements** - A list view for brands with sortable columns, Category Management with search and inline editing, and an improved primary URL selection and onboarding wizard. See [Brand Centric experience](/help/overview/quick-start.md#brand-centric-experience).
* **[Agentic Traffic](/help/dashboards/agentic-traffic.md) Support** - Bot taxonomy expanded to include OAI-AdsBot and Google Action Agent variants.
* **Optimize at Edge for Adobe Managed CDN** - 1-click setup now available in the UI for [AEM Cloud Service Fastly CDN](/help/dashboards/optimize-at-edge/aemcs-managed-cdn.md) customers.
* **Chrome extension for [Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md) Validator** - Released an extension to validate routing, check failover headers, and verify human traffic bypass.
* **AI Content Visibility Checker** - Updated extension with clearer action paths, guided next steps, downloadable reports, and shareable insights.
* **[Wikipedia Opportunity](/help/dashboards/opportunities/wikipedia-analysis.md)** - Export recommendations as structured PDFs with performance benchmarks and visual indicators.

**Bug fixes:**

* Fixed owned citation count deduplication and display in [Brand Presence](/help/dashboards/brand-visibility-overview.md).
* Fixed handling of non-ASCII characters in brand aliases and topic names in [Customer Configuration](/help/dashboards/customer-configuration.md).

## 2026-04-03

**What's new:**

* **Brand-Centric Experience - Now Generally Available** - New customers default to the brand-first UI with onboarding-driven setup. See [Brand Centric experience](/help/overview/quick-start.md#brand-centric-experience).
* **[Adobe Analytics integration](/help/dashboards/adobe-analytics-integration.md) - Now Generally Available** - Paying customers can connect Adobe Analytics to measure referral traffic and business impact.
* **Updated Trial Experience** - A guided path for deploying optimizations across 10 URLs for one opportunity type; other opportunities are blurred for paying customers. See [Quickstart](/help/overview/quick-start.md).
* **Notifications** - An in-app bell notification alerts you when optimizations go live.

## 2026-03-14

**What's new:**

* **CDN Configuration Redesign** - A modular, task-card layout with support for staging and production environments. See [BYOCDN Log Forwarding Overview](/help/overview/log-forwarding/log-forwarding-overview.md).
* **[Brand Presence](/help/dashboards/brand-visibility-overview.md) Enhancements** - Multi-select topic filtering with aggregated insights, a gated User Intent column, and improved Share of Voice filtering.
* **Regional & Platform Support** - UAE and Kuwait region support added.

## 2026-03-06

**What's new:**

* **Overview Progress Banner** - A five-step onboarding banner with completion tracking and a guided step flow. See [Quickstart](/help/overview/quick-start.md).
* **Google Search Console Prompt Table Redesign** - Checkbox selection with bulk "Add selection" and "Ignore selection" actions. See [Prompt Management](/help/dashboards/prompt-management.md).
* **LLM Optimizer Icon in Adobe Experience Cloud** - A new icon added for paying customers' easy access.

## 2026-03-03

**What's new:**

* **Market Expansion (Hong Kong)** - Hong Kong added to the country code map for market selection.
* **Unified Popularity Model Support** - Both AI and human prompts now use LLM-based popularity estimation, with improved tooltips. See [Best Practices for Categories, Topics, Prompts, and Others to Track](/help/overview/best-practices-topics-prompts.md).
* **Markdown Filter Support** - Added .md content type filtering with improved URL extension detection in [URL Inspector](/help/dashboards/url-inspector.md).
* **Tooltip Enhancements** - Truncated names and column headers now display full text on hover.

## 2026-02-21

**What's new:**

* **LLMO University** - A curated video library for learning Adobe Brand Visibility features and GEO best practices. See [Best Practices](/help/tutorials/best-practices.md).
* **Citation Readability Banner** - The Overview page now shows content readability for AI models, with a [Recover Content Visibility](/help/dashboards/opportunities/recover-content-visibility.md) call-to-action.
* **Opportunity Suggestions Improvements** - Consistent summarization ordering, selectable FAQ suggestions, corrected Wikipedia warnings, and an Optimized checkmark that replaces the citability score. See [Opportunities Overview](/help/dashboards/opportunities-overview.md).

**Bug fixes:**

* Fixed the [URL Inspector](/help/dashboards/url-inspector.md) Market column disappearing when a filter is applied.
* Fixed an infinite refresh loop in [Referral Traffic](/help/dashboards/referral-traffic.md) at 110% browser zoom.
* Fixed a visual flash in the CDN Configuration panel during loading. See [BYOCDN Log Forwarding Overview](/help/overview/log-forwarding/log-forwarding-overview.md).

## 2026-02-16

**What's new:**

* **Google Search Console Integration - Now Generally Available** - Direct integration with Google Search Console for suggested prompts based on search queries. See [Best Practices for Categories, Topics, Prompts, and Others to Track](/help/overview/best-practices-topics-prompts.md).
* **Ignore Suggested Prompts from Google Search Console** - Mark Google Search Console-suggested prompts as ignored to focus your workspace. See [Prompt Management](/help/dashboards/prompt-management.md).
* **Global (WW) Region Support Update** - Global region configuration now automatically defaults to the US region.
* **S3 Credential Rotation for CDN Log Forwarding** - Fastly and Akamai CDN users can rotate S3 credentials directly from [Customer Configuration](/help/dashboards/customer-configuration.md).

**Bug fixes:**

* Fixed [URL Inspector](/help/dashboards/url-inspector.md) filter application to cited domains data.
* Fixed [Brand Presence](/help/dashboards/brand-visibility-overview.md) Market badge cutoff in flex containers.
* Resolved a stack overflow error on the [Overview](/help/dashboards/dashboards-overview.md) page with large Brand Presence datasets.

## 2026-02-07

**What's new:**

* **Weekly Email Digest with Key Metrics** - An optional weekly summary highlighting key Adobe Brand Visibility metrics.
* **In-Product Bite-Sized Video Tutorials** - Contextual videos added across the product for quick learning.
* **UI Terminology Update: "Region" to "Market"** - Updated terminology throughout the UI.
* **Automatic CDN Configuration Checks** - Verification of page access blocking, with guided recommendations. See [BYOCDN Log Forwarding Overview](/help/overview/log-forwarding/log-forwarding-overview.md).
* **Smarter Device Type Filtering for LLM Referral Traffic** - Filters now dynamically adjust based on available data. See [Referral Traffic](/help/dashboards/referral-traffic.md).
* **Contextual Help Tooltips for [Referral Traffic](/help/dashboards/referral-traffic.md)** - Inline help tooltips added for quick explanations.
* **New Wikipedia Analysis Experience (Offsite Optimization)** - A dedicated UI for improving Wikipedia presence, with Article Details, Market Comparison, and Suggestions tabs. See [Wikipedia Analysis](/help/dashboards/opportunities/wikipedia-analysis.md).
* **Basic Access Control (Paid Customers Only)** - Access control using IMS user profiles, available to paying customers upon request. See [Access control](/help/dashboards/access-control.md).

## 2026-01-23

**What's new:**

* **Taiwan Region Support for Categories** - Categories now support Taiwan as a selectable region.
* **AI-Generated Content for the LLM-Friendly Summaries Opportunity** - The [Add LLM-friendly Summaries](/help/dashboards/opportunities/add-llm-friendly-summaries.md) opportunity now includes AI-generated summary suggestions for review and editing.
* **In-Product "What's New" Dialog** - A dialog appears when release notes are published, to notify users of new capabilities. See [What's New in Adobe Brand Visibility](/help/overview/whats-new.md).
* **Improved Custom Week Selection** - A multi-select picker for easier date selection as historical data coverage expands.

## 2026-01-06

**What's new:**

* **Prompt Library Download Now Available** - Download a curated Prompt Library from the [Customer Configuration](/help/dashboards/customer-configuration.md) page, based on research with industry experts and analysis of 6,000+ customers.
* **URL-Level Optimization Opportunities** - Visual indicators in [URL Inspector](/help/dashboards/url-inspector.md) surface URLs with optimization opportunities, and a URL Details dialog provides deeper insights.
* **Enhanced "Other BYOCDN" Onboarding** - Support expanded for any customer CDN configuration. See [Other (Manual Upload)](/help/overview/log-forwarding/other.md).
* **Execution Counts in URL Details** - View execution counts for both topics and prompts in the [URL Inspector](/help/dashboards/url-inspector.md) URL Details dialog.
* **Unique Agents in [Agentic Traffic](/help/dashboards/agentic-traffic.md) Insights** - A new Unique Agents column displays agent counts and names via popovers.
* **Google AI Mode Support in Germany** - [Brand Presence](/help/dashboards/brand-visibility-overview.md) tracking now includes Google AI Mode support in Germany.
* **Enhanced Brand Presence Export** - The Data Insights export now includes trend data for Visibility Score, Mentions, and Owned Citations. See [Brand Visibility Overview](/help/dashboards/brand-visibility-overview.md).
* **Topic Rationale Popovers Added** - Popovers explain why topics are popular or categorized in specific ways. See [Prompt Management](/help/dashboards/prompt-management.md).

## 2025-12-15

**What's new:**

* **Cited Domains insight** - A new insight in [URL Inspector](/help/dashboards/url-inspector.md) rolls up citations to the domain level, to identify external domains influencing your brand narrative.

## 2025-12-03

**What's new:**

* **Citation Attempts insight** - Available for owned URLs, showing when LLMs fetch pages as potential sources; excludes training bot traffic. See [Citation Attempt](/help/dashboards/citation-attempt.md).
* **Agentic Traffic filtering** - You can now filter by Media fetchers and Action Agents in [Agentic Traffic](/help/dashboards/agentic-traffic.md). Action Agent hits indicate task attempts, and Media fetchers retrieve visual assets.
* **Total prompt executions** - Shown in the [URL Inspector](/help/dashboards/url-inspector.md) URL details dialog, with aggregate execution counts at the Topics level.

## 2025-12-01

**What's new:**

* **[Customer Configuration](/help/dashboards/customer-configuration.md) audit trail** - Full timestamps and user attribution across all entries.
* **Category and brand alias editing** - Edit existing categories and brand aliases for greater flexibility in [Customer Configuration](/help/dashboards/customer-configuration.md).
* **Visual change indicators** - Blue dots highlight newly added or modified prompts, categories, brand aliases, and other brands.
* **Market Comparison chart enhancement** - Other brands configured in [Customer Configuration](/help/dashboards/customer-configuration.md) are now selectable in the Market Comparison chart.
* **LLM Readability column** - Added to URL Performance Analysis in the [Agentic Traffic](/help/dashboards/agentic-traffic.md) view to show page content visibility to bots.

## 2025-11-24

**What's new:**

* **[Overview](/help/dashboards/dashboards-overview.md) page** - A high-level insights view with direct navigation; shareable and exportable to PDF.
* **[Customer Configuration](/help/dashboards/customer-configuration.md) enhancement** - Displays all prompts (user-added and auto-generated) as centralized Topics and prompts tracking.
* **Aggregated prompt executions** - Displayed at the Topics level for a clearer view of frequently executed topics. See [Prompt Management](/help/dashboards/prompt-management.md).
* **Accessibility improvements** - Multiple enhancements made to improve accessibility.

## 2025-11-14

**What's new:**

* **Improved login experience** - An in-app IMS Org selector for easy switching.
* **Automated refresh on [Customer Configuration](/help/dashboards/customer-configuration.md)** - Displays generated categories during onboarding.
* **Topics and Prompts counts** - Added to the Topics Filter and Prompts count for each Topic in the Data Insights Table. See [Prompt Management](/help/dashboards/prompt-management.md).
* **[Agentic Traffic](/help/dashboards/agentic-traffic.md) Insights** - Global Trend view added to the Agentic Traffic Trend chart for comparison with global trends.
* **User Agent filter** - Added to [Agentic Traffic](/help/dashboards/agentic-traffic.md) for deeper traffic source analysis.
* **Unique agents in exported results** - Clearer insights into unique agents hitting each URL in [Agentic Traffic](/help/dashboards/agentic-traffic.md).

**Bug fixes:**

* Fixed mobile rendering issues with disappearing charts.
* Fixed platform-specific query caching that could produce incorrect execution data.

## 2025-10-30

**What's new:**

* **[Brand Presence](/help/dashboards/brand-visibility-overview.md)** - AI-generated prompts are now available during site onboarding, and auto-generated during the next execution cycle for existing sites.
* **[Agentic Traffic](/help/dashboards/agentic-traffic.md) Insights** - A Global Trend view in the Agentic Traffic Trend chart enables brand comparison with global trends.
* **[Customer Configuration](/help/dashboards/customer-configuration.md)** - Map exact URLs or URL prefixes when creating categories.

**Bug fixes:**

* Fixed encoding issues in CSV import and export for prompts, to ensure full character support.

## 2025-10-14

**General Availability:**

* **Adobe LLM Optimizer** - General availability announcement for understanding and improving brand visibility in AI-powered search. See [Adobe Brand Visibility Overview](/help/overview/overview.md).
* **[Brand Presence](/help/dashboards/brand-visibility-overview.md)** - Track brand appearance across LLMs with mentions, citation, sentiment, and share of voice insights.
* **[Agentic](/help/dashboards/agentic-traffic.md) & [Referral Traffic](/help/dashboards/referral-traffic.md) Insights** - Understand LLM interactions with your content and how citations drive user visits.
* **[URL Inspector](/help/dashboards/url-inspector.md)** - Analyze page performance in AI-driven search and competitive citation visibility.
* **[Optimization Opportunities](/help/dashboards/opportunities-overview.md)** - Prescriptive recommendations to boost brand visibility.
* **[Collaboration](/help/dashboards/collaboration.md)** - Invite teammates and export insights as CSV for deeper analysis.
