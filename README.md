# deploy-workflows
Central GitHub Actions workflows for deploying to S3. They sign in to AWS with GitHub OIDC, so no AWS keys are stored or passed in.

```yaml
jobs:
  deploy:
    permissions: { contents: read, id-token: write }
    uses: Tkgumbo0/deploy-workflows/.github/workflows/deploy-to-s3.yml@<commit sha>
    with:
      role-arn: ${{ vars.AWS_DEPLOY_ROLE_ARN }}
      aws-region: ${{ vars.AWS_REGION }}
    secrets:
      S3_BUCKET_NAME: ${{ secrets.S3_BUCKET_NAME }}
  document:
    permissions: { contents: read, id-token: write }
    uses: Tkgumbo0/deploy-workflows/.github/workflows/document-commit.yml@<commit sha>
    with:
      role-arn: ${{ vars.AWS_DEPLOY_ROLE_ARN }}
      aws-region: ${{ vars.AWS_REGION }}
```

The AWS role only trusts the listed caller repos on `main`.
