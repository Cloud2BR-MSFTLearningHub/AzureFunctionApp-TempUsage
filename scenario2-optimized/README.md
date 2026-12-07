# Scenario 2 - Mounted-Package Deployment

Costa Rica

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-12-06

----------

This historical configuration demonstrates a read-only application package and
different logging settings. It does not guarantee negligible temp files, stable
disk usage, lower latency, or that restarts will not be needed.

> **Runtime warning:** The Terraform configures .NET 6 and the .NET in-process
> Functions worker, whose support ended November 10, 2026. Migrate the app and
> settings to a supported isolated worker before deployment. See the
> [Microsoft migration guide](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model).
> No function application code or load generator is included in this repository.

## Infrastructure Setup

The Windows P1v3 sample configures `WEBSITE_RUN_FROM_PACKAGE=1` and a `Warning`
host log level. The package makes application content under `wwwroot` read-only,
but the application and platform can still use temporary storage. Package
settings differ by plan; Flex Consumption must not set
`WEBSITE_RUN_FROM_PACKAGE`. See
[package-based deployment](https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push).

The sample also sets `WEBSITE_DISABLE_SCM_SEPARATION=true`. Microsoft describes
this as a legacy mode that is no longer fully supported; do not adopt it as a
performance recommendation. `WEBSITE_ENABLE_TEMP_ACCESS=false` is not a
documented way to prevent an app from creating temp files.

The Application Insights resource's `sampling_percentage=5` does not guarantee
that exactly 5% of all application telemetry is sent or retained. Confirm
source-level and ingestion sampling and preserve diagnostics appropriate for
the workload; see [Functions monitoring](https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring).

## Deployment Instructions

The [Terraform guide](./terraform-infrastructure/README.md) describes the
historical infrastructure workflow; it needs the runtime migration described
above. Review SQL networking, Key Vault, and Terraform state before use.
Provide and deploy your own supported test application using
[Azure Functions deployment guidance](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies).

## Testing

Use the same application, plan, region, duration, and load as the comparison
scenario. Measure temp files, available disk, errors, latency, and telemetry.
Include failure and cleanup paths; compare actual observations rather than
assuming a result.

## Monitoring

Use supported [Functions monitoring](https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring),
Application Insights, Azure Monitor, and Kudu where available for the selected
hosting plan. Avoid reducing logging so far that incidents cannot be diagnosed.


<!-- START BADGE -->
<div align="center">
  <img src="https://img.shields.io/badge/Total%20views-1325-limegreen" alt="Total views">
  <p>Refresh Date: 2025-10-01</p>
</div>
<!-- END BADGE -->
