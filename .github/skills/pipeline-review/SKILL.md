---
name: pipeline-review
description: Review GitHub Actions CI/CD pipelines
  for correctness, reliability, security and consistency.
  Use when creating, reviewing or modifying pipelines.
---

# CI/CD Pipeline Review

## Objective

Ensure that the pipeline follows reliable software
integration and delivery practices.

## Continuous Integration

1. Check that the workflow runs on pull requests
   and pushes to the main branch.
2. Ensure dependencies are installed using npm ci.
3. Ensure automated tests are executed.
4. Verify that the Docker image builds successfully.
5. Check that container smoke tests are included.

## Continuous Delivery

1. Ensure CD only runs after CI succeeds.
2. Ensure Docker images are tagged with the commit SHA.
3. Ensure the same tested image is published.
4. Verify authentication with the container registry.
5. Ensure credentials are stored securely.

## Continuous Deployment

1. Check whether a deployment environment is configured.
2. Verify the deployment mechanism.
3. Ensure health and version endpoints are checked.

## Expected output

Provide:
- Overall pipeline assessment
- Identified issues and their severity
- Recommended improvements
- Explanation of each recommendation

Do not modify files or deploy applications without approval.
Do not claim that tests passed unless they were executed.