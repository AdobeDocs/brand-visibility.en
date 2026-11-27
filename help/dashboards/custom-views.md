---
title: Custom Views
description: Learn how to use Custom Views in Adobe Brand Visibility to create personalized dashboards with the metrics, visualizations and filters that matter to your brand.
---

# Custom Views {#custom-views}

Custom Views in Adobe Brand Visibility enable you to create personalized dashboards that bring together the metrics and visualizations relevant to your brand.

You can use preconfigured views as a starting point or build your own views by selecting metrics, visualization types, dimensions and filters.

Use Custom Views to:

* Create dashboards tailored to your reporting and analysis needs.
* Bring together metrics from different areas of Adobe Brand Visibility in a single view.
* Customize how performance data is visualized.
* Apply filters to focus your analysis.
* Annotate significant events, such as campaign launches or product changes, on time-series charts.
* Save frequently used views as favorites.
* Import and export views.

## How to access Custom Views {#access}

1. Sign in to Adobe Brand Visibility.
1. Navigate to **Custom Views**.
1. Select the brand and site you want to analyze.

The Custom Views page provides access to both preconfigured views and views you create.

![Custom Views page showing the All and Favorites tabs, the Search views field, and the list of preconfigured views](/help/dashboards/assets/custom-views-list.png)

### Browse available views {#browse}

Use the following tabs to browse your views:

* **All:** Displays all available views.
* **Favorites:** Displays views you have marked as favorites.

Use **Search views** to find a specific view.

The views list displays the following information:

| Column | Description |
|---|---|
| Name | The name and description of the view. |
| Created by | The user or system that created the view. |
| Modified by | The user who last modified the view. |
| Visibility | The visibility setting associated with the view. |
| Last updated | The date and time the view was last updated. |

## Preconfigured views {#preconfigured-views}

Adobe Brand Visibility provides a set of preconfigured views to help you get started without building a dashboard from scratch.

| View | Description |
|---|---|
| Overview | Provides a consolidated view of brand visibility, agentic traffic, referral traffic, sentiment and competitive performance. |
| Brand Presence | Explore where, how often, and in which topics your brand is mentioned in AI-generated answers. |
| Agentic Traffic | Monitor AI agent interactions and automated traffic patterns. |
| Referral Traffic | Analyze referral traffic sources, referral patterns and conversion metrics. |
| Opportunities | Review existing opportunities, identified issues and projected traffic figures. |
| Sentiment Analysis | Analyze sentiment percentages, mention distribution, trends and brand comparisons. |
| Competitor Performance | Compare share of voice, visibility, position and mentions across brands. |

Select a preconfigured view to explore its metrics and visualizations.

You can also duplicate a preconfigured view and customize the copy to meet your reporting needs.

## Create a custom view {#create-view}

You can create a custom view from scratch and add widgets to build your dashboard.

To create a custom view:

1. Navigate to **Custom Views**.
1. Select **Create view**.
1. Enter a name for the view.
1. Enter a description.
1. Select **Create**.

![Create view dialog with Name and Description fields](/help/dashboards/assets/custom-views-create-view.png)

The newly created view opens with an empty dashboard.

Select **Add widget** to add your first visualization.

![Empty custom view with the Export, Edit view, Annotations, and Add widget buttons](/help/dashboards/assets/custom-views-empty-view.png)

## Add and configure widgets {#widgets}

Widgets are the individual components of a custom view. Each widget displays data based on the selected metrics, visualization type, grouping dimensions, and filters.

To add a widget:

1. Open a custom view.
1. Select **Add widget**.
1. Enter a widget title.
1. Select the metrics you want to visualize.
1. Select a visualization type.
1. Configure additional visualization settings, grouping dimensions, and filters, where available.
1. Review the preview.
1. Select **Save widget**.

![Build a new widget dialog with the Metric selector open](/help/dashboards/assets/custom-views-widget-metric-selector.png)

### Select metrics {#select-metrics}

Use the **Metric** selector to browse and select the metrics you want to include in a widget.

Metrics are organized by category. Use **Search Metric** to find a specific metric.

For example, Brand Presence metrics include:

* Share of Voice
* Brand Visibility
* Source Visibility
* Prompts Mentioning Brand
* Prompts Citing Brand
* Total Prompts

### Select a visualization type {#select-visualization}

