# 0.12.0 (Dec 15, 2026)
* Event sources from capabilities can now set batching window, parallelization, retry limit, record age, batch splitting, partial batch responses, and a failure destination.
* Existing SQS and Kafka triggers see no resource changes.

# 0.11.0 (Dec 01, 2026)
* Added `snapstart` variable to configure Lambda SnapStart.
  * `enabled` (default `false`): when on, the module publishes versions, creates a `live` alias, and points every trigger and ingress at the alias.
  * `versions_to_keep` (default `3`): how many published versions a deploy keeps.
* Added `lambda_alias` and `lambda_versions_to_keep` outputs. When `lambda_alias` is set, a deploy publishes a new version, waits for it to be ready, and moves the alias to it.
* With `snapstart` left at its default, existing apps see no resource changes.

# 0.10.1 (Nov 17, 2026)
* Added Lambda SnapStart opt-in label to the bootstrap image.

# 0.10.0 (Oct 28, 2026)
* Switched the log reader from an IAM User with static access keys to an IAM Role assumed by the Nullstone agent.
* `log_reader` and `metrics_reader` outputs are no longer sensitive, so stack members below Architect can view logs and metrics.

# 0.9.0 (Oct 2, 2026)
* Upgraded `nullstone-io/ns` provider to `~> 0.13.0`.
* Replaced `ns_env_variables` and `ns_secret_keys` with the layered `ns_env_layout`, `ns_env_values`, and `ns_env_platform_data` data sources to aggregate environment variables and secrets.
* Emitted the `env` platform data record, including the source of each variable and the Secrets Manager ARN of each managed secret.
* Reported the reserved variables Lambda sets on the function (`AWS_REGION`, `AWS_DEFAULT_REGION`, `AWS_LAMBDA_FUNCTION_NAME`, `AWS_LAMBDA_FUNCTION_MEMORY_SIZE`) in the `cloud` layer of the `env` platform data record.
* Upgraded capability scaffolding to emit `capability` on capability outputs and `cap_prefixes`.

# 0.8.0 (Jul 30, 2026)
* Added optional `notification` connection to configure monitoring on error rates.
* Added image_repo_name to app metadata injected into capabilities.

# 0.7.0 (Jun 18, 2026)
* Upgraded capability scaffolding to reduce conflicts.
* Used `aws_tags` from upgraded `data.ns_workspace`.

# 0.6.2 (Jul 10, 2026)
* Fixed ns tf provider.

# 0.6.1 (Jun 10, 2026)
* Upgraded terraform providers.

# 0.6.0 (May 08, 2026)
* Switched to OpenTofu.
* Migrated app scaffold to open-source module.

# 0.5.1 (Mar 05, 2026)
* Upgrade to latest ns terraform provider to improve env var interpolation

# 0.5.0 (Sep 22, 2025)
* Upgraded Terraform providers.

# 0.4.16 (Feb 27, 2025)
* Fixed `topics` usage from `event_sources` in capabilities.

# 0.4.15 (Feb 26, 2025)
* Added `var.reserved_concurrency` to relax compliance for flexibility launching new lambda functions.

# 0.4.14 (Feb 26, 2025)
* Upgraded Terraform providers.

# 0.4.13 (Jan 22, 2025)
* When an app secret is removed, it is immediately deleted from AWS secrets manager.

# 0.4.12 (Aug 19, 2024)
* Added the ability to reference existing secrets using interpolation.
* e.g. "{{ secret(arn-of-existing-secret) }}"

# 0.4.11 (Feb 10, 2024)
* Added permissions to list image tags in image repository.

# 0.4.10 (Feb 06, 2024)
* Added support for metrics in capabilities.

# 0.4.9 (Feb 01, 2024)
* Fixed secrets policy to set resources to `[<arn>, ...]` instead of `[[<arn>,...]]`.

# 0.4.8 (Feb 01, 2024)
* Fixed usage of `for_each` in secrets policy.

# 0.4.7 (Jan 24, 2024)
* Fixed terraform lock file.

# 0.4.6 (Jan 24, 2024)
* Enabled `metrics_reader` to access Cloudwatch metrics.

# 0.4.5 (Jan 24, 2024)
* Fixed secrets policy when no secrets are specified.

# 0.4.4 (Jan 16, 2024)
* Added metrics outputs to enable real-time monitoring.

# 0.4.3 (Nov 03, 2023)
* Added `invoke_arn` to `app_metadata` for capabilities.
* Ensuring lambda has access to secrets.

# 0.4.2 (Aug 21, 2023)
* Fixed deployment issue with encrypted ECR repo.

# 0.4.1 (Aug 08, 2023)
* Updated `README.md` with application management info.

# 0.4.0 (Aug 08, 2023)
* Added compliance scanning.
* Updated `README.md`.
* Added support for dead letter queue capabilities.
* Configured ECR repository with immutability and encryption.
* Enabled concurrency execution limit of 100.
* Enabled X-Ray tracing.

# 0.3.1 (Jun 23, 2023)
* Added optional `var.command` to override image `CMD`.

# 0.3.0 (Apr 25, 2023)
* Dropped `service_` prefix from variables.

# 0.2.0 (Feb 28, 2023)
* Added support for environment variable interpolation.
* Fixed generation of capability variables when the variable has no value.
