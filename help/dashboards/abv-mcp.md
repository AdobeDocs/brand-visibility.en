---
title: Adobe Brand Visibility MCP
description: Learn how to use the Adobe Brand Visibility (ABV) Model Context Protocol (MCP) Server to access ABV insights from Ask ABV, CX Enterprise Coworker, and external AI assistants.
---

# Adobe Brand Visibility MCP {#abv-mcp}

The Adobe Brand Visibility (ABV) Model Context Protocol (MCP) Server brings Adobe Brand Visibility intelligence and capabilities directly into your preferred AI assistant.

Using natural language, you can:

* Understand how your brand appears in AI-generated answers.
* Analyze competitive performance and identify market opportunities.
* Understand how AI platforms represent your brand and which sources influence AI-generated answers.
* Build and refine your prompt monitoring strategy.
* Identify opportunities to improve AI visibility and deploy supported optimizations.
* Understand how AI bots and agents access your website and how AI platforms drive referral traffic.
* Upload documents, PDFs and images to provide additional context for your questions and combine your own information with Adobe Brand Visibility insights.

Responses use Adobe Brand Visibility data and, where applicable, include links back to relevant views within the product, so you can validate findings and continue your analysis.

>[!NOTE]
>
>Adobe Brand Visibility MCP is available only to paying ABV customers.

## Accessing Adobe Brand Visibility through conversational experiences {#conversational-experiences}

You can interact with Adobe Brand Visibility using natural language across multiple conversational experiences.

### Ask ABV {#ask-abv}

Ask ABV is the native conversational experience within Adobe Brand Visibility.

You can ask questions about your brand's AI visibility, investigate performance trends, explore competitive insights and identify opportunities to improve your brand's AI visibility without having to navigate individual dashboards.

Ask ABV also lets you upload documents, PDFs and images, so you can bring your own business context into the conversation and combine it with Adobe Brand Visibility intelligence.

**Getting started**

