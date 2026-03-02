# Microsoft365DSC Telemetry

## Overview

Telemetry in Microsoft365DSC is **disabled by default**. No data is collected or transmitted unless you explicitly enable it. When enabled, anonymous usage data is sent to an Azure Application Insights instance to help the team understand how the module is being used and to prioritise improvements.

This document describes:

- What data is collected
- Where data is sent
- How to opt in or opt out
- How to redirect telemetry to a self-hosted back end

---

## What Data Is Collected

All telemetry events are structured as key/value dictionaries sent to Azure Application Insights as **custom events**. No credentials, configuration values, secret material, or personal data are captured. The following categories of metadata are collected.

### Operation Context

| Field | Description |
|-------|-------------|
| `Resource` | The DSC resource name that generated the event (e.g. `AADConditionalAccessPolicy`) |
| `Method` | The function that generated the event (e.g. `Get-TargetResource`, `Export-TargetResource`) |
| `Workload` | High-level workload name derived from the resource prefix (e.g. `Exchange Online`, `Teams`) |
| `ConnectionMode` | Authentication method used (e.g. `Credential`, `ServicePrincipalWithSecret`) — never the credential values |
| `Tenant` | The tenant domain or Tenant ID of the target Microsoft 365 tenant |
| `ProjectName` | Optional user-supplied project label |

### Environment Information

| Field | Description |
|-------|-------------|
| `M365DSCVersion` | Version of the Microsoft365DSC module |
| `PSMainVersion` | Major.Minor PowerShell version |
| `PSVersion` | Full PowerShell version string |
| `PSEdition` | PowerShell edition (`Desktop` or `Core`) |
| `PSBuildVersion` | Windows PowerShell build version (when applicable) |
| `PSCLRVersion` | .NET CLR version (when applicable) |
| `M365DSCOSVersion` | Operating system caption (e.g. `Windows Server 2022 Datacenter`) |
| `PowerShellAgent` | Host environment (e.g. `Console`, `ISE`, `Windows Terminal`, `Azure DevOPS`, `Azure Function`, `Cloud Shell`) |

### LCM Configuration (when run as Administrator)

| Field | Description |
|-------|-------------|
| `LCMConfigurationMode` | DSC LCM mode (`ApplyAndMonitor`, `ApplyAndAutoCorrect`, `ApplyOnly`) |
| `LCMConfigurationModeFrequencyMins` | How often the LCM checks for drift |
| `LCMRefreshMode` | LCM refresh mode (`Push` or `Pull`) |
| `LCMState` | Current LCM state |
| `LCMStateDetail` | Human-readable LCM state detail |
| `LCMUsesPartialConfigurations` | Whether partial configurations are configured |
| `LCMCertificateConfigured` | Whether a certificate is configured for LCM encryption |

### Session Tracking

| Field | Description |
|-------|-------------|
| `M365DSCTelemetryEventId` | Random GUID assigned to each event for deduplication; not tied to any user identity |
| `M365DSCExecutionContextId` | PowerShell host instance ID that groups events from the same session |
| `ResourceInstancesCount` | Running count of resources evaluated in the current session |
| `M365DSCOperationTotalTime` | Elapsed time (seconds) since the first resource was evaluated in the session |

### Export Events

When an export operation completes (`ExportCompleted` event type), the following additional fields are included:

| Field | Description |
|-------|-------------|
| `ExportedResourceInstancesCount` | Total number of resource instances exported |
| `ExportedResourceTypes` | List of resource types that were exported |
| `ExportedResourceTypesCount` | Number of distinct resource types exported |
| `ExportedContentSize` | Approximate size of the exported configuration |

### Role Information (optional, captured when credentials are available)

If the connection mode allows it, the roles assigned to the authenticated identity are captured as a comma-separated string in `M365DSCCurrentRoles`. This contains role display names and scope IDs only — no passwords, tokens, or sensitive values.

---

## Where Data Is Sent

By default, when telemetry is enabled, events are sent to a Microsoft-owned Azure Application Insights resource using the built-in instrumentation key (`e670af5d-fd30-4407-a796-8ad30491ea7a`). This key is used solely for improving the Microsoft365DSC project.

