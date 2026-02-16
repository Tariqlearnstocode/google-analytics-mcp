# Google Analytics MCP Server (Enhanced Fork)

A fork of [googleanalytics/google-analytics-mcp](https://github.com/googleanalytics/google-analytics-mcp) that adds **write capabilities** to the official read-only server.

The official Google Analytics MCP server only supports reading data — you can run reports and view property info, but you can't manage your GA4 configuration. This fork adds the ability to create custom dimensions programmatically, so you don't have to manually register each event parameter in the GA4 UI.

## What's different from the official server

| Capability | Official | This Fork |
|---|---|---|
| Run reports | Yes | Yes |
| Run realtime reports | Yes | Yes |
| View account/property info | Yes | Yes |
| View custom dimensions | Yes | Yes |
| **Create custom dimensions** | No | **Yes** |

## Tools

### Retrieve account and property information

- `get_account_summaries`: Retrieves information about the user's Google Analytics accounts and properties.
- `get_property_details`: Returns details about a property.
- `list_google_ads_links`: Returns a list of links to Google Ads accounts for a property.

### Run core reports

- `run_report`: Runs a Google Analytics report using the Data API.
- `get_custom_dimensions_and_metrics`: Retrieves the custom dimensions and metrics for a specific property.

### Run realtime reports

- `run_realtime_report`: Runs a Google Analytics realtime report using the Data API.

### Manage custom dimensions (new)

- `create_custom_dimension`: Creates a custom dimension for a GA4 property. Supports EVENT, USER, and ITEM scopes.

This is useful when you're sending custom event parameters (like `tool`, `location`, `risk`, etc.) via gtag and need to register them as custom dimensions so GA4 retains the data in reports.

## Setup

### 1. Install pipx

[Install pipx](https://pipx.pypa.io/stable/#install-pipx) if you don't have it.

### 2. Install this fork

```shell
pipx install git+https://github.com/Tariqlearnstocode/google-analytics-mcp.git
```

### 3. Enable APIs in your Google Cloud project

- [Google Analytics Admin API](https://console.cloud.google.com/apis/library/analyticsadmin.googleapis.com)
- [Google Analytics Data API](https://console.cloud.google.com/apis/library/analyticsdata.googleapis.com)

### 4. Configure credentials

Set up [Application Default Credentials (ADC)](https://cloud.google.com/docs/authentication/provide-credentials-adc) using `gcloud`. The credentials must include both **read and edit** scopes to use the write tools.

Download your OAuth client JSON from the Google Cloud console, then run:

```shell
gcloud auth application-default login \
  --client-id-file=YOUR_CLIENT_JSON_FILE \
  --scopes=https://www.googleapis.com/auth/analytics.readonly,https://www.googleapis.com/auth/analytics.edit,https://www.googleapis.com/auth/cloud-platform
```

If you only need read-only access (reports, property info), you can omit `analytics.edit`.

Copy the credentials file path from the output:

```
Credentials saved to file: [PATH_TO_CREDENTIALS_JSON]
```

### 5. Add to your MCP config

Works with any MCP client — Claude Code, Gemini CLI, Cursor, etc.

**Claude Code** (`.mcp.json` in your project root):

```json
{
  "mcpServers": {
    "analytics-mcp": {
      "command": "analytics-mcp",
      "args": [],
      "env": {
        "GOOGLE_APPLICATION_CREDENTIALS": "PATH_TO_CREDENTIALS_JSON",
        "GOOGLE_PROJECT_ID": "YOUR_PROJECT_ID"
      }
    }
  }
}
```

**Gemini CLI** (`~/.gemini/settings.json`):

```json
{
  "mcpServers": {
    "analytics-mcp": {
      "command": "pipx",
      "args": ["run", "analytics-mcp"],
      "env": {
        "GOOGLE_APPLICATION_CREDENTIALS": "PATH_TO_CREDENTIALS_JSON",
        "GOOGLE_PROJECT_ID": "YOUR_PROJECT_ID"
      }
    }
  }
}
```

Replace `PATH_TO_CREDENTIALS_JSON` and `YOUR_PROJECT_ID` with your values.

## Example prompts

```
What can the analytics-mcp server do?
```

```
What are the most popular events in my GA4 property in the last 30 days?
```

```
Create a custom dimension called "tool" with event scope for my property
```

```
What custom dimensions are registered on my property?
```

## Upstream

This fork stays in sync with [googleanalytics/google-analytics-mcp](https://github.com/googleanalytics/google-analytics-mcp). All original tools and functionality are preserved.
