# Changelog

## [v2.17.2](https://github.com/go-to-k/delstack/compare/v2.17.1...v2.17.2) - 2026-12-14

- chore: share agent instructions and skills between Claude Code and Codex by @go-to-k in https://github.com/go-to-k/delstack/pull/703
- ci: scope the workflow token to what each job needs by @go-to-k in https://github.com/go-to-k/delstack/pull/705
- ci: lint workflows with zizmor for persisted credentials and broad permissions by @go-to-k in https://github.com/go-to-k/delstack/pull/706
- ci: run zizmor only when a workflow, composite action or zizmor config changes by @go-to-k in https://github.com/go-to-k/delstack/pull/707

## [v2.17.1](https://github.com/go-to-k/delstack/compare/v2.17.0...v2.17.1) - 2026-12-07

- ci: run releases in a protected environment and pin actions to SHAs by @go-to-k in https://github.com/go-to-k/delstack/pull/694
- ci: mint the homebrew-tap token from a GitHub App by @go-to-k in https://github.com/go-to-k/delstack/pull/696
- chore: rename deprecated goreleaser snapshot.name_template by @go-to-k in https://github.com/go-to-k/delstack/pull/697
- chore: publish to Homebrew as a cask instead of a formula by @go-to-k in https://github.com/go-to-k/delstack/pull/698

## [v2.17.0](https://github.com/go-to-k/delstack/compare/v2.16.0...v2.17.0) - 2026-11-18

- feat: support force deletion of AWS::Route53::HostedZone by @go-to-k in https://github.com/go-to-k/delstack/pull/691

## [v2.16.0](https://github.com/go-to-k/delstack/compare/v2.15.0...v2.16.0) - 2026-11-11

- chore: pin mockgen and golangci-lint versions in the repository by @go-to-k in https://github.com/go-to-k/delstack/pull/684
- feat(operation): support AWS::S3Files::FileSystem by @go-to-k in https://github.com/go-to-k/delstack/pull/686
- chore(client): use go tool mockgen directive in s3files.go by @go-to-k in https://github.com/go-to-k/delstack/pull/687
- test(e2e): add S3 Files scenario with a client writing during deletion by @go-to-k in https://github.com/go-to-k/delstack/pull/688
- chore: build with Go 1.27.4 for security fixes by @go-to-k in https://github.com/go-to-k/delstack/pull/689

## [v2.15.0](https://github.com/go-to-k/delstack/compare/v2.14.1...v2.15.0) - 2026-11-07

- ci: hold Dependabot version updates back for 7 days after a release by @go-to-k in https://github.com/go-to-k/delstack/pull/680
- feat(operation): support AWS::Route53Resolver::ResolverConfig by @go-to-k in https://github.com/go-to-k/delstack/pull/683

## [v2.14.1](https://github.com/go-to-k/delstack/compare/v2.14.0...v2.14.1) - 2026-10-23

- chore: build with Go 1.27.3 to distrust compromised eMudhra CAs by @go-to-k in https://github.com/go-to-k/delstack/pull/678

## [v2.14.0](https://github.com/go-to-k/delstack/compare/v2.13.1...v2.14.0) - 2026-09-20

- style(client): reformat multi-value returns for gofmt in golangci-lint 2.13.2 by @go-to-k in https://github.com/go-to-k/delstack/pull/674
- feat(operation): support AWS::IAM::Role for roles in out-of-stack instance profiles by @go-to-k in https://github.com/go-to-k/delstack/pull/676

## [v2.13.1](https://github.com/go-to-k/delstack/compare/v2.13.0...v2.13.1) - 2026-09-08

- chore(deps): fix Dependabot alerts and cover e2e modules by @go-to-k in https://github.com/go-to-k/delstack/pull/663

## [v2.13.0](https://github.com/go-to-k/delstack/compare/v2.12.3...v2.13.0) - 2026-08-26

- ci: pin the golangci-lint version and share it with make lint by @go-to-k in https://github.com/go-to-k/delstack/pull/658
- ci: check the formatting of the e2e modules by @go-to-k in https://github.com/go-to-k/delstack/pull/660
- chore: move to Go 1.27 and adopt its gofmt by @go-to-k in https://github.com/go-to-k/delstack/pull/659
- feat: support force deletion of AWS::EC2::VPCEndpointService by @go-to-k in https://github.com/go-to-k/delstack/pull/657

## [v2.12.3](https://github.com/go-to-k/delstack/compare/v2.12.2...v2.12.3) - 2026-07-09