You can override the destination at any time — see [Redirecting to a Custom Back End](#redirecting-to-a-custom-back-end) below.

---

## Enabling and Disabling Telemetry

Telemetry state is stored as a **per-machine** environment variable (`M365DSCTelemetryEnabled`). All commands must be run once on every machine where Microsoft365DSC executes.

### Opt In

```powershell
Set-M365DSCTelemetryOption -Enabled $true
```

### Opt Out

```powershell
Set-M365DSCTelemetryOption -Enabled $false
```

### Check Current Setting

```powershell
Get-M365DSCTelemetryOption
```

---

## Redirecting to a Custom Back End

You can capture Microsoft365DSC telemetry in your own Azure Application Insights instance — or any compatible OpenTelemetry/Application Insights endpoint — without sending any data to Microsoft.

### Option 1 — Azure Application Insights (Instrumentation Key)

1. Create an Azure Application Insights resource in your Azure subscription.
2. Copy the **Instrumentation Key** from the resource's Overview blade.
3. Run:

```powershell
Set-M365DSCTelemetryOption -Enabled $true -InstrumentationKey '<your-key>'
```

### Option 2 — Azure Application Insights (Connection String, recommended)

Connection strings include the ingestion endpoint and are more resilient to regional changes. Use this approach for new deployments.

1. Create an Azure Application Insights resource.
2. Copy the **Connection String** from the resource's Overview blade (format: `InstrumentationKey=...;IngestionEndpoint=...`).
3. Run:

```powershell
Set-M365DSCTelemetryOption -Enabled $true `
    -ConnectionString 'InstrumentationKey=<key>;IngestionEndpoint=https://<region>.in.applicationinsights.azure.com/'
```

### Option 3 — Self-Hosted OpenTelemetry Back End

You can send telemetry to any HTTP endpoint that is compatible with the Azure Monitor ingestion protocol. Examples include:

- A self-hosted [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) with an Azure Monitor exporter
- A custom HTTP listener that accepts Application Insights payloads

#### Requirements for a compatible back end

Microsoft365DSC uses the `Microsoft.ApplicationInsights` .NET SDK to send telemetry. The SDK posts JSON payloads to an HTTP(S) endpoint. Your back end must:

1. **Accept HTTPS POST requests** at the path `/v2/track` (or the path configured in your connection string).
2. **Parse Application Insights envelope JSON** — each request body is a JSON array of envelope objects. Each envelope has the following top-level structure:

   ```json
   {
     "name": "Microsoft.ApplicationInsights.<ikey>.Event",
     "time": "<ISO-8601 timestamp>",
     "iKey": "<instrumentation key>",
     "tags": { ... },
     "data": {
       "baseType": "EventData",
       "baseData": {
         "ver": 2,
         "name": "<event name>",
         "properties": { "<key>": "<value>", ... },
         "measurements": { "<key>": <number>, ... }
       }
     }
   }
   ```

3. **Return HTTP 200** with an empty or `{"itemsReceived":1,"itemsAccepted":1,"errors":[]}` body on success. The SDK will retry on non-200 responses.
4. **Support TLS 1.2 or higher** — the SDK enforces modern TLS.

#### Configuring the endpoint via connection string

To point the SDK at your own host:

```powershell
Set-M365DSCTelemetryOption -Enabled $true `
    -ConnectionString 'InstrumentationKey=00000000-0000-0000-0000-000000000000;IngestionEndpoint=https://telemetry.contoso.com/'
```

Replace `telemetry.contoso.com` with your server's hostname. The SDK will POST to `https://telemetry.contoso.com/v2/track`.

#### Tagging events with a project name

You can label all events from a particular deployment with a custom project name. This appears in `customDimensions.ProjectName` on every event:

```powershell
Set-M365DSCTelemetryOption -Enabled $true `
    -ConnectionString '<your-connection-string>' `
    -ProjectName 'Contoso-M365-Baseline'
```

---

## Environment Variables Reference

The following machine-level environment variables control telemetry behaviour. They are set automatically by `Set-M365DSCTelemetryOption` but can also be configured through Group Policy, MDM, or CI/CD pipeline variables.

| Variable | Type | Description |
|----------|------|-------------|
| `M365DSCTelemetryEnabled` | Boolean (`True`/`False`) | Master on/off switch. **Must be explicitly set to `True` to enable telemetry.** |
| `M365DSCTelemetryInstrumentationKey` | String | Overrides the built-in Microsoft instrumentation key |
| `M365DSCTelemetryConnectionString` | String | Full Application Insights connection string; takes precedence over the instrumentation key |
| `M365DSCTelemetryProjectName` | String | Optional project label attached to every event |

---

## Privacy and Data Governance

- Telemetry is **opt-in** — no data leaves the machine until `M365DSCTelemetryEnabled` is explicitly set to `True`.
- No passwords, tokens, certificate private keys, or configuration payloads are ever captured.
- Tenant domain names and Tenant IDs are captured when telemetry is enabled, to allow per-tenant usage analysis. If this is unacceptable, either disable telemetry or redirect it to your own back end.
- The Microsoft-operated Application Insights instance is governed by the [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement).
