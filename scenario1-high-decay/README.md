# Scenario 1 - Writable Deployment with Higher Logging

Costa Rica

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-12-06

----------

This historical configuration is intended for a controlled comparison of
deployment and logging choices. It does not establish a guaranteed rate of
temporary-file accumulation, disk exhaustion, or cleanup after a restart.

> **Runtime warning:** The Terraform configures .NET 6 and the .NET in-process
> Functions worker, whose support ended November 10, 2026. Migrate the app and
> settings to a supported isolated worker before deployment. See the
> [Microsoft migration guide](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model).
> No function application code or load generator is included in this repository.

## Infrastructure Setup

The historical Terraform uses a Windows P1v3 App Service plan, configures
`WEBSITE_RUN_FROM_PACKAGE=0`, selects an `Information` host log level, and
sets the Application Insights resource's `sampling_percentage` to `100`.
Review the actual [Terraform configuration](./terraform-infrastructure/main.tf)
and all prerequisites before running it.

The configured `WEBSITE_ENABLE_TEMP_ACCESS` value is not a documented switch
to enable or disable operating-system temporary storage. SCM separation is
independent of function code and temp-file cleanup. Resource-level sampling
does not guarantee that all telemetry is collected; Functions host and SDK
sampling must be evaluated separately.

## Deployment Instructions

The [Terraform guide](./terraform-infrastructure/README.md) describes the
historical infrastructure workflow; it needs the runtime migration described
above. Review SQL networking, Key Vault, and Terraform state before use.
Provide and deploy your own supported test application using
[Azure Functions deployment guidance](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies).

## Testing

Use the same application, plan, region, duration, and load as the comparison
scenario. Measure temp files, available disk, errors, latency, and telemetry.
Include failures and explicit file-cleanup paths. Do not assume exhaustion
within a fixed period or that a restart frees a particular amount of space.

## Monitoring

Use supported [Functions monitoring](https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring),
Application Insights, Azure Monitor, and Kudu where available for the selected
hosting plan. Verify that diagnostic settings provide the signal required.


<!-- START BADGE -->
<div align="center">
  <img src="https://img.shields.io/badge/Total%20views-1325-limegreen" alt="Total views">
  <p>Refresh Date: 2025-10-01</p>
</div>
<!-- END BADGE -->