1. Sign in to Adobe Brand Visibility at [https://abv.adobe.com](https://abv.adobe.com).
1. Open **Ask ABV**.
1. Ask a question about your brand's AI visibility.
1. Optionally, upload a document, PDF or image to provide additional context for your question.
1. Ask follow-up questions to explore insights and refine your analysis.

For example:

*How has my brand's share of voice changed over the last four weeks, and which competitors have gained visibility?*

![Ask ABV conversation showing share of voice and brand visibility by brand](/help/dashboards/abv-mcp/assets/abv-mcp-ask-abv.png)

#### Work with your own documents and images {#work-with-your-own-documents-and-images}

Upload files directly into an Ask ABV conversation to provide additional context for your questions.

For example, you can upload:

* Marketing strategies and campaign briefs.
* Business priorities and product launch plans.
* Brand guidelines and product information.
* Performance reports and competitive research.
* Screenshots of AI-generated answers or other relevant information.

Ask ABV can use the information in your uploaded files alongside Adobe Brand Visibility data to help you investigate business questions and identify relevant opportunities.

### CX Enterprise Coworker {#cx-enterprise-coworker}

Adobe Brand Visibility integrates natively with CX Enterprise Coworker, so you can access Adobe Brand Visibility insights and supported actions directly within the Coworker experience.

You can also use Adobe Brand Visibility intelligence alongside other connected Adobe product capabilities to support cross-product workflows.

The Adobe Brand Visibility MCP Server integrates with the Coworker Gateway, and the default Coworker manifests include it. If your organization is enabled and uses the default configuration, you do not need to manually register, connect or configure the ABV MCP Server.

**Getting started**

1. Open CX Enterprise Coworker.
1. Start a conversation.
1. Ask a question about your brand's AI visibility.

For example:

*Using Adobe Brand Visibility, give me an executive summary of my brand's Brand Presence performance over the last four weeks.*

![CX Enterprise Coworker conversation showing a Brand Presence summary from Adobe Brand Visibility](/help/dashboards/abv-mcp/assets/abv-mcp-cx-enterprise-coworker.png)

>[!NOTE]
>
>Your existing product entitlements and user permissions govern access to Adobe Brand Visibility capabilities.

### External AI assistants {#external-ai-assistants}

You can connect Adobe Brand Visibility to compatible external AI assistants through the Adobe Brand Visibility MCP Server.

This lets you access Adobe Brand Visibility insights and supported actions within your preferred AI assistant and combine Adobe Brand Visibility intelligence with other connected applications and data sources.

For enterprise AI assistant deployments, an administrator may need to configure the connector centrally before individual users can connect using their Adobe accounts.

#### Compatible AI assistants {#compatible-ai-assistants}

You can connect the Adobe Brand Visibility MCP Server to the following applications:

* Anthropic Claude
* OpenAI ChatGPT
* Microsoft Copilot Studio
* Microsoft 365 Copilot
* GitHub Copilot
* Claude Code
* Cursor
* OpenAI Codex
* Gemini CLI

Other AI assistants that support remote MCP servers over Streamable HTTP with OAuth authentication may also be compatible.

External AI assistants require an initial connection and authentication setup. Supported capabilities may vary depending on the AI assistant, subscription plan, and administrator configuration.

## Choosing a conversational experience {#choosing-a-conversational-experience}

| | Ask ABV | CX Enterprise Coworker | External AI assistants |
|---|---|---|---|
| **Where you access it** | Within Adobe Brand Visibility | Within CX Enterprise Coworker | Within your preferred AI assistant |
| **Primary benefit** | Conversational analysis within ABV | Cross-product Adobe workflows | ABV intelligence within your existing workflows |
| **Setup required** | None | None for enabled organizations using default configurations | Initial MCP connection and authentication |
| **Access permissions** | Existing ABV permissions | Existing ABV permissions | Existing ABV permissions and client-specific controls |

## Connect your AI Assistant {#connect-your-ai-assistant}

This section describes how to connect external AI assistants to the Adobe Brand Visibility MCP Server.

If you use Ask ABV or CX Enterprise Coworker with the default configuration, you do not need to follow these connection instructions.

### Before you begin {#before-you-begin}

To use the Adobe Brand Visibility MCP Server, you need:

* Access to Adobe Brand Visibility ([https://abv.adobe.com](https://abv.adobe.com)) through your Adobe account.
* Access to a compatible AI assistant.
* Permission to configure custom connectors, where applicable.

The MCP Server only provides access to organizations and brands that you are already authorized to access within Adobe Brand Visibility.

In business and enterprise workspaces, an administrator may need to add the connector once for the organization. Each user then connects using their own Adobe account.

**Connection details**

| Configuration | Details |
|---|---|
| Server URL | `https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility` |
| Connection name | Adobe Brand Visibility |
| Connection type | Remote MCP Server |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.0 |
| Sign-in | Existing Adobe account |

Adobe hosts the server and makes it accessible over the public internet. You do not need to configure a firewall, VPN or IP allowlist.

The server supports automatic OAuth client registration. Most AI assistants do not require you to configure a client ID, client secret or API key.

Certain clients, such as Microsoft 365 Copilot federated connectors, require additional OAuth configuration.

>[!NOTE]
>
>The following connection instructions reflect each provider's documentation as of October 2026. Menu names, subscription requirements and supported functionality may change.

### Anthropic Claude {#anthropic-claude}

Supported plans: Free, Pro, Max, Team, and Enterprise. Free plans are limited to only one custom connector.

Once you configure the connector, you can use it across [claude.ai](http://claude.ai), Claude Desktop, Cowork and Claude mobile applications. You cannot add new connectors from mobile.

#### Individual plans — Free, Pro, and Max {#claude-individual-plans}

1. Navigate to **Customize** > **Connectors**.
1. Select **+ Add**, then **Add custom connector**.
1. Enter `Adobe Brand Visibility` as the connector name.
1. Enter the Adobe Brand Visibility MCP Server URL and select **Continue**.
1. Review the automatically detected authentication settings.
1. Select **Continue**, then **Add**.
1. Select **Connect** next to Adobe Brand Visibility.
1. Sign in using your Adobe account.

#### Team and Enterprise plans {#claude-team-and-enterprise-plans}

An authorized organization owner or administrator must first add the connector.

**Administrator setup**

1. Navigate to **Organization settings** > **Connectors**.
1. Select **Add** > **Custom** > **Web**.
1. Enter `Adobe Brand Visibility` as the connector name.
1. Enter the Adobe Brand Visibility MCP Server URL.
1. Review the detected authentication settings.
1. Under **Authentication**, select **Sign in when needed** (recommended) or **Sign in now**.
1. Leave **Request headers** empty.
1. Select **Add**.

**Individual user setup**

1. Navigate to **Customize** > **Connectors**.
1. Locate Adobe Brand Visibility.
1. Select **Connect**.
1. Sign in using your Adobe account.

**Using ABV in a conversation**

Select the **+** button in the chat input, open **Connectors** and enable Adobe Brand Visibility.

### OpenAI ChatGPT {#openai-chatgpt}

Supported plans: Plus, Pro, Business, Enterprise, and Edu, according to the October 2026 setup guide.

Supported surface: ChatGPT on the web.

Supported actions vary by subscription plan. Personal plans may support only read and fetch operations, while Business, Enterprise and Edu support additional actions that depend on administrator configuration.

#### Personal plans — Plus and Pro {#chatgpt-personal-plans}

1. Navigate to **Settings** > **Apps** > **Advanced settings**.
1. Enable **Developer mode**.
1. Return to **Settings** > **Apps** and select **Create**.
1. Enter the following configuration:
   * Name: `Adobe Brand Visibility`
   * Description: `Answers questions about brand visibility in AI-generated answers using Adobe Brand Visibility data.`
   * MCP Server URL: `https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility`
   * Authentication: **OAuth**
1. Confirm that you trust the connection.
1. Select **Create**.
1. Sign in using your Adobe account.

#### Business workspaces {#chatgpt-business-workspaces}

An authorized workspace administrator or owner must create and publish the connection.

1. Navigate to **Workspace settings** > **Apps** > **Create**.
1. Enable **Developer mode** when prompted.
1. Enter the connector name, description, server URL and OAuth authentication.
1. Select **Scan Tools**.
1. Authenticate using your Adobe account.
1. Select **Create**.
1. Test the draft connection in a new conversation.
1. Navigate to **Workspace settings** > **Apps** > **Drafts** and select **Publish**.

Workspace members can then locate Adobe Brand Visibility in their Apps settings and connect using their individual Adobe accounts.

#### Enterprise and Edu workspaces {#chatgpt-enterprise-and-edu-workspaces}

1. An administrator enables **Developer mode** under **Workspace settings** > **Permissions & Roles** > **Connected Data**.
1. Authorized users enable **Developer mode** in their personal settings.
1. Create the connection using the same configuration as Business workspaces.
1. An administrator publishes the connection from **Workspace settings** > **Apps** > **Drafts**.
1. Configure permitted actions and user access as appropriate.

>[!NOTE]
>
>**Administrator note**
>
>When new Adobe Brand Visibility MCP capabilities become available, administrators may need to refresh the published connection under **Workspace settings** > **Apps** > **Action control** > **Refresh**. Newly discovered actions may require explicit enablement.

**Using ABV in a conversation**

Start a new conversation and either select Adobe Brand Visibility from the tools menu or mention Adobe Brand Visibility directly in your message.

For follow-up questions requiring additional ABV data, either select or mention the connector again where necessary.

### Microsoft Copilot Studio {#microsoft-copilot-studio}

Microsoft Copilot Studio lets you build custom agents that use Adobe Brand Visibility data and supported actions. You can publish these agents to channels such as Microsoft Teams and Microsoft 365 Copilot.

**Prerequisites**

* Access to Microsoft Copilot Studio.
* Permission to edit an agent.
* Power Platform data policies that permit the connection.

**Setup**

1. Open your agent and navigate to **Tools**.
1. Select **Add a tool** > **New tool** > **Model Context Protocol**.
1. Enter the following:
   * Server name: `Adobe Brand Visibility`
   * Server description: `Provides insights into brand visibility in AI-generated answers, including mentions, citations, sentiment, share of voice, competitors, topics, agentic traffic, referral traffic, and tracked prompts.`
   * Server URL: `https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility`
1. Select **OAuth 2.0** as the authentication method.
1. Select **Dynamic discovery**.
1. Select **Create**, then **Next**.
1. Select **Create a new connection**.
1. Sign in using your Adobe account.
1. Select **Add to agent**.
1. Test the agent and publish it to your selected channels.

Administrators can disable capabilities that modify data if a read-only agent is required.

### Microsoft 365 Copilot {#microsoft-365-copilot}

Microsoft 365 administrators can make Adobe Brand Visibility available through a custom federated connector.

Federated connectors are designed for read-only access. If you require write actions, consider Microsoft Copilot Studio instead.

**Prerequisites**

* Global Administrator or AI Administrator permissions.
* Microsoft 365 Copilot licenses.
* Access to the Teams Developer Portal.
* OAuth configuration details from Adobe.

>[!NOTE]
>
>Contact your Adobe Customer Success Engineer before configuring this connection.

**Setup**

1. Open the Teams Developer Portal.
1. Navigate to **Tools** > **OAuth Client Registration** > **New OAuth connection**.
1. Enter the OAuth configuration provided by Adobe.
1. Save the configuration and copy the OAuth client registration ID.
1. In the Microsoft 365 admin center, navigate to **Copilot** > **Connectors** > **Gallery**.
1. Select **Create a new connector**.
1. Select **Connect to MCP server**.
1. Enter `Adobe Brand Visibility` as the display name and the ABV MCP Server URL as the base URL.
1. Enter the OAuth registration ID and save.
1. Use **Staged rollout** to test the connection before deploying it to all users.

### GitHub Copilot in Visual Studio Code {#github-copilot-vscode}

**Prerequisites:** A recent version of Visual Studio Code with GitHub Copilot authenticated.

1. Open the Command Palette.
1. Run **MCP: Add Server**.
1. Select **HTTP**.
1. Enter the ABV MCP Server URL.
1. Enter `adobe-brand-visibility` as the server name.
1. Select **Global** or **Workspace** configuration.
1. Trust and start the server when prompted.
1. Sign in using your Adobe account.
1. Open Copilot Chat in Agent mode and verify that Adobe Brand Visibility appears in the tools list.

Alternatively, add the following configuration to your workspace's `.vscode/mcp.json` file:

```json
{
  "servers": {
    "adobe-brand-visibility": {
      "type": "http",
      "url": "https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility"
    }
  }
}
```

### GitHub Copilot app {#github-copilot-app}

1. Navigate to **Customize** > **MCP** > **Add custom server**.
1. Select **HTTPS**.
1. Enter `Adobe Brand Visibility` as the title.
1. Enter the Adobe Brand Visibility MCP Server URL.
1. Select **Save**.
1. Sign in using your Adobe account when prompted.

To use the connector in a conversation, type `/` and select **Adobe Brand Visibility**.

### Claude Code {#claude-code}

Run the following command in your terminal:

```
claude mcp add --transport http adobe-brand-visibility https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility
```

Add `--scope user` to make the connection available across all projects.

Start Claude Code, enter `/mcp`, select `adobe-brand-visibility` and choose **Authenticate** to sign in using your Adobe account.

### Cursor {#cursor}

Navigate to **Cursor Settings** > **MCP** > **Add new MCP server**.

Alternatively, add the following configuration to `~/.cursor/mcp.json` for all projects or `.cursor/mcp.json` for a specific project:

```json
{
  "mcpServers": {
    "adobe-brand-visibility": {
      "url": "https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility"
    }
  }
}
```

Select **Connect** or **Needs login** next to the server and authenticate using your Adobe account.

### OpenAI Codex {#openai-codex}

Run the following commands:

```
codex mcp add adobe-brand-visibility --url https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility
codex mcp login adobe-brand-visibility
```

Alternatively, in the Codex desktop application, navigate to **Settings** > **MCP servers** > **Add server**, select **Streamable HTTP**, and enter the ABV MCP Server URL.

### Gemini CLI {#gemini-cli}

Run the following command:

```
gemini mcp add --transport http --scope user adobe-brand-visibility https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility
```

Start Gemini CLI and run:

```
/mcp auth adobe-brand-visibility
```

Authenticate using your Adobe account and use `/mcp` to verify the connection.

Alternatively, configure the server in `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "adobe-brand-visibility": {
      "httpUrl": "https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility"
    }
  }
}
```

### Other MCP-compatible AI assistants {#other-mcp-compatible-ai-assistants}

To connect:

1. Locate the option to add a custom connector MCP server, or tool.
1. Enter the Adobe Brand Visibility MCP Server URL.
1. Select OAuth authentication or use the automatically detected settings.
1. Sign in using your Adobe account.

AI assistants that only support locally installed MCP servers cannot connect directly to the Adobe Brand Visibility MCP Server.

### Verify your connection {#verify-your-connection}

After connecting Adobe Brand Visibility to your AI assistant, start a conversation with the connector enabled and ask:

*Using Adobe Brand Visibility, which organizations and brands do I have access to?*

The assistant should return the organizations and brands that you are authorized to access.