Use the **Visualization** selector to choose how the selected metrics are displayed.

The available visualization types include:

| Visualization | Description |
|---|---|
| KPI | Display key metric values. |
| Line | Visualize changes in metrics over time. |
| Vertical bar | Compare values using vertical bars. |
| Horizontal bar | Compare values using horizontal bars. |
| Donut | Visualize the distribution of values. |
| Table | Display data in a tabular format. |

Depending on the selected visualization, additional configuration options may be available:

* **Color theme:** Customize the colors used in the visualization.
* **Stack series:** Display data series as stacked bars in supported visualizations.

### Group data {#group-data}

Use the **Group by** selector to break down the selected metrics by available dimensions.

The available grouping dimensions depend on the selected metric.

For example, when visualizing Share of Voice, you can group the data by Competitor to compare share of voice across competing brands.

### Apply widget filters {#widget-filters}

Select **Add filter** within the widget builder to refine the data displayed in the widget.

Available filters depend on the selected metrics and widget configuration.

## Filter a custom view {#filter-view}

Use the filters at the top of a custom view to refine your analysis.

| Filter | Description |
|---|---|
| Brand | Select the brand you want to analyze. |
| Site | Select the website you want to analyze. |
| Platform | Select the AI platform. |
| Date Range | Select the reporting period. |

Select **Add filter** to apply additional filters supported by the widgets in the view.

>[!NOTE]
>
>The availability of additional filters depends on the live widgets included in the view. If none of the current widgets support additional filters, the Add filter option is unavailable.

## Add annotations {#annotations}

Annotations enable you to mark significant dates on the time-series charts in a custom view.

For example, you can add annotations for campaign launches or product changes to review performance trends alongside these events.

To add an annotation:

1. Open a custom view.
1. Select **Annotations**.
1. Select the date of the event.
1. Enter a label.
1. Optionally, enter a description.
1. Under **Applies to**, select one of the following:
    * **All brands:** Apply the annotation to all brands.
    * **Specific brands:** Apply the annotation to selected brands.
1. Select **Add**.
1. Select **Done**.

Annotations provide additional context when interpreting changes in time-series charts.

## Manage custom views {#manage}

From the Custom Views list, select the ellipsis (...) next to a view to access its available actions.

| Action | Description |
|---|---|
| View | Open the view to explore its metrics and visualizations. |
| Edit | Modify the view. |
| Duplicate | Create a copy of the view. |
| Export | Export the view. |
| Delete | Delete the view, where supported. |

>[!NOTE]
>
>Available actions may vary depending on the view. System-created views cannot be deleted.

### Edit a custom view {#edit}

Open a custom view and select **Edit view** to modify the view.

You can also access the Edit action from the Custom Views list.

### Duplicate a view {#duplicate}

To create a copy of an existing view:

1. Navigate to **Custom Views**.
1. Locate the view you want to duplicate.
1. Select the ellipsis (...) next to the view.
1. Select **Duplicate**.

Use the duplicated view as a starting point for your own dashboard.

### Add a view to favorites {#favorites}

Select the star icon next to a view to mark it as a favorite.

You can mark a view as a favorite from the Custom Views list or from within the view.

To access your favorite views, navigate to the **Favorites** tab.

Select the star icon again to remove a view from your favorites.

## Import and export views {#import-export}

Custom Views supports importing and exporting views.

To import a view, navigate to **Custom Views** and select **Import**.

To export a view, use either of the following options:

* Select the ellipsis (...) next to a view in the Custom Views list and select **Export**.
* Open a view and select **Export**.

## Custom Views in action {#in-action}

### Compare share of voice across competitors {#compare-share-of-voice}

Create a widget to compare share of voice across competing brands.

Configure the widget as follows:

| Configuration | Selection |
|---|---|
| Widget title | Share of Voice by Competitor |
| Metric | Share of Voice |
| Visualization | Vertical bar |
| Group by | Competitor |

Review the visualization in the Preview section and select **Save widget** to add it to your custom view.

![Build a new widget dialog configured to show Share of Voice by Competitor as a vertical bar chart](/help/dashboards/assets/custom-views-widget-share-of-voice.png)

![Custom view showing the Share of Voice by Competitor widget](/help/dashboards/assets/custom-views-share-of-voice-widget-added.png)
