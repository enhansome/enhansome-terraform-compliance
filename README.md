# Awesome Terraform Compliance with stars

Compliance, security, and governance controls for Terraform and OpenTofu infrastructure.

Maintained by [Anton Babenko](https://github.com/antonbabenko), creator of [terraform-aws-modules](https://github.com/terraform-aws-modules) and [a few other Terraform projects](https://github.com/antonbabenko/terraform-aws-devops) ⭐ 509 | 🐛 0 | 📅 2026-11-04.

## Contents

* [Legend](#legend)
* [Policy Engines](#policy-engines)
* [IaC Security Scanners](#iac-security-scanners)
  * [Multi-Framework Scanners](#multi-framework-scanners)
  * [Terraform-Specific Scanners](#terraform-specific-scanners)
  * [Terraform Testing](#terraform-testing)
  * [Intentionally Vulnerable Terraform](#intentionally-vulnerable-terraform)
* [Compliance-Ready Modules](#compliance-ready-modules)
  * [AWS](#aws)
  * [Azure](#azure)
  * [GCP](#gcp)
* [Cloud Provider Compliance Tools](#cloud-provider-compliance-tools)
  * [AWS](#aws-1)
  * [Azure](#azure-1)
  * [GCP](#gcp-1)
  * [Multi-Cloud](#multi-cloud)
* [Compliance Frameworks and Standards](#compliance-frameworks-and-standards)
  * [CIS Benchmarks](#cis-benchmarks)
  * [SOC 2](#soc-2)
  * [PCI DSS](#pci-dss)
  * [NIST and FedRAMP](#nist-and-fedramp)
* [Evidence and Audit](#evidence-and-audit)
  * [OSCAL Tooling](#oscal-tooling)
  * [Evidence Generation](#evidence-generation)
  * [Drift Detection](#drift-detection)
* [Policy Libraries and Rulesets](#policy-libraries-and-rulesets)
  * [OPA/Rego Libraries](#oparego-libraries)
  * [Sentinel Libraries](#sentinel-libraries)
  * [Guard Rule Libraries](#guard-rule-libraries)
* [Terraform Automation Platforms](#terraform-automation-platforms)
* [CI/CD and Platform Integration](#cicd-and-platform-integration)
* [Learning Resources](#learning-resources)
  * [Articles](#articles)
  * [Conference Talks](#conference-talks)
  * [Books](#books)
  * [Courses](#courses)
  * [Newsletters](#newsletters)
* [Related Awesome Lists](#related-awesome-lists)

## Legend

* 💲 - Commercial/paid product or service
* 🆓 - Free tier available (for commercial products)
* 🏛️ - Government/public sector focused

## Policy Engines

*General-purpose policy engines used to evaluate Terraform plans and configurations against compliance rules.*

* [Open Policy Agent (OPA)](https://www.openpolicyagent.org/) - General-purpose policy engine using Rego language, CNCF graduated project with extensive Terraform integration via Conftest and terraform-plan evaluation.
* [HashiCorp Sentinel](https://www.hashicorp.com/sentinel) - Policy-as-code framework embedded in Terraform Cloud/Enterprise for enforcing compliance rules on runs. 💲
* [Terraform policy (tfpolicy)](https://developer.hashicorp.com/terraform/policy) - HCL-based policy framework from HashiCorp that evaluates rules at three points in a run: provider and module install, plan, and apply. Ships a local CLI for testing policies before they reach HCP Terraform. Public beta. 💲
* [Cloud Custodian](https://cloudcustodian.io/) - Rules engine for cloud resource management with Terraform plan evaluation and runtime policy enforcement. CNCF incubating project.

## IaC Security Scanners

*Tools that analyze Terraform code, plans, or state for security misconfigurations and compliance violations.*

### Multi-Framework Scanners

*Scanners that support multiple IaC frameworks including Terraform.*

* [Drogon](https://github.com/filipi86/drogonsec) ⭐ 225 | 🐛 1 | 🌐 Go | 📅 2026-12-14 - High-performance open-source scanner combining SAST, SCA, secret detection, and IaC analysis for Terraform and other formats, built for CI/CD pipelines.
* [SonarQube IaC Analysis](https://github.com/SonarSource/sonar-iac) ⭐ 59 | 🐛 7 | 🌐 Java | 📅 2027-01-02 - SonarSource's IaC static analyzer covering Terraform, CloudFormation, Kubernetes, and Docker with security and quality rules.
* [Checkov](https://www.checkov.io/) - Static analysis tool with 1,000+ built-in policies covering CIS, SOC 2, HIPAA, PCI DSS, and NIST benchmarks for Terraform, CloudFormation, Kubernetes, and more.
* [Trivy](https://trivy.dev/) - Security scanner for IaC misconfigurations, vulnerabilities, secrets, and licenses with Terraform HCL and plan support (absorbed tfsec).
* [KICS](https://kics.io/) - Open-source scanner by Checkmarx with 1,900+ queries across Terraform, Ansible, Docker, and Kubernetes.
* [Semgrep](https://semgrep.dev/) 🆓 - Static analysis with community and custom rules for Terraform and other IaC, detecting security misconfigurations and compliance violations.
* [Snyk IaC](https://snyk.io/product/infrastructure-as-code-security/) - IaC security testing integrated with the Snyk developer security platform. 💲 🆓

### Terraform-Specific Scanners

*Scanners focused specifically on Terraform or OpenTofu.*

* [tflint](https://github.com/terraform-linters/tflint) ⭐ 5,878 | 🐛 37 | 🌐 Go | 📅 2027-01-01 - Pluggable Terraform linter with AWS, Azure, and GCP rulesets for detecting errors and enforcing best practices.
* [CloudFormation Guard (cfn-guard)](https://github.com/aws-cloudformation/cloudformation-guard) ⭐ 1,400 | 🐛 36 | 🌐 Rust | 📅 2026-12-21 - Policy-as-code DSL from AWS for writing rules that validate JSON and YAML data, including Terraform plan JSON and HCL configurations.
* [pike](https://github.com/jamesWoolfenden/pike) ⭐ 941 | 🐛 7 | 🌐 HCL | 📅 2027-01-01 - Scans Terraform and OpenTofu code to calculate the minimum IAM permissions required for deployment across AWS, GCP, and Azure.
* [Tirith](https://github.com/StackGuardian/tirith) ⭐ 174 | 🐛 120 | 🌐 Python | 📅 2026-12-28 - Policy framework for Terraform stacks that evaluates infrastructure configurations against compliance policies defined in JSON.
* [asd-e8-cloud-compliance](https://github.com/MichaelZhuang521/asd-e8-cloud-compliance) ⭐ 101 | 🐛 0 | 🌐 Python | 📅 2027-01-02 - Checks Terraform `.tf` files, plan JSON, and state JSON (or live AWS and Azure accounts) against the Australian ASD Essential Eight and ISM cloud controls, with SARIF output for GitHub code scanning. 🏛️
* [terraform-compliance](https://terraform-compliance.com/) - BDD-style testing framework for Terraform using Cucumber syntax to write compliance tests in natural language.

### Terraform Testing

*Tools for writing automated tests that verify Terraform modules meet compliance and correctness requirements.*

* [Terratest](https://terratest.gruntwork.io/) - Go library for writing integration tests for Terraform modules, deploying real infrastructure and running assertions against it.
* [Terraform test](https://developer.hashicorp.com/terraform/language/tests) - Built-in Terraform 1.6+ testing command for writing unit and integration tests in `.tftest.hcl` files without external dependencies.

### Intentionally Vulnerable Terraform

*Repositories with deliberately misconfigured Terraform for testing and benchmarking security scanners.*

* [TerraGoat](https://github.com/bridgecrewio/terragoat) ⭐ 1,331 | 🐛 62 | 🌐 HCL | 📅 2025-07-13 - Bridgecrew's "vulnerable by design" Terraform repository covering common misconfigurations across AWS, Azure, and GCP.
* [sadcloud](https://github.com/nccgroup/sadcloud) ⭐ 799 | 🐛 9 | 🌐 HCL | 📅 2023-10-14 - NCC Group's tool for spinning up intentionally misconfigured AWS infrastructure via Terraform to test detection coverage.

## Compliance-Ready Modules

*Pre-configured Terraform modules designed with compliance controls built in.*

### AWS

* [terraform-aws-secure-baseline](https://github.com/nozaq/terraform-aws-secure-baseline) ⭐ 1,201 | 🐛 29 | 🌐 HCL | 📅 2026-09-13 - Terraform module to configure an AWS account with the secure baseline recommended by CIS Amazon Web Services Foundations Benchmark and AWS Foundational Security Best Practices.
* [Compliance.tf](https://compliance.tf/) - Compliance-ready Terraform modules wrapping terraform-aws-modules with enforced compliance controls and audit evidence generation for SOC 2, HIPAA, PCI DSS, NIS2, DORA, and ISO 27001. 💲 🆓
* [opsZero](https://opszero.com/solutions/compliance/) - Compliance automation platform providing Terraform modules for AWS infrastructure meeting HIPAA, PCI DSS, FedRAMP, StateRamp, and CMMC requirements. 💲

### Azure

* [Azure CAF Terraform](https://github.com/aztfmod/terraform-azurerm-caf) ⭐ 588 | 🐛 375 | 🌐 HCL | 📅 2025-03-02 - Cloud Adoption Framework landing zone modules with built-in governance and compliance patterns.

### GCP

* [Secure Cloud Foundation](https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding) ⭐ 57 | 🐛 34 | 🌐 HCL | 📅 2026-11-13 - Protected B/Medium/Medium GCP landing zone with Canadian government compliance patterns. 🏛️
* [GCP Hardening Toolkit (GHT)](https://github.com/GoogleCloudPlatform/gcp-hardening-toolkit) ⭐ 44 | 🐛 2 | 🌐 HCL | 📅 2026-12-14 - Google-maintained Terraform modules and blueprints for incrementally hardening brownfield GCP environments, with custom IAM role generation and organization policy constraints.
* [Google Cloud Foundation Toolkit](https://docs.cloud.google.com/docs/terraform/blueprints/terraform-blueprints) - Google-maintained Terraform blueprints for secure GCP deployments with organizational policy compliance.

## Cloud Provider Compliance Tools

*Cloud-native services that complement Terraform-managed infrastructure compliance.*

### AWS

* [terraform-iam-policy-validator](https://github.com/awslabs/terraform-iam-policy-validator) ⭐ 358 | 🐛 14 | 🌐 Python | 📅 2026-10-29 - AWS CLI tool that validates IAM policies in Terraform plan JSON against best practices using IAM Access Analyzer checks.
* [AWS Control Tower Controls with Terraform](https://github.com/aws-samples/aws-control-tower-controls-terraform) ⭐ 110 | 🐛 0 | 🌐 HCL | 📅 2025-04-17 - Official AWS sample showing how to implement and administer preventive, detective, and proactive Control Tower guardrails via Terraform IaC.
* [AWS Config Rules](https://docs.aws.amazon.com/config/latest/developerguide/managed-rules-by-aws-config.html) - Managed and custom rules evaluating AWS resource configurations against compliance baselines, deployable via Terraform.
* [AWS Security Hub](https://aws.amazon.com/security-hub/) - Aggregated security and compliance findings across AWS accounts with CIS, PCI DSS, and NIST benchmarks.
* [AWS Control Tower](https://aws.amazon.com/controltower/) - Managed landing zone service with SCPs and Config rules as guardrails for multi-account AWS environments, configurable via Terraform.
* [AWS Service Control Policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html) - Preventive governance policies at the AWS Organizations level, deployable via Terraform to enforce compliance boundaries across all accounts.
* [deny.cloud](https://deny.cloud/) - Web-based builder for AWS Service Control Policies and Resource Control Policies with 150 pre-built templates mapped to CIS, PCI DSS, SOC 2, and HIPAA, exporting ready-to-apply Terraform HCL.

### Azure

* [Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/) - Policy enforcement service for Azure resources with built-in compliance definitions deployable via Terraform.
* [Microsoft Defender for Cloud](https://www.microsoft.com/en-us/security/business/cloud-security/microsoft-defender-cloud/) - Cloud security posture management configurable via Terraform (`azurerm_security_center_*` resources) with regulatory compliance dashboards for CIS, PCI DSS, ISO 27001, and SOC 2. 💲

### GCP

* [GCP Organization Policy](https://docs.cloud.google.com/organization-policy/overview) - Centralized policy constraints for GCP organizations manageable via Terraform.
* [Security Command Center](https://cloud.google.com/security/products/security-command-center) - GCP security findings and compliance monitoring platform, with notification configs and source management via `google_scc_*` Terraform resources. 💲

### Multi-Cloud

* [Prowler](https://github.com/prowler-cloud/prowler) ⭐ 15,578 | 🐛 848 | 🌐 Python | 📅 2027-01-01 - Open-source security assessment tool for AWS, Azure, GCP, and Kubernetes covering CIS, PCI, HIPAA, SOC 2, ISO 27001, and more.
* [Steampipe](https://steampipe.io/) - SQL query engine for live cloud resource data across AWS, Azure, and GCP via plugins. Used as the data layer for Powerpipe compliance benchmarks.
* [Powerpipe](https://powerpipe.io/) - Benchmark and dashboard runner for compliance controls, using Steampipe as its data source. Runs CIS, SOC 2, HIPAA, PCI, NIST, and FedRAMP benchmarks across AWS, Azure, and GCP.
* [CloudQuery](https://www.cloudquery.io/) - Open-source cloud asset inventory tool that syncs AWS, Azure, and GCP resources into SQL or Parquet for compliance queries and reporting.

## Compliance Frameworks and Standards

*Resources mapping compliance framework requirements to Terraform infrastructure controls.*

### CIS Benchmarks

* [CIS AWS Foundations Benchmark](https://www.cisecurity.org/benchmark/amazon_web_services) - Center for Internet Security benchmark for AWS with Terraform-implementable controls.
* [CIS Azure Foundations Benchmark](https://www.cisecurity.org/benchmark/azure) - CIS benchmark for Azure covering identity, networking, logging, and monitoring controls.
* [CIS GCP Foundations Benchmark](https://www.cisecurity.org/benchmark/google_cloud_computing_platform) - CIS benchmark for Google Cloud Platform deployments.

### SOC 2

* [SOC 2 Compliance Mapping for Terraform](https://compliance.tf/docs/frameworks/aws/soc_2/) - Mapping of SOC 2 Trust Services Criteria to Terraform resource configurations and controls. 💲

### PCI DSS

* [PCI DSS v4.0 on AWS](https://docs.aws.amazon.com/securityhub/latest/userguide/pci-standard.html) - AWS Security Hub PCI DSS v4.0 controls with Terraform-provisionable remediation.

### NIST and FedRAMP

* [OSCAL (Open Security Controls Assessment Language)](https://pages.nist.gov/OSCAL/) - Machine-readable compliance format by NIST for expressing security control implementations. 🏛️

## Evidence and Audit

*Tools for generating, managing, and formatting compliance evidence from Terraform-managed infrastructure.*

### OSCAL Tooling

* [Compliance Trestle](https://github.com/oscal-compass/compliance-trestle) ⭐ 302 | 🐛 85 | 🌐 Python | 📅 2026-12-29 - SDK and CLI for creating and validating OSCAL documents, part of the OSCAL Compass project.
* [Lula](https://github.com/defenseunicorns/lula) ⭐ 52 | 🐛 22 | 🌐 TypeScript | 📅 2026-09-24 - Tool for mapping OSCAL component definitions to live infrastructure for continuous compliance validation. 🏛️

### Evidence Generation

* [Yor](https://github.com/bridgecrewio/yor) ⭐ 930 | 🐛 8 | 🌐 Go | 📅 2026-12-28 - Automated IaC tagging tool that applies Git metadata, trace identifiers, and custom tags to Terraform resources for audit trail and ownership tracking.
* [oxid](https://github.com/ops0-ai/oxid) ⭐ 90 | 🐛 33 | 🌐 Rust | 📅 2027-01-02 - Terraform and OpenTofu compatible engine that records who or what started each run and the stated reason, keeps state and run history in SQLite or PostgreSQL for read-only SQL queries, and exports run audit events over OpenTelemetry.
* [mapotf](https://github.com/Azure/mapotf) ⭐ 61 | 🐛 6 | 🌐 Go | 📅 2026-12-11 - Meta-programming tool for Terraform that matches and transforms HCL blocks, letting module authors inject governance patterns such as `ignore_changes` rules and private-endpoint wrappers across existing modules.
* [Drata](https://drata.com/) - Compliance automation platform with infrastructure evidence collection including Terraform state integration. 💲
* [RegScale](https://regscale.com/) - Continuous compliance automation platform with OSCAL-native evidence management. 💲

### Drift Detection

* [cloud-concierge](https://github.com/dragondrop-cloud/cloud-concierge) ⭐ 248 | 🐛 41 | 🌐 Go | 📅 2025-10-19 - Open-source tool that surfaces infrastructure drift, security findings, and cost estimates as pull requests against your Terraform codebase.
* [DriftHound](https://github.com/treezio/drifthound) ⭐ 85 | 🐛 6 | 🌐 Ruby | 📅 2026-12-28 - Receives Terraform drift reports via API and provides a web dashboard with historical tracking, analytics, and Slack notifications.
* [tfe-drift](https://github.com/slok/tfe-drift) ⭐ 39 | 🐛 10 | 🌐 Go | 📅 2026-03-30 - Automates drift-detection plans across Terraform Cloud and Terraform Enterprise workspaces with rate limiting, Prometheus metrics, and a ready-to-use GitHub Action.
* [Digger](https://digger.dev/) - Open-source Terraform CI/CD with drift detection capabilities.

## Policy Libraries and Rulesets

*Reusable policy collections for enforcing compliance rules on Terraform code.*

### OPA/Rego Libraries

* [tflint-ruleset-opa](https://github.com/terraform-linters/tflint-ruleset-opa) ⭐ 90 | 🐛 3 | 🌐 Go | 📅 2026-12-28 - TFLint plugin for writing custom compliance rules in Rego, bridging tflint's Terraform-native linting with OPA policy evaluation.
* [Prancer Compliance Test](https://github.com/prancer-io/prancer-compliance-test) ⭐ 41 | 🐛 4 | 🌐 Open Policy Agent | 📅 2026-03-11 - Rego policy library with a dedicated `terraform/` ruleset for IaC scanning alongside AWS, Azure, GCP, and Kubernetes policies, designed for OPA and the Prancer platform. 💲 🆓
* [Conftest](https://www.conftest.dev/) - Utility for writing tests against structured configuration data using OPA/Rego, widely used for Terraform plan validation.
* [Regal](https://www.openpolicyagent.org/projects/regal) - Linter for Rego policies with 50+ built-in rules covering correctness, style, and performance. Catches bugs and anti-patterns before policies reach production.

### Sentinel Libraries

* [terraform-sentinel-policies](https://github.com/hashicorp/terraform-sentinel-policies) ⭐ 178 | 🐛 12 | 🌐 HCL | 📅 2026-05-11 - Example Sentinel policies for Terraform Cloud/Enterprise demonstrating common compliance patterns.

### Guard Rule Libraries

*Rule libraries for CloudFormation Guard, which evaluates Terraform plan JSON.*

* [AWS Guard Rules Registry](https://github.com/aws-cloudformation/aws-guard-rules-registry) ⭐ 147 | 🐛 36 | 🌐 Python | 📅 2024-03-25 - Official AWS registry of Guard rules covering CIS, NIST, PCI DSS, HIPAA, and SOC 2 compliance frameworks, applicable to Terraform plan JSON via cfn-guard.

## Terraform Automation Platforms

*Remote execution platforms for Terraform and OpenTofu with policy enforcement built into the run lifecycle. Unlike the CI/CD integrations below, these replace or wrap your pipeline entirely.*

* [OTF](https://github.com/leg100/otf) ⭐ 726 | 🐛 37 | 🌐 Go | 📅 2026-07-16 - Open-source alternative to Terraform Enterprise with SSO, team management, and agent support, no per-resource pricing.
* [Terrapod](https://github.com/mattrobinsonsre/terrapod) ⭐ 301 | 🐛 30 | 🌐 Python | 📅 2027-01-01 - Open-source, self-hosted Terraform and OpenTofu automation platform with governance controls, drift detection, RBAC, and HCP Terraform API compatibility.
* [HCP Terraform and Terraform Enterprise](https://developer.hashicorp.com/terraform/cloud-docs) - HashiCorp's Terraform execution platform with native Sentinel, OPA, and Terraform policy enforcement on runs, audit logging, and team access controls, available as cloud-hosted (HCP Terraform) or self-hosted (Terraform Enterprise). 💲 🆓
* [Spacelift](https://spacelift.io/) - Terraform and OpenTofu automation platform with built-in OPA policy evaluation on plans, drift detection, and custom policy frameworks. 💲 🆓
* [env0](https://www.env0.com/) - Terraform and OpenTofu automation platform with OPA and Checkov policy integration, cost governance, and environment lifecycle management. 💲 🆓
* [Scalr](https://scalr.com/) - Terraform automation platform with OPA policy enforcement and hierarchical policy inheritance across organizations, accounts, and environments. 💲 🆓
* [Stategraph](https://stategraph.com/) - Open-source Terraform and OpenTofu automation (formerly Terrateam) that runs plan and apply from GitHub and GitLab pull requests, with OPA, Conftest, and Checkov policy checks, drift detection, and access controls. 💲 🆓
* [StackGuardian](https://stackguardian.io/) - Terraform and OpenTofu automation platform with OPA and Checkov policy enforcement built into every run, drift detection, and role-based access controls across environments. 💲 🆓
* [Terrakube](https://docs.terrakube.io) - Open-source Terraform automation platform with custom workflow definitions, identity provider integration via DEX, and pluggable compliance tool hooks.
* [ops0](https://ops0.com/) - Governance-first Terraform and OpenTofu platform with OPA and Checkov policy enforcement, drift detection, and compliance mapping to 27+ frameworks including SOC 2, HIPAA, PCI DSS, and CIS. 💲 🆓
* [Terramate](https://terramate.io/) - Open-source IaC orchestration and code generation engine for Terraform, OpenTofu, and Terragrunt stacks with change detection, policy hooks, and graph-based run ordering. Optional Terramate Cloud adds drift detection, observability, and misconfiguration reporting. 💲 🆓

## CI/CD and Platform Integration

*Tools and patterns for integrating Terraform compliance checks into deployment pipelines.*

* [Pre-commit Terraform](https://github.com/antonbabenko/pre-commit-terraform) ⭐ 3,799 | 🐛 28 | 🌐 Shell | 📅 2026-12-22 - Collection of Git pre-commit hooks for Terraform including linting, validation, and security scanning.
* [Kumoss](https://github.com/InditexTech/kumoss) ⭐ 164 | 🐛 34 | 🌐 Python | 📅 2026-12-30 - Open-source, self-hosted AI assistant that turns plain-language requests into plan-validated Terraform and OpenTofu pull requests, with an LLM audit of each plan against organization-defined rules and an admin approval lock for non-compliant or high-impact changes.
* [Cloud Security Plugin](https://github.com/NordCoderd/cloud-security-plugin) ⭐ 37 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-21 - JetBrains IDE plugin (IntelliJ, PyCharm, etc.) for IaC security scanning including Terraform, enabling shift-left detection in the editor.
* [Terraform Risk Assessor](https://github.com/Liam-Johnston/terraform-risk-assessor) ⭐ 6 | 🐛 0 | 🌐 TypeScript | 📅 2026-08-27 - GitHub Action that analyses Terraform plan JSON and comments risk levels on pull requests.
* [Terraform Cloud Run Tasks](https://developer.hashicorp.com/terraform/cloud-docs/integrations/run-tasks) - Integration point for adding compliance checks to Terraform Cloud/Enterprise runs.
* [Atlantis](https://www.runatlantis.io/) - Self-hosted Terraform pull request automation with pre-apply policy check hooks.
* [trunk.io](https://trunk.io/) - Developer tooling platform with Terraform linter orchestration including Checkov, tflint, and Trivy. 💲 🆓

## Learning Resources

### Articles

* [Policy as Code on AWS](https://aws.amazon.com/blogs/infrastructure-and-automation/a-practical-guide-to-getting-started-with-policy-as-code/) - AWS practical guide to implementing policy-as-code in infrastructure workflows.
* [Terraform Best Practices](https://www.terraform-best-practices.com/) - Community-maintained guide to Terraform conventions and patterns including some security and compliance considerations. Translated into 20+ languages.
* [A Deep Dive into Terraform Static Code Analysis Tools](https://devdosvid.blog/2024/04/16/a-deep-dive-into-terraform-static-code-analysis-tools-features-and-comparisons/) - Side-by-side comparison of Terraform security scanning tools with feature matrices.
* [Shifting Cloud Security Left: Scanning Infrastructure as Code for Security Issues](https://blog.christophetd.fr/shifting-cloud-security-left-scanning-infrastructure-as-code-for-security-issues/) - Christophe Tafani-Dereeper's guide to integrating IaC security scanners into development workflows, covering tfsec, Checkov, and Terrascan.
* [Run Security Scans on Terraform and OpenTofu with Trivy and GitHub Actions](https://janik6n.net/posts/run-security-scans-on-terraform-and-opentofu-project-with-trivy-and-github-actions/) - Step-by-step guide to automating Trivy misconfiguration scanning for Terraform and OpenTofu projects in GitHub Actions pipelines.
* [Compliant Secrets with Terraform](https://infrahouse.com/blog/2024-09-30-compliant-secrets/) - Patterns for managing secrets in Terraform without exposing sensitive values in state files, covering AWS Secrets Manager and compliant credential handling.
* [ISO 27001 on AWS with Terraform](https://infrahouse.com/blog/2026-03-28-iso-27001-on-aws/) - Practical implementation of ISO 27001 controls on AWS infrastructure provisioned with Terraform, with control-to-resource mappings.
* [Checkov in GitHub Actions: Fail PRs on New Terraform Issues](https://devtoolhub.com/checkov-in-github-actions-terraform/) - Hands-on test of a Checkov baseline in GitHub Actions that fails pull requests only on new Terraform findings, including a case where a new resource with a baselined address passes unnoticed.

### Conference Talks

* [Securely Deploying Infrastructure as Code](https://www.youtube.com/watch?v=tPdDS3UZpOQ) - Chris Ayers at NDC Security 2023 walks through integrating Terraform security scanning tools including Checkov, tfsec, and secret detection into CI/CD pipelines.
* [Supply Chain Attacks in the Terraform Registry](https://www.youtube.com/watch?v=BZavu1e9eag) - Kyle Kotowick at NDC Security 2025 demonstrates typosquatting and malicious module attack vectors targeting the public Terraform Registry.
* [Managing Policy as Code With Terraform and Sentinel](https://www.youtube.com/watch?v=z_m4fFYym30) - HashiCorp deep dive into enforcing compliance guardrails on Terraform Cloud runs using Sentinel policies and the Foundational Policies Library.
* [Policy as Code: IT Governance With HashiCorp Sentinel](https://www.youtube.com/watch?v=ORi4ZNcUVwg) - Chris Marchesi at HashiConf 2019 introduces Sentinel as a policy-as-code framework for Terraform, Vault, Consul, and Nomad enterprise governance.
* [Open Policy Agent (OPA) Intro and Deep Dive](https://www.youtube.com/watch?v=hENwFyrtm1g) - Anders Eknert (Styra) and Xander Grzywinski (Microsoft) at KubeCon NA 2024 cover OPA fundamentals including Terraform plan validation via Conftest with production examples.

### Books

* [Terraform: Up & Running](https://www.terraformupandrunning.com/) - Yevgeniy Brikman's Terraform guide covering modules, testing, production patterns, and team workflows.
* [Infrastructure as Code](https://infrastructure-as-code.com/) - Kief Morris' guide to managing infrastructure with automation covering compliance and governance patterns.
* [The `Dao` of Terraform Modules](https://lonegunmanb.github.io/dao-of-terraform-modules-book-english/) - Free online book on Terraform module design, governance, and toolchain, by a core Azure Verified Modules developer, covering Checkov, Conftest, Trivy, grept, mapotf, tflint, and yor.

### Courses

* [HashiCorp Sentinel Training](https://developer.hashicorp.com/sentinel/tutorials) - Official tutorials for writing Sentinel policies in Terraform Cloud/Enterprise.

### Newsletters

* [weekly.tf](https://www.weekly.tf/) - Weekly newsletter covering Terraform, OpenTofu, and infrastructure-as-code ecosystem news.
* [tl;dr sec](https://tldrsec.com/) - Weekly newsletter covering security tooling, policy, and compliance engineering.
* [CloudSecList](https://cloudseclist.com/) - Curated cloud security newsletter covering IaC security, CSPM, and compliance tools.

## Related Awesome Lists

* [awesome-tf](https://github.com/shuaibiyy/awesome-tf) ⭐ 6,699 | 🐛 57 | 📅 2026-12-25 - Curated Terraform and OpenTofu resources.
* [awesome-cloud-security](https://github.com/4ndersonLin/awesome-cloud-security) ⭐ 2,540 | 🐛 49 | 📅 2026-03-17 - Cloud security resources across AWS, Azure, and GCP.
* [awesome-devsecops](https://github.com/JakobTheDev/awesome-devsecops) ⭐ 1,772 | 🐛 73 | 📅 2024-08-02 - DevSecOps tools and resources including IaC security.
* [awesome-opa](https://github.com/open-policy-agent/awesome-opa) ⭐ 910 | 🐛 8 | 📅 2026-12-08 - Open Policy Agent tools, frameworks, and articles.
* [awesome-oscal](https://github.com/oscal-club/awesome-oscal) ⭐ 236 | 🐛 9 | 📅 2026-12-25 - OSCAL ecosystem tools and resources.

## Contributing

Contributions welcome! Read the [contributing guidelines](contributing.md) first.

## Footnotes

### Curation Policy

This list is a curation, not a collection. Every entry must clear these gates:

**Accepted:**

* Tools, modules, or resources directly usable in Terraform or OpenTofu workflows
* Actively maintained (meaningful activity within 12 months; open-source projects need 20+ GitHub stars, with rare exceptions for tools that fill a clear gap)
* Solves a specific compliance, security, governance, or evidence problem at the IaC layer
* Framework references must map controls to Terraform-implementable resources, not just describe the framework

**Not accepted:**

* Kubernetes-only policy tools with no Terraform integration path
* Generic cloud security or GRC platforms without a Terraform/IaC-specific integration
* Vendor blog posts or product documentation pages (learning resources must be genuinely educational, not marketing)
* Deprecated, archived, sunset, unmaintained, or abandoned projects (rejected outright, not marked or kept)
* Duplicate entries covering the same tool from different angles
* Tools available only in a cloud provider console with no Terraform resource or provider support

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2027-01-02._