- fix: use artifact key as CDK stack name instead of slash-containing displayName by @go-to-k in https://github.com/go-to-k/delstack/pull/654

## [v2.12.2](https://github.com/go-to-k/delstack/compare/v2.12.1...v2.12.2) - 2026-07-09

- fix: prevent deadlock when cross-region CDK stacks share the same stack name by @go-to-k in https://github.com/go-to-k/delstack/pull/652

## [v2.12.1](https://github.com/go-to-k/delstack/compare/v2.12.0...v2.12.1) - 2026-06-29

- fix: keep temporary template S3 bucket name within 63-character limit by @go-to-k in https://github.com/go-to-k/delstack/pull/650

## [v2.12.0](https://github.com/go-to-k/delstack/compare/v2.11.1...v2.12.0) - 2026-06-29

- feat: force-delete phantom Cognito UserPoolUICustomizationAttachment (#647) by @go-to-k in https://github.com/go-to-k/delstack/pull/648

## [v2.11.1](https://github.com/go-to-k/delstack/compare/v2.11.0...v2.11.1) - 2026-05-22
- revert: ci: Add Claude Code GitHub Workflow (#640) by @go-to-k in https://github.com/go-to-k/delstack/pull/644
- feat: allow deletion of stacks in REVIEW_IN_PROGRESS state by @go-to-k in https://github.com/go-to-k/delstack/pull/646

## [v2.11.0](https://github.com/go-to-k/delstack/compare/v2.10.0...v2.11.0) - 2026-05-04
- docs: add mise installation method by @go-to-k in https://github.com/go-to-k/delstack/pull/635
- chore: add CLAUDE.md by @go-to-k in https://github.com/go-to-k/delstack/pull/638
- ci: Add Claude Code GitHub Workflow by @go-to-k in https://github.com/go-to-k/delstack/pull/640
- docs: add Claude Code skills for adding operators/preprocessors by @go-to-k in https://github.com/go-to-k/delstack/pull/642
- feat: force-delete Subnet/SG blocked by orphan Lambda VPC ENIs by @go-to-k in https://github.com/go-to-k/delstack/pull/643

## [v2.10.0](https://github.com/go-to-k/delstack/compare/v2.9.0...v2.10.0) - 2026-04-04
- test: deploy Stage stacks in cdk_glob e2e test by @go-to-k in https://github.com/go-to-k/delstack/pull/625
- docs: change description for CDK integration in README by @go-to-k in https://github.com/go-to-k/delstack/pull/627
- docs: add -i for cdk in README by @go-to-k in https://github.com/go-to-k/delstack/pull/628
- docs: add E2E testing guidance for DELETE_FAILED reproduction by @go-to-k in https://github.com/go-to-k/delstack/pull/629
- docs: add note about adding to existing service client in CONTRIBUTING.md by @go-to-k in https://github.com/go-to-k/delstack/pull/631
- style: fix uppercase loop variable in IamGroupOperator by @go-to-k in https://github.com/go-to-k/delstack/pull/630
- feat: support IAM Users with policies, MFA devices, and other dependencies by @go-to-k in https://github.com/go-to-k/delstack/pull/632

## [v2.9.0](https://github.com/go-to-k/delstack/compare/v2.8.0...v2.9.0) - 2026-03-31
- feat: add TerminationProtection awareness to cdk subcommand by @go-to-k in https://github.com/go-to-k/delstack/pull/622
- style: fix gofmt alignment in StackInfo struct by @go-to-k in https://github.com/go-to-k/delstack/pull/624

## [v2.8.0](https://github.com/go-to-k/delstack/compare/v2.7.0...v2.8.0) - 2026-03-30
- test: handle missing RETAIN_MODE context gracefully in e2e CDK apps by @go-to-k in https://github.com/go-to-k/delstack/pull/619
- feat: support glob patterns for -s stack name filtering by @go-to-k in https://github.com/go-to-k/delstack/pull/621

## [v2.7.0](https://github.com/go-to-k/delstack/compare/v2.6.1...v2.7.0) - 2026-03-30
- feat: add `cdk` subcommand for CDK app integration by @go-to-k in https://github.com/go-to-k/delstack/pull/612
- refactor: separate CLI layer from action logic in internal/app by @go-to-k in https://github.com/go-to-k/delstack/pull/614
- test: add unit tests for CdkDeleter logic by @go-to-k in https://github.com/go-to-k/delstack/pull/615
- refactor: introduce DI interfaces for StackDeleter/CdkDeleter with unit tests by @go-to-k in https://github.com/go-to-k/delstack/pull/616
- feat: support --app with both directory path and app command by @go-to-k in https://github.com/go-to-k/delstack/pull/617

## [v2.7.0](https://github.com/go-to-k/delstack/compare/v2.6.1...v2.7.0) - 2026-03-30
- feat: add `cdk` subcommand for CDK app integration by @go-to-k in https://github.com/go-to-k/delstack/pull/612
- refactor: separate CLI layer from action logic in internal/app by @go-to-k in https://github.com/go-to-k/delstack/pull/614
- test: add unit tests for CdkDeleter logic by @go-to-k in https://github.com/go-to-k/delstack/pull/615
- refactor: introduce DI interfaces for StackDeleter/CdkDeleter with unit tests by @go-to-k in https://github.com/go-to-k/delstack/pull/616
- feat: support --app with both directory path and app command by @go-to-k in https://github.com/go-to-k/delstack/pull/617

## [v2.6.1](https://github.com/go-to-k/delstack/compare/v2.6.0...v2.6.1) - 2026-03-24
- chore: remove timeout from Lambda@Edge retry by @go-to-k in https://github.com/go-to-k/delstack/pull/609

## [v2.6.0](https://github.com/go-to-k/delstack/compare/v2.5.0...v2.6.0) - 2026-03-24
- docs: move gif in README.md by @go-to-k in https://github.com/go-to-k/delstack/pull/597
- docs: improve README structure and clarity by @go-to-k in https://github.com/go-to-k/delstack/pull/599
- test: remove testdata_ prefix from e2e directories by @go-to-k in https://github.com/go-to-k/delstack/pull/600
- docs: improve Features description in README.md by @go-to-k in https://github.com/go-to-k/delstack/pull/601
- docs: improve README clarity and structure by @go-to-k in https://github.com/go-to-k/delstack/pull/602
- docs: remove incomplete parameter list from GitHub Actions section by @go-to-k in https://github.com/go-to-k/delstack/pull/603
- docs: add stack TerminationProtection to Features section by @go-to-k in https://github.com/go-to-k/delstack/pull/604
- fix: skip DeletionPolicy removal for non-updatable stack statuses by @go-to-k in https://github.com/go-to-k/delstack/pull/607
- feat: support Lambda@Edge function deletion with replica cleanup retry by @go-to-k in https://github.com/go-to-k/delstack/pull/606

## [v2.5.0](https://github.com/go-to-k/delstack/compare/v2.4.1...v2.5.0) - 2026-03-15
- test: move testdata_* into e2e/ directory and add combined targets by @go-to-k in https://github.com/go-to-k/delstack/pull/587
- feat: add -y/--yes option to skip confirmation prompts by @go-to-k in https://github.com/go-to-k/delstack/pull/589
- chore: fix CHANGELOG.md by @go-to-k in https://github.com/go-to-k/delstack/pull/592

## [v2.4.1](https://github.com/go-to-k/delstack/compare/v2.4.0...v2.4.1) - 2026-03-15
- docs: add testgen_deletion_protection_no_tp to CONTRIBUTING.md by @go-to-k in https://github.com/go-to-k/delstack/pull/584
- chore(client): change retry logic for S3 client by @go-to-k in https://github.com/go-to-k/delstack/pull/586

## [v2.4.0](https://github.com/go-to-k/delstack/compare/v2.3.1...v2.4.0) - 2026-03-14
- docs: add comparison with CloudFormation FORCE_DELETE_STACK by @go-to-k in https://github.com/go-to-k/delstack/pull/578
- docs: use markdownlint instead of editorconfig by @go-to-k in https://github.com/go-to-k/delstack/pull/580
- feat: check and disable resource deletion protection before stack deletion by @go-to-k in https://github.com/go-to-k/delstack/pull/581
- feat: display and force-delete TerminationProtection stacks with -f flag by @go-to-k in https://github.com/go-to-k/delstack/pull/582

## [v2.3.1](https://github.com/go-to-k/delstack/compare/v2.3.0...v2.3.1) - 2026-03-13
- test: add S3 bucket and query execution to Athena E2E test by @go-to-k in https://github.com/go-to-k/delstack/pull/573
- fix: support AWS::CloudFormation::CustomResource type for force deletion by @go-to-k in https://github.com/go-to-k/delstack/pull/575

## [v2.3.0](https://github.com/go-to-k/delstack/compare/v2.2.2...v2.3.0) - 2026-03-13
- refactor: move preprocessing logic from app to preprocessor package by @go-to-k in https://github.com/go-to-k/delstack/pull/567
- style: format by @go-to-k in https://github.com/go-to-k/delstack/pull/571
- docs: add CONTRIBUTING.md with development guide by @go-to-k in https://github.com/go-to-k/delstack/pull/568
- feat: add Athena WorkGroup operator for force deletion by @go-to-k in https://github.com/go-to-k/delstack/pull/569
- refactor: remove unnecessary vars for range by @go-to-k in https://github.com/go-to-k/delstack/pull/572

## [v2.2.2](https://github.com/go-to-k/delstack/compare/v2.2.1...v2.2.2) - 2026-03-12
- fix: exclude DELETE_COMPLETE resources from FilterResourcesByType by @go-to-k in https://github.com/go-to-k/delstack/pull/564

## [v2.2.1](https://github.com/go-to-k/delstack/compare/v2.2.0...v2.2.1) - 2026-03-12
- refactor: add CompositePreprocessor for preprocessors by @go-to-k in https://github.com/go-to-k/delstack/pull/559
- test: add ec2 test in client by @go-to-k in https://github.com/go-to-k/delstack/pull/561
- docs: Reorganize README to add Pre-deletion Processing section by @go-to-k in https://github.com/go-to-k/delstack/pull/562

## [v2.2.0](https://github.com/go-to-k/delstack/compare/v2.1.4...v2.2.0) - 2026-03-11
- docs: improve what is in README by @go-to-k in https://github.com/go-to-k/delstack/pull/549
- docs: Update README.md by @go-to-k in https://github.com/go-to-k/delstack/pull/551
- feat: Auto-detach VPC from Lambda functions before stack deletion by @go-to-k in https://github.com/go-to-k/delstack/pull/556

## [v2.1.4](https://github.com/go-to-k/delstack/compare/v2.1.3...v2.1.4) - 2026-01-05
- chore: improve retryer with ratelimit none by @go-to-k in https://github.com/go-to-k/delstack/pull/545

## [v2.1.3](https://github.com/go-to-k/delstack/compare/v2.1.2...v2.1.3) - 2026-01-04
- revert: "chore(client): improve retryer (#541)" by @go-to-k in https://github.com/go-to-k/delstack/pull/543

## [v2.1.2](https://github.com/go-to-k/delstack/compare/v2.1.1...v2.1.2) - 2026-01-04
- chore(client): improve retryer by @go-to-k in https://github.com/go-to-k/delstack/pull/541

## [v2.1.1](https://github.com/go-to-k/delstack/compare/v2.1.0...v2.1.1) - 2025-12-13
- chore(deps): upgrade tablewriter to v1 by @go-to-k in https://github.com/go-to-k/delstack/pull/532
- chore: remove duplicated error messages by @go-to-k in https://github.com/go-to-k/delstack/pull/534
- chore(deps): bump actions/cache from 4 to 5 by @dependabot[bot] in https://github.com/go-to-k/delstack/pull/530
- chore(deps): bump actions/upload-artifact from 5 to 6 by @dependabot[bot] in https://github.com/go-to-k/delstack/pull/531
- chore(deps): bump go.uber.org/mock from 0.4.0 to 0.6.0 by @dependabot[bot] in https://github.com/go-to-k/delstack/pull/529
- chore(deps): bump github.com/aws/smithy-go from 1.23.2 to 1.24.0 by @dependabot[bot] in https://github.com/go-to-k/delstack/pull/526
- chore(deps): bump golang.org/x/sync from 0.8.0 to 0.18.0 by @dependabot[bot] in https://github.com/go-to-k/delstack/pull/527
- chore(deps): bump github.com/aws/aws-sdk-go-v2/service/ecr from 1.32.0 to 1.54.1 by @dependabot[bot] in https://github.com/go-to-k/delstack/pull/528
- chore(deps): bump github.com/aws/aws-sdk-go-v2/service/s3tables from 1.2.2 to 1.12.2 by @dependabot[bot] in https://github.com/go-to-k/delstack/pull/525

## [v2.1.0](https://github.com/go-to-k/delstack/compare/v2.0.1...v2.1.0) - 2025-11-29
- chore(deps): bump actions/setup-go from 5 to 6 by @dependabot[bot] in https://github.com/go-to-k/delstack/pull/519
- feat: support `aws login` by @go-to-k in https://github.com/go-to-k/delstack/pull/524
- chore(deps): bump amannn/action-semantic-pull-request from 5 to 6 by @dependabot[bot] in https://github.com/go-to-k/delstack/pull/516
- chore(deps): bump actions/upload-artifact from 4 to 5 by @dependabot[bot] in https://github.com/go-to-k/delstack/pull/517
- chore(deps): bump actions/checkout from 4 to 6 by @dependabot[bot] in https://github.com/go-to-k/delstack/pull/522
- chore(deps): bump github.com/charmbracelet/bubbletea from 0.27.0 to 1.3.10 by @dependabot[bot] in https://github.com/go-to-k/delstack/pull/513
- chore(deps): bump github.com/rs/zerolog from 1.33.0 to 1.34.0 by @dependabot[bot] in https://github.com/go-to-k/delstack/pull/515
- chore(deps): bump github.com/fatih/color from 1.17.0 to 1.18.0 by @dependabot[bot] in https://github.com/go-to-k/delstack/pull/514
- chore(deps): bump github.com/aws/aws-sdk-go-v2/service/backup from 1.36.3 to 1.52.0 by @dependabot[bot] in https://github.com/go-to-k/delstack/pull/521
- chore(deps): bump github.com/aws/aws-sdk-go-v2/service/s3 from 1.58.2 to 1.90.2 by @dependabot[bot] in https://github.com/go-to-k/delstack/pull/520

## [v2.0.1](https://github.com/go-to-k/delstack/compare/v2.0.0...v2.0.1) - 2025-11-17
- chore: detect all circular dependencies in DetectCircularDependency func by @go-to-k in https://github.com/go-to-k/delstack/pull/511

## [v2.0.0](https://github.com/go-to-k/delstack/compare/v1.17.2...v2.0.0) - 2025-11-15
- feat: support concurrent stack deletion by @go-to-k in https://github.com/go-to-k/delstack/pull/506
- feat!: remove resource types selection in interactive mode (`-i`) by @go-to-k in https://github.com/go-to-k/delstack/pull/509

## [v1.17.2](https://github.com/go-to-k/delstack/compare/v1.17.1...v1.17.2) - 2025-11-13
- fix: `-f` option fails with large CloudFormation templates over 51KB for stacks including RETAIN resources by @go-to-k in https://github.com/go-to-k/delstack/pull/507

## [v1.17.1](https://github.com/go-to-k/delstack/compare/v1.17.0...v1.17.1) - 2025-11-12
- fix(operation): template corruption when removing RetainExceptOnCreate DeletionPolicy by @go-to-k in https://github.com/go-to-k/delstack/pull/504

## [v1.17.0](https://github.com/go-to-k/delstack/compare/v1.16.2...v1.17.0) - 2025-11-07
- feat: support S3 Vectors by @go-to-k in https://github.com/go-to-k/delstack/pull/498
- test: refactor deploy.go for cdk in testdata by @go-to-k in https://github.com/go-to-k/delstack/pull/500
- chore: set lint in ci by @go-to-k in https://github.com/go-to-k/delstack/pull/501
- refactor(client): refactor for S3 Vectors by @go-to-k in https://github.com/go-to-k/delstack/pull/503
- feat: support S3 Table Namespaces by @go-to-k in https://github.com/go-to-k/delstack/pull/502

## [v1.16.2](https://github.com/go-to-k/delstack/compare/v1.16.1...v1.16.2) - 2025-10-15
- test(version): comment out version tests by @go-to-k in https://github.com/go-to-k/delstack/pull/495
- ci: enable immutable releases by @go-to-k in https://github.com/go-to-k/delstack/pull/497

## [v1.16.1](https://github.com/go-to-k/delstack/compare/v1.16.0...v1.16.1) - 2025-05-20
- test: add option for testgen_retain command by @go-to-k in https://github.com/go-to-k/delstack/pull/489
- docs: force mode in README by @go-to-k in https://github.com/go-to-k/delstack/pull/491
- chore: remove deletion policy for nested stacks in parallel by @go-to-k in https://github.com/go-to-k/delstack/pull/490

## [v1.16.0](https://github.com/go-to-k/delstack/compare/v1.15.0...v1.16.0) - 2025-05-19
- feat: support force (`-f`) option for deletion of Retain resources by @go-to-k in https://github.com/go-to-k/delstack/pull/486

## [v1.15.0](https://github.com/go-to-k/delstack/compare/v1.14.0...v1.15.0) - 2025-04-14
- ci: change PR label names for release by @go-to-k in https://github.com/go-to-k/delstack/pull/456
- docs: improve style for README by @go-to-k in https://github.com/go-to-k/delstack/pull/455
- docs: improve description for AWS::IAM::Group in README by @go-to-k in https://github.com/go-to-k/delstack/pull/473
- docs: add gif in README by @go-to-k in https://github.com/go-to-k/delstack/pull/476
- chore: migrate golangci to v2 by @go-to-k in https://github.com/go-to-k/delstack/pull/478
- fix(client): add condition for retry by @go-to-k in https://github.com/go-to-k/delstack/pull/480
- test: create deploy script for test with golang instead of shell by @go-to-k in https://github.com/go-to-k/delstack/pull/479
- test: use AWS CDK for Go in test scripts by @go-to-k in https://github.com/go-to-k/delstack/pull/482
- feat: support S3 Tables by @go-to-k in https://github.com/go-to-k/delstack/pull/483

## [v1.14.0](https://github.com/go-to-k/delstack/compare/v1.13.3...v1.14.0) - 2024-08-26
- ci: tweak for pr-lint by @go-to-k in https://github.com/go-to-k/delstack/pull/387
- ci: Manage labels in PR lint by @go-to-k in https://github.com/go-to-k/delstack/pull/389
- ci: tweak for semantic-pull-request workflow by @go-to-k in https://github.com/go-to-k/delstack/pull/390
- ci: fix bug that labels are not created by @go-to-k in https://github.com/go-to-k/delstack/pull/391
- ci: ignore lint on tagpr PR by @go-to-k in https://github.com/go-to-k/delstack/pull/392
- ci: add revert type in prlint by @go-to-k in https://github.com/go-to-k/delstack/pull/394
- ci: change token for tagpr by @go-to-k in https://github.com/go-to-k/delstack/pull/397
- ci: don't run CI in PR actions by @go-to-k in https://github.com/go-to-k/delstack/pull/398
- ci: add error linters by @go-to-k in https://github.com/go-to-k/delstack/pull/395
- ci: change token for tagpr by @go-to-k in https://github.com/go-to-k/delstack/pull/400
- feat(io): redesign UI implementation with a new library by @go-to-k in https://github.com/go-to-k/delstack/pull/393

## [v1.13.3](https://github.com/go-to-k/delstack/compare/v1.13.2...v1.13.3) - 2024-08-16
- ci(deps): upgrade to goreleaser-action@v6 by @go-to-k in https://github.com/go-to-k/delstack/pull/384
- ci: PR-Lint for PR titles by @go-to-k in https://github.com/go-to-k/delstack/pull/386

## [v1.13.1](https://github.com/go-to-k/delstack/compare/v1.13.0...v1.13.1) - 2024-08-16
- chore: use math/rand/v2 by @go-to-k in https://github.com/go-to-k/delstack/pull/377
- chore: use new gomock by @go-to-k in https://github.com/go-to-k/delstack/pull/378
- ci: add linter by @go-to-k in https://github.com/go-to-k/delstack/pull/379
- ci: use tagpr by @go-to-k in https://github.com/go-to-k/delstack/pull/380

## [v1.13.0](https://github.com/go-to-k/delstack/compare/v1.12.0...v1.13.0) - 2024-08-15
- feat(operation): unsupport IAM role because it can be deleted by normal deletion now by @go-to-k in https://github.com/go-to-k/delstack/pull/369
- chore(deps): bump github.com/urfave/cli/v2 from 2.25.0 to 2.27.4 by @dependabot in https://github.com/go-to-k/delstack/pull/367
- test: improve testdata by @go-to-k in https://github.com/go-to-k/delstack/pull/372
- fix: BackVault deletion fails by @go-to-k in https://github.com/go-to-k/delstack/pull/371
- fix: DeleteBucket error on Directory Buckets by @go-to-k in https://github.com/go-to-k/delstack/pull/374

## [v1.12.0](https://github.com/go-to-k/delstack/compare/v1.11.0...v1.12.0) - 2024-08-13
- chore(deps): bump goreleaser/goreleaser-action from 5 to 6 by @dependabot in https://github.com/go-to-k/delstack/pull/348
- chore(deps): bump github.com/rs/zerolog from 1.32.0 to 1.33.0 by @dependabot in https://github.com/go-to-k/delstack/pull/359
- chore(deps): bump github.com/aws/aws-sdk-go-v2/service/ecr from 1.31.0 to 1.32.0 by @dependabot in https://github.com/go-to-k/delstack/pull/364
- chore(deps): bump golang.org/x/sync from 0.5.0 to 0.8.0 by @dependabot in https://github.com/go-to-k/delstack/pull/365
- feat(operator): support IAM Groups by @go-to-k in https://github.com/go-to-k/delstack/pull/368

## [v1.11.0](https://github.com/go-to-k/delstack/compare/v1.10.0...v1.11.0) - 2024-08-07
- chore(client): remove ListObjectVersions method by @go-to-k in https://github.com/go-to-k/delstack/pull/360
- test(client): remove unused functions by @go-to-k in https://github.com/go-to-k/delstack/pull/361
- test: fix region for ecr in deploy.sh by @go-to-k in https://github.com/go-to-k/delstack/pull/362
- refactor(client): change unused methods from operator to private by @go-to-k in https://github.com/go-to-k/delstack/pull/366
- feat(operator): support Directory Buckets for S3 Express One Zone by @go-to-k in https://github.com/go-to-k/delstack/pull/363

## [v1.10.0](https://github.com/go-to-k/delstack/compare/v1.9.0...v1.10.0) - 2024-08-01
- chore(deps): update AWS SDK versions by @go-to-k in https://github.com/go-to-k/delstack/pull/355
- feat(client): retry on APIs other than DeleteObjects in S3 client by @go-to-k in https://github.com/go-to-k/delstack/pull/357
- refactor(client): retryer in IAM client by @go-to-k in https://github.com/go-to-k/delstack/pull/356

## [v1.9.0](https://github.com/go-to-k/delstack/compare/v1.8.0...v1.9.0) - 2024-07-21
- chore: change config of brews in .goreleaser.yaml by @go-to-k in https://github.com/go-to-k/delstack/pull/346
- chore(deps): bump github.com/aws/aws-sdk-go-v2/service/cloudformation from 1.39.1 to 1.47.0 by @dependabot in https://github.com/go-to-k/delstack/pull/337
- chore(deps): bump github.com/aws/aws-sdk-go-v2/service/iam from 1.27.2 to 1.31.1 by @dependabot in https://github.com/go-to-k/delstack/pull/336
- chore(deps): bump actions/cache from 3 to 4 by @dependabot in https://github.com/go-to-k/delstack/pull/315
- chore(deps): bump actions/upload-artifact from 3 to 4 by @dependabot in https://github.com/go-to-k/delstack/pull/303
- chore(deps): bump go.uber.org/goleak from 1.2.1 to 1.3.0 by @dependabot in https://github.com/go-to-k/delstack/pull/264
- chore(deps): bump github.com/rs/zerolog from 1.30.0 to 1.32.0 by @dependabot in https://github.com/go-to-k/delstack/pull/317
- feat(client): improve deletion logic for S3 by @go-to-k in https://github.com/go-to-k/delstack/pull/347

## [v1.8.0](https://github.com/go-to-k/delstack/compare/v1.7.1...v1.8.0) - 2024-03-27
- feat(operation): check all stacks for TerminationProtection before starting deletion when multiple stacks by @go-to-k in https://github.com/go-to-k/delstack/pull/345

## [v1.7.1](https://github.com/go-to-k/delstack/compare/v1.7.0...v1.7.1) - 2024-03-25
- chore(action): tweak for handling stack names with spaces by @go-to-k in https://github.com/go-to-k/delstack/pull/343

## [v1.7.0](https://github.com/go-to-k/delstack/compare/v1.6.0...v1.7.0) - 2024-03-24
- feat(action): can specify multiple stacks in GitHub Actions by @go-to-k in https://github.com/go-to-k/delstack/pull/342

## [v1.6.0](https://github.com/go-to-k/delstack/compare/v1.5.0...v1.6.0) - 2024-03-23
- chore: add PR template by @go-to-k in https://github.com/go-to-k/delstack/pull/309
- docs: aqua install in README by @go-to-k in https://github.com/go-to-k/delstack/pull/314
- chore(operation): add an issue link in the unsupported error message by @go-to-k in https://github.com/go-to-k/delstack/pull/338
- feat(app): multiple stacks deletion by @go-to-k in https://github.com/go-to-k/delstack/pull/341

## [v1.5.0](https://github.com/go-to-k/delstack/compare/v1.4.2...v1.5.0) - 2023-12-22
- feat(io): keep filter for resource types selection active in interactive mode by @go-to-k in https://github.com/go-to-k/delstack/pull/308

## [v1.4.2](https://github.com/go-to-k/delstack/compare/v1.4.1...v1.4.2) - 2023-12-22
- fix(io): trim spaces from stack name selection filter in interactive mode by @go-to-k in https://github.com/go-to-k/delstack/pull/307

## [v1.4.1](https://github.com/go-to-k/delstack/compare/v1.4.0...v1.4.1) - 2023-12-08
- chore(app): change message for stack name selection when interactive mode by @go-to-k in https://github.com/go-to-k/delstack/pull/299

## [v1.4.0](https://github.com/go-to-k/delstack/compare/v1.3.0...v1.4.0) - 2023-12-08
- feat(operation): do not display stacks with delete protection in the interactive mode by @go-to-k in https://github.com/go-to-k/delstack/pull/296
- feat(operation): throws error if a stack with XxxInProgress is specified by @go-to-k in https://github.com/go-to-k/delstack/pull/298

## [v1.3.0](https://github.com/go-to-k/delstack/compare/v1.2.0...v1.3.0) - 2023-12-07
- feat(install): Use Script Install by @go-to-k in https://github.com/go-to-k/delstack/pull/292

## [v1.2.0](https://github.com/go-to-k/delstack/compare/v1.1.2...v1.2.0) - 2023-12-07
- chore(client): upgrade aws-sdk-go-v2/service/s3 to v1.47.3 and fix a breaking change by the version by @go-to-k in https://github.com/go-to-k/delstack/pull/291
- chore(deps): bump actions/setup-go from 4 to 5 by @dependabot in https://github.com/go-to-k/delstack/pull/289

## [v1.1.2](https://github.com/go-to-k/delstack/compare/v1.1.1...v1.1.2) - 2023-11-17
- docs: fix a default region in README by @go-to-k in https://github.com/go-to-k/delstack/pull/258
- chore(deps): aws sdk version up to 1.23.0 by @go-to-k in https://github.com/go-to-k/delstack/pull/263
- chore(deps): bump golang.org/x/sync from 0.3.0 to 0.5.0 by @dependabot in https://github.com/go-to-k/delstack/pull/254
- chore(deps): bump goreleaser/goreleaser-action from 4 to 5 by @dependabot in https://github.com/go-to-k/delstack/pull/234
- chore(deps): bump actions/checkout from 3 to 4 by @dependabot in https://github.com/go-to-k/delstack/pull/233

## [v1.1.1](https://github.com/go-to-k/delstack/compare/v1.1.0...v1.1.1) - 2023-10-29
- chore: minor improvement for keyword search by @go-to-k in https://github.com/go-to-k/delstack/pull/247

## [v1.1.0](https://github.com/go-to-k/delstack/compare/v1.0.4...v1.1.0) - 2023-10-08
- docs: change version sample for github actions by @go-to-k in https://github.com/go-to-k/delstack/pull/227
- docs: change GitHub Actions sample by @go-to-k in https://github.com/go-to-k/delstack/pull/228
- chore(deps): bump github.com/aws/aws-sdk-go-v2 from 1.20.3 to 1.21.0 by @dependabot in https://github.com/go-to-k/delstack/pull/213
- docs: Resource Types description in README by @go-to-k in https://github.com/go-to-k/delstack/pull/229
- test: add goleak by @go-to-k in https://github.com/go-to-k/delstack/pull/231
- ci: fix coverage report path by @go-to-k in https://github.com/go-to-k/delstack/pull/232
- chore: go version to 1.21 by @go-to-k in https://github.com/go-to-k/delstack/pull/243

## [v1.0.4](https://github.com/go-to-k/delstack/compare/v1.0.3...v1.0.4) - 2023-08-27
- fix: action shell by @go-to-k in https://github.com/go-to-k/delstack/pull/226

## [v1.0.3](https://github.com/go-to-k/delstack/compare/v1.0.2...v1.0.3) - 2023-08-27
- chore: add with in custom action by @go-to-k in https://github.com/go-to-k/delstack/pull/225

## [v1.0.2](https://github.com/go-to-k/delstack/compare/v1.0.1...v1.0.2) - 2023-08-26
- docs: change github actions sample by @go-to-k in https://github.com/go-to-k/delstack/pull/223
- chore: github action run commands by @go-to-k in https://github.com/go-to-k/delstack/pull/224
