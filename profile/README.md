# Chocala

**Recognition at work, as quick as a like.** Chocala is a SaaS where the members of an organization give
each other kudos against the values their company chooses, within a quota the company sets.

This organization holds Chocala's code. It is public as a portfolio of how the product is designed, built
and run: every decision is written down, every diagram can be edited, and every change goes through a
reviewed pull request. All rights reserved.

## What runs today

[![Chocala on AWS: what is deployed, by repository and CloudFormation stack](https://raw.githubusercontent.com/chocala-cloud/ai-product-engineering-context/main/infrastructure/aws-architecture-current.drawio.svg)](https://github.com/chocala-cloud/ai-product-engineering-context/blob/main/infrastructure/aws-architecture.md)

The landing page, sign-in through a backend-for-frontend that keeps the session on the server, and the
first step of onboarding. They run serverless on AWS, in one account for development and one for
production: Amplify Hosting, API Gateway, Lambda, DynamoDB and Cognito, all written with the AWS CDK.

## The repositories

| Repository                                                                                        | What it does                                                                                              |
| ------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| [ai-product-engineering-context](https://github.com/chocala-cloud/ai-product-engineering-context) | **Start here.** The decisions (ADRs and BDRs), the architecture, the flows and the method behind the rest |
| [web-subscriptions](https://github.com/chocala-cloud/web-subscriptions)                           | The landing page and the subscriptions app: a Next.js monorepo on Amplify Hosting                         |
| [cdk-bff-subscriptions](https://github.com/chocala-cloud/cdk-bff-subscriptions)                   | The web's entry to the API: sign-in, the session, and the authorizer in front of every route              |
| [cdk-modulith-core](https://github.com/chocala-cloud/cdk-modulith-core)                           | The domain as a modular monolith, one HTTP function per module; today the person module                   |
| [cdk-platform-infra](https://github.com/chocala-cloud/cdk-platform-infra)                         | The shared base: DNS, certificates, Cognito and its email, and the event bus                              |

## Where it is heading

The mobile app becomes the main place to give a kudo, and Slack and Teams let people give one without
leaving the chat. Organizations, teams, plans and the kudos themselves come next. The agreed target is
told in
[one view](https://github.com/chocala-cloud/ai-product-engineering-context/blob/main/architecture/target-system.md),
with each piece linked to the decision behind it.

## How it is built

- **Decisions before code.** Every business and architecture decision is a BDR or an ADR in the context
  repository, and a feature starts from them.
- **Documentation as code.** It is structured with arc42 and C4, and written to be read by people and by
  AI assistants alike.
- **Delivery.**
  - GitHub Actions reach AWS through OIDC, so no AWS key is stored anywhere.
  - Each environment has its own AWS account.
  - `main` changes only through a reviewed pull request.
  - Production is released by a tag that only the owner can create.

---

© 2026 [Anderson Gonzalez](https://github.com/Zewenaco). All rights reserved.
