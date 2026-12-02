---
title: Adobe Commerce Integration
description: Learn how to connect Adobe Commerce Cloud or on-premises, [!DNL Adobe Commerce as a Cloud Service], Adobe Commerce Optimizer, or a third-party catalog to [!DNL Adobe Brand Visibility].
role: Admin, User
recommendations: noCatalog
---

# Connect your commerce catalog to [!DNL Adobe Brand Visibility]

Connect a commerce catalog to [!DNL Adobe Brand Visibility] so you can review catalog opportunities and manage approved optimizations. The connection steps depend on where your catalog is managed.

## Choose a connection path

Use the task that matches your catalog source:

[!DNL Adobe Commerce] on cloud infrastructure or on-premises catalog, an [!DNL Adobe Commerce Optimizer] catalog, or a third-party catalog ingested into [!DNL Adobe Commerce Optimizer] 

- [[!DNL Adobe Commerce Cloud] or an on-premises deployment or [!DNL Adobe Commerce as a Cloud Service]](#connect-your-adobe-commerce-cloud-or-on-premises-catalog)
- [[!DNL Adobe Commerce Optimizer]](#connect-your-adobe-commerce-optimizer-or-third-party-commerce-catalog)
- [Third-party commerce platform](https://experienceleague.adobe.com/en/docs/commerce/abv-integration/third-party-commerce/third-party-commerce)

## Common prerequisites

Before you connect a catalog, confirm the following:

- Your organization is provisioned for [!DNL Adobe Brand Visibility].
- You know which brand and store view to connect, including the storefront URL.
- Catalog and storefront data are accessible through the selected commerce architecture.
- You know whether you are configuring a sandbox or production environment, and the catalog and [!DNL Adobe Brand Visibility] use the intended environment.
- A Commerce administrator can provide architecture-specific access details. For [!DNL Adobe Commerce Optimizer], coordinate with your Technical Account Manager to complete the tenant connection.

## Connect your Adobe Commerce Cloud or on-premises or [!DNL Adobe Commerce as a Cloud Service] catalog {#connect-your-adobe-commerce-cloud-or-on-premises-catalog}

Configure a store view connection so [!DNL Adobe Brand Visibility] can access your [!DNL Adobe Commerce] catalog. Have the store view URL, environment ID, website code, store code, and store view code ready.

1. In [!DNL Adobe Brand Visibility], on the left rail, go to **[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**.
1. Find the brand that you want to configure, then click its pencil icon.

   ![Brand card in Brands management with the pencil edit icon highlighted](assets/brand-management-edit-icon.png)

1. Click **[!UICONTROL Manage connections]**.
1. Select the **[!UICONTROL Commerce]** tab, then click **[!UICONTROL Add Store View]**.

   ![Commerce configuration form with required Store View URL, Environment ID, Website Code, Store Code, and Store View Code fields](assets/abv-commerce-paas-config.png)

1. Enter the required **[!UICONTROL Store View URL]**.

   Use the URL for the store view. Include any locale or path prefix, such as `https://brand.example.com/fr/`.

1. Enter the required **[!UICONTROL Environment ID]**, which identifies the [!DNL Adobe Commerce] environment that [!DNL Adobe Brand Visibility] connects to.

1. Enter the required **[!UICONTROL Website Code]**, **[!UICONTROL Store Code]**, and **[!UICONTROL Store View Code]**.

   Use the codes for the website, store, and store view that you want to connect.

1. If needed, enter the **[!UICONTROL Host Name]** for your [!DNL Adobe Commerce] instance.

1. If needed, enter the **[!UICONTROL Adobe Commerce Endpoint]**, which is the URL of your [!DNL Adobe Commerce] instance.

1. Enter the **[!UICONTROL API Key]** used to authenticate requests to [!DNL Adobe Commerce] APIs.

   To copy the key, click **[!UICONTROL Copy]**.

1. Click **[!UICONTROL Save]**.

### Field descriptions {#commerce-connection-fields}

| Field | Description |
| --- | --- |
| [!UICONTROL Store View URL] | Required. URL corresponding to the store view, including any locale or path prefix. |
| [!UICONTROL Environment ID] | Required. Unique identifier for the [!DNL Adobe Commerce] environment that the connection accesses. |
| [!UICONTROL Website Code] | Required. Code for the [!DNL Adobe Commerce] website. |
| [!UICONTROL Store Code] | Required. Code for the [!DNL Adobe Commerce] store. |
| [!UICONTROL Store View Code] | Required. Code for the [!DNL Adobe Commerce] store view. |
| [!UICONTROL Host Name] | Host name of your [!DNL Adobe Commerce] instance. |
| [!UICONTROL Adobe Commerce Endpoint] | URL of your [!DNL Adobe Commerce] instance. |
| [!UICONTROL API Key] | Authentication key used to access [!DNL Adobe Commerce] APIs. |

To remove a store view configuration, open its entry and click **[!UICONTROL Delete]**.

### Confirm tenant and environment readiness

- Verify that connected **sandbox** projects are not mixed with **production** Commerce data, unless  this is intentional.
- Align **user roles** in Experience Cloud and Commerce so the people who approve deploy actions have the right permissions on both sides.

Approved catalog enrichments are applied directly to your [!DNL Adobe Commerce] catalog. Optimize at Edge delivers PDP optimizations to AI agents at the storefront.

## Connect your Adobe Commerce Optimizer or third-party commerce catalog

First open the Commerce configuration and add a store view. Then follow the tab that matches your catalog source. For third-party commerce, the third-party platform remains the source of truth, and [!DNL Adobe Commerce Optimizer] provides the intermediary catalog used by [!DNL Adobe Brand Visibility].

## Open the Commerce configuration {#open-commerce-configuration}

Use these steps for [!DNL Adobe Commerce Optimizer].

1. In [!DNL Adobe Brand Visibility], on the left rail, go to **[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**.
1. Find the brand that you want to configure, then click its pencil icon.

   ![Brand card in Brands management with the pencil edit icon highlighted](assets/brand-management-edit-icon.png)

1. Click **[!UICONTROL Manage connections]**.
1. Select the **[!UICONTROL Commerce]** tab, then click **[!UICONTROL Add Store View]**.

   ![Commerce Configuration](assets/abv-commerce-config.png)

1. Enter the **[!UICONTROL Store View URL]** (required).

    Use the storefront URL for that store view, including any locale or path prefix (for example, `https://brand.example.com/` or `https://brand.example.com/fr/`).

1. Enter the **[!UICONTROL Environment ID]** or **[!UICONTROL Tenant ID]** (required), which identifies the [!DNL Adobe Commerce] on Cloud or on-premises environment or [!DNL Adobe Commerce as a Cloud Service] that [!DNL Adobe Brand Visibility] should connect to.
1. Optional: Set a maximum character count for product names or descriptions by selecting either or both **[!UICONTROL Limit maximum characters for product name]** and **[!UICONTROL Limit maximum characters for product description]**, then entering the limits.

1. Click **[!UICONTROL Save]** to store the configuration.

After you save, wait for any **initial sync** or validation job to complete before relying on catalog or audit results for that store view.

To remove a store view configuration, open that entry and click **[!UICONTROL Delete]**.

### Field descriptions

| Field | Description |
| --- | --- |
| [!UICONTROL Store View URL] | Public URL of the store view [!DNL Adobe Brand Visibility] should treat as in scope for catalog and audit workflows. |
| [!UICONTROL Environment ID] | Unique identifier for the [!DNL Adobe Commerce] environment that the connection accesses. |
| Product name character limit | Optional maximum character count for generated product name suggestions. |
| Product description character limit | Optional maximum character count for generated product description suggestions. |

### Confirm tenant and environment readiness

- Verify that connected **sandbox** projects are not mixed with **production** Commerce data, unless  this is intentional.
- Align **user roles** in Experience Cloud and Commerce so the people who approve deploy actions have the right permissions on both sides.

1. Confirm that the catalog is available and synchronized in [!DNL Adobe Commerce Optimizer].
1. Enter the **[!UICONTROL Store View URL]** for the storefront and click **[!UICONTROL Save]**.
1. Work with your Technical Account Manager to connect the [!DNL Adobe Commerce Optimizer] catalog to your [!DNL Adobe Brand Visibility] tenant, then verify that catalog and storefront data are available.

Approved catalog enrichments are stored in [!DNL Adobe Commerce Optimizer] as a layer. Optimize at Edge delivers PDP optimizations to AI agents at the storefront.

## Next steps

After you connect your [!DNL Adobe Commerce] on Cloud or on-premises, [!DNL Adobe Commerce as a Cloud Service], [!DNL Adobe Commerce Optimizer], or a third-party catalog to [!DNL Adobe Brand Visibility] you can unlock the catalog and product page listing opportunities.

- [Catalog enrichment opportunity](./opportunities/enrich-product-catalog.md)
- [Product details page opportunity](./opportunities/enrich-product-detail-pages.md)
