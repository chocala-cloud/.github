# Chocala

**Recognition at work, as quick as a like.** Chocala is a SaaS where the members of an organization give
each other kudos against the values their company chooses, within a quota the company sets. This
organization holds its code: five repositories, public as a portfolio, all rights reserved.

| Repository                                                                                        | What it does                                                                                 | CI                                                                                                                                                                                               |
| ------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [ai-product-engineering-context](https://github.com/chocala-cloud/ai-product-engineering-context) | **Start here.** The decisions, the architecture, the flows and the method behind the rest    | [![validate](https://github.com/chocala-cloud/ai-product-engineering-context/actions/workflows/validate.yml/badge.svg)](https://github.com/chocala-cloud/ai-product-engineering-context/actions) |
| [web-subscriptions](https://github.com/chocala-cloud/web-subscriptions)                           | The landing page and the subscriptions app: a Next.js monorepo on Amplify Hosting            | [![CI](https://github.com/chocala-cloud/web-subscriptions/actions/workflows/ci.yml/badge.svg)](https://github.com/chocala-cloud/web-subscriptions/actions)                                       |
| [cdk-bff-subscriptions](https://github.com/chocala-cloud/cdk-bff-subscriptions)                   | The web's entry to the API: sign-in, the session, and the authorizer in front of every route | [![CI](https://github.com/chocala-cloud/cdk-bff-subscriptions/actions/workflows/ci.yml/badge.svg)](https://github.com/chocala-cloud/cdk-bff-subscriptions/actions)                               |
| [cdk-modulith-core](https://github.com/chocala-cloud/cdk-modulith-core)                           | The domain as a modular monolith, one HTTP function per module; today the person module      | [![CI](https://github.com/chocala-cloud/cdk-modulith-core/actions/workflows/ci.yml/badge.svg)](https://github.com/chocala-cloud/cdk-modulith-core/actions)                                       |
| [cdk-platform-infra](https://github.com/chocala-cloud/cdk-platform-infra)                         | The shared base: DNS, certificates, Cognito and its email, and the event bus                 | [![CI](https://github.com/chocala-cloud/cdk-platform-infra/actions/workflows/ci.yml/badge.svg)](https://github.com/chocala-cloud/cdk-platform-infra/actions)                                     |

## Why it exists

Recognition works when it is quick and public, and most tools make it slow. Chocala makes a kudo as
quick as a like. It is tied to the company's values and limited by a quota the company sets
([BDR-001](https://github.com/chocala-cloud/ai-product-engineering-context/blob/main/business-decisions/BDR-001-kudos-recognition-rules.md)).
Plans are priced per person, and only the free plan caps the kudos
([BDR-003](https://github.com/chocala-cloud/ai-product-engineering-context/blob/main/business-decisions/BDR-003-plans-priced-per-person.md)).

The code is public so that anyone can see how the product is designed, built and run
([BDR-006](https://github.com/chocala-cloud/ai-product-engineering-context/blob/main/business-decisions/BDR-006-public-repositories-one-organization-per-product.md)):

- every decision is written down as a business or architecture record before it is built;
- every diagram can be edited in draw.io;
- every change reaches `main` through a reviewed pull request.

## Architecture

[![Chocala on AWS: what is deployed, by repository and CloudFormation stack](https://raw.githubusercontent.com/chocala-cloud/ai-product-engineering-context/main/infrastructure/aws-architecture-current.drawio.svg)](https://github.com/chocala-cloud/ai-product-engineering-context/blob/main/infrastructure/aws-architecture.md)

The diagram shows what is deployed, read from each repository's `main` on 2026-12-01. It runs serverless
on AWS, in one account for development and one for production, all written with the AWS CDK:

- **`web-subscriptions`** serves the landing page and the subscriptions app from Amplify Hosting, with
  server-side rendering. The app proxies `/api/*` to the BFF.
- **`cdk-bff-subscriptions`** holds the HTTP API. Its `auth` function signs people in through Cognito and
  keeps the session in DynamoDB, so the browser holds only a cookie. Its session authorizer runs before
  every `/v1/*` route.
- **`cdk-modulith-core`** holds the domain modules. Each registers its own routes on the BFF's API;
  today that is the person module.
- **`cdk-platform-infra`** holds what every repository shares: Route 53, the certificate, the Cognito user
  pool with SES for its email, and the event bus. The repositories read each other's identifiers from
  SSM Parameter Store at deploy time.

The agreed target is told in
[one view](https://github.com/chocala-cloud/ai-product-engineering-context/blob/main/architecture/target-system.md).
It adds the mobile app as the main place to give a kudo, Slack and Teams as channels, and the
organizations, subscriptions, billing and kudos modules.

## Costs

Measured in AWS Cost Explorer for November 2026, in US dollars, per environment:

| Repository                                             | Development | Production |
| ------------------------------------------------------ | ----------: | ---------: |
| `cdk-platform-infra`: Route 53, origin-verify secret   |        1.30 |       1.31 |
| `cdk-bff-subscriptions`: KMS key, two secrets          |        1.65 |       1.29 |
| `web-subscriptions`: Amplify Hosting, GitHub token     |        0.63 |       0.85 |
| `cdk-modulith-core`: Lambda and DynamoDB, in free tier |       <0.01 |      <0.01 |
| Shared: CloudWatch alarms, S3 for the CDK assets       |        0.18 |       0.26 |
| Tax                                                    |        0.79 |       0.78 |
| **The whole organization**                             |    **4.56** |   **4.49** |

Each repository's README breaks its row down by service. The split is by service, because the `Project`
tag on every stack is not yet a cost allocation tag. The rows are rounded, and the total is Cost
Explorer's.

## Getting started

Start with the
[context repository](https://github.com/chocala-cloud/ai-product-engineering-context#how-to-read-this-repository):
it explains the product, the decisions and how to read them. Each code repository's README has its own
getting started, and every one of them runs its checks without an AWS account. To see the product on your
machine, run the web in mock mode:

```bash
git clone https://github.com/chocala-cloud/web-subscriptions.git && cd web-subscriptions
mise trust && mise install && pnpm install
cp apps/landing/.env.example apps/landing/.env.local
cp apps/subscriptions/.env.example apps/subscriptions/.env.local
pnpm dev    # landing on :3000, subscriptions on :3001
```

Commands verified on 2026-12-06.

## Deploy

The four code repositories deliver the same way; the context repository deploys nothing:

- **Development** deploys on every merge to `main`.
- **Production** deploys from a `v*.*.*` tag. Only the owner can create one, and the deploy waits for the
  owner's approval in the GitHub environment `production`. `web-subscriptions` has both gates today; the
  three CDK repositories get the approval once their deploy roles move to the environment
  ([ADR-022](https://github.com/chocala-cloud/ai-product-engineering-context/blob/main/decisions/ADR-022-production-releases-approved-by-the-owner.md)).
- **Credentials.** GitHub Actions reaches AWS through OIDC, so no AWS key is stored anywhere; people use
  AWS SSO. Each environment is its own AWS account.

The pipelines are described in the context repository's
[CI/CD page](https://github.com/chocala-cloud/ai-product-engineering-context/blob/main/infrastructure/ci-cd-github-actions.md).

## Usage

The landing page is live at [chocala.cloud](https://chocala.cloud), and the app at
[app.chocala.cloud](https://app.chocala.cloud). Its screens, from sign-in to onboarding, are shown in the
[web repository's README](https://github.com/chocala-cloud/web-subscriptions#usage).

## Tests

Every repository gates its pull requests on its own checks, and the `main` ruleset makes them required:

| Repository                       | What its checks prove                                                                               |
| -------------------------------- | --------------------------------------------------------------------------------------------------- |
| `ai-product-engineering-context` | Frontmatter, links, cross-repository paths, the constraints digest, formatting and Markdown lint    |
| `web-subscriptions`              | Lint, types, unit and integration tests with an 80% coverage gate, the build and Playwright E2E     |
| `cdk-bff-subscriptions`          | Types, import contracts, unit, integration, functional and packaging tests, synth and `cdk diff`    |
| `cdk-modulith-core`              | The same five layers as the BFF, synth and `cdk diff`                                               |
| `cdk-platform-infra`             | Types, import contracts, configuration and stack-template tests at 100% coverage, synth, `cdk diff` |

## Security

- **No long-lived credentials.** OIDC for CI, SSO for people, and every secret in AWS Secrets Manager.
- **Every repository has** private vulnerability reporting, secret scanning with push protection, and
  Dependabot alerts and security updates.
- **`main` is protected everywhere.** Changes come only through a pull request with an approval and the
  required checks; force pushes and deletions are blocked. Workflows from external contributors wait for
  approval.
- **Reporting a vulnerability:** use the Security tab of the affected repository, _Report a
  vulnerability_, rather than a public issue.

## Contributing

Contributions are by invitation, and issues are welcome in each repository. Branches, commits and pull
requests follow the context repository's
[`CONTRIBUTING.md`](https://github.com/chocala-cloud/ai-product-engineering-context/blob/main/CONTRIBUTING.md).

## Status

Deployed in both environments today: the landing page, sign-in, and the first step of onboarding. Next:
the MVP's first steps, which are the organization, its teams, a guided tour and the first kudo
([BDR-005](https://github.com/chocala-cloud/ai-product-engineering-context/blob/main/business-decisions/BDR-005-mvp-first-steps.md)).

## Licence

© 2026 [Anderson Gonzalez](https://github.com/Zewenaco). All rights reserved.
