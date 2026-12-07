# Azure Function App Infrastructure - Runtime and Temporary Storage

Costa Rica

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-12-06

----------

This repository contains two historical infrastructure configurations for
investigating temporary-file activity in Azure Functions. They are learning
examples, not a proven benchmark or a production-ready deployment.

> **Before deployment:** Both Terraform examples configure .NET 6 with
> `FUNCTIONS_WORKER_RUNTIME=dotnet`. Support for the .NET in-process model ended
> November 10, 2026. Migrate the application and configuration to a supported
> .NET isolated worker version before use. The repository does not include
> function application code or a ready-to-run load test. See
> [Microsoft's migration guide](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model).

## Scenarios

1. [Writable deployment scenario](./scenario1-high-decay): a historical
   configuration with an extracted package and `Information` host logging.
2. [Mounted-package scenario](./scenario2-optimized): a historical configuration
   with a read-only application package and `Warning` host logging.

Running from a package makes `wwwroot` read-only. It does **not** disable
temporary storage or guarantee less local buffering, stable disk use, or a
specific performance improvement. Behavior depends on the application, runtime,
hosting plan, workload, and telemetry configuration. See
[package-based deployment](https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push)
and [Functions monitoring](https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring).

## How to Compare Results

1. Supply a supported function application and a test workload; use equivalent
   code, hosting plans, versions, regions, and load for both runs.
2. Change one documented factor at a time and record all settings.
3. Measure application-created temporary files, available disk, latency, errors,
   and telemetry volume over the same observation period.
4. Test failure and cleanup paths. Treat temporary storage as ephemeral and
   explicitly clean up files created by the application.
5. Review the operational and security implications before applying any
   configuration to production.

## Deployment Approaches

- [Visual Studio Code deployment example](./_deployment-options/VS-deployment-extension-manual-approach.md)
- [Azure DevOps writable pipeline](./_deployment-options/az-functionapps-cicd-pipeline-template-writable.yml)
- [Azure DevOps package pipeline](./_deployment-options/az-functionapps-cicd-pipeline-template-optimized.yml)

Deployment behavior differs by hosting plan. In particular, Flex Consumption
manages package deployment and must not set `WEBSITE_RUN_FROM_PACKAGE`; see
Microsoft's [hosting-plan-specific deployment guidance](https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push).

The samples include `WEBSITE_ENABLE_TEMP_ACCESS` and
`WEBSITE_DISABLE_SCM_SEPARATION`; do not rely on the former as a supported
temporary-file switch. Microsoft describes disabling SCM separation as a legacy
mode that is no longer fully supported. The sample Application Insights
resource's `sampling_percentage` does not prove that the Functions host sends
exactly that percentage of all telemetry; verify actual source and ingestion
sampling and preserve sufficient diagnostic signal.

The Terraform examples also require security and cost review, including SQL
network access, Key Vault configuration, and Terraform state handling. No live
deployment or load-test result is established by this documentation.

## References

- [Azure Functions hosting options](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale)
- [Azure Functions monitoring](https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring)
- [App Service app settings](https://learn.microsoft.com/en-us/azure/app-service/reference-app-settings)
- [Application Insights sampling](https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-sampling)
- [Azure Functions temporary storage and deployment](https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push)


<!-- START BADGE -->
<div align="center">
  <img src="https://img.shields.io/badge/Total%20views-1325-limegreen" alt="Total views">
  <p>Refresh Date: 2025-10-01</p>
</div>
<!-- END BADGE -->
