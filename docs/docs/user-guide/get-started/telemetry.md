By default, Microsoft365DSC telemetry is **disabled**. No data is sent anywhere unless you explicitly opt in. When enabled, telemetry is sent to Microsoft using Azure Application Insights to help the team improve the solution in a pro-active manner. The data captured includes information about what operations are being called, any errors encountered, authentication types used, PowerShell version, and similar usage metadata. No credentials, personal data, or configuration values are captured.

For a full description of what data is collected and how to configure a custom telemetry back end, see the [Telemetry.md](https://github.com/microsoft/Microsoft365DSC/blob/dev/Telemetry.md) reference document in the repository root.

## Telemetry Configuration

### Opting In

Telemetry is disabled by default. To opt in and send usage data back to Microsoft, run the [Set-M365DSCTelemetryOption](../cmdlets/Set-M365DSCTelemetryOption.md) PowerShell command:

```PowerShell
Set-M365DSCTelemetryOption -Enabled $true
```

### Opting Out

If you have previously enabled telemetry and wish to disable it, run:

```PowerShell
Set-M365DSCTelemetryOption -Enabled $false
```

**Note**: This is a ***per machine*** setting. Therefore, if you are executing Microsoft365DSC on different systems within your organization, this command will have to be executed on each system.

## Custom Telemetry Store

Organizations can also decide to capture telemetry from Microsoft365DSC using their own Application Insights account (without sending any data back to Microsoft). The **Set-M365DSCTelemetryOption** cmdlet lets you specify what Application Insights account you wish to send telemetry back to using the **-InstrumentationKey** or **-ConnectionString** parameter.

<figure markdown>
  ![Configuring a custom telemetry store](../../Images/CustomTelemetryStore.png)
  <figcaption>Configuring a custom telemetry store</figcaption>
</figure>

Users can also specify a custom name for their solution using the **-ProjectName** parameter. This will ensure that every telemetry reported back to the Application Insights account gets tagged with the project name under **customDimensions.ProjectName**.
