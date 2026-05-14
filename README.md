# action-request-id-token

A GitHub Actions Composite Action that retrieves a GitHub OIDC ID token.

## Overview

This action requests a JWT ID token from the GitHub Actions OIDC endpoint. The token is automatically masked so it will not appear in workflow logs.

## Prerequisites

The workflow must have permission to read the OIDC token:

```yaml
permissions:
  id-token: write
```

## Usage

```yaml
steps:
  - name: Request ID Token
    id: request-token
    uses: sinofseven/action-request-id-token@v1
    with:
      audience: your-audience

  - name: Use token
    run: echo "Token acquired"
    env:
      JWT_TOKEN: ${{ steps.request-token.outputs.jwt-token }}
```

## Inputs

| Name | Description | Required | Default |
|------|-------------|----------|---------|
| `audience` | OIDC audience | false | `audience` |

## Outputs

| Name | Description |
|------|-------------|
| `jwt-token` | The retrieved JWT token |

## Example

### Federating with an external service such as AWS

```yaml
name: Deploy

on:
  push:
    branches:
      - main

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Request ID Token
        id: request-token
        uses: sinofseven/action-request-id-token@v1.0.0
        with:
          audience: sts.amazonaws.com

      - name: Use token
        run: |
          echo "JWT Token acquired successfully"
        env:
          JWT_TOKEN: ${{ steps.request-token.outputs.jwt-token }}
```

## License

[MIT](LICENSE)
