# GitHub Actions Enterprise - Quick Reference (Cheat Sheet)

## Workflow Básico

```yaml
name: CI Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      checks: write
    steps:
      - uses: actions/checkout@v4
      - run: npm test
```

---

## Selective Execution (Detectar cambios)

```yaml
detect-changes:
  runs-on: ubuntu-latest
  outputs:
    frontend-changed: ${{ steps.changes.outputs.frontend }}
    backend-changed: ${{ steps.changes.outputs.backend }}
  steps:
    - uses: actions/checkout@v4
      with:
        fetch-depth: 0
    
    - id: changes
      run: |
        MERGE_BASE=$(git merge-base ${{ github.event.before }} HEAD)
        FRONTEND=$(git diff --quiet $MERGE_BASE HEAD -- frontend/ && echo "false" || echo "true")
        BACKEND=$(git diff --quiet $MERGE_BASE HEAD -- backend/ && echo "false" || echo "true")
        echo "frontend=$FRONTEND" >> $GITHUB_OUTPUT
        echo "backend=$BACKEND" >> $GITHUB_OUTPUT

test-frontend:
  needs: detect-changes
  if: needs.detect-changes.outputs.frontend-changed == 'true'
  # ... steps
```

---

## Reusable Workflow

### Definir

```yaml
# .github/workflows/reusable-test.yml
name: Reusable Test

on:
  workflow_call:
    inputs:
      component:
        required: true
        type: string
      coverage-threshold:
        required: false
        type: string
        default: "70"
    outputs:
      coverage:
        value: ${{ jobs.test.outputs.coverage }}

jobs:
  test:
    runs-on: ubuntu-latest
    outputs:
      coverage: ${{ steps.coverage.outputs.percentage }}
    steps:
      - uses: actions/checkout@v4
      - run: npm test
      - id: coverage
        run: echo "percentage=85%" >> $GITHUB_OUTPUT
```

### Usar

```yaml
test-frontend:
  uses: ./.github/workflows/reusable-test.yml
  with:
    component: frontend
    coverage-threshold: "80"

deploy:
  needs: test-frontend
  run: echo "Coverage: ${{ needs.test-frontend.outputs.coverage }}"
```

---

## Permissions: Principios

```yaml
# 1. Global: Mínimos
permissions:
  contents: read

# 2. Por job: Específicos
jobs:
  test:
    permissions:
      contents: read
      checks: write
  
  deploy:
    permissions:
      deployments: write
      id-token: write
```

---

## Matrix Strategy

### Básico

```yaml
strategy:
  matrix:
    node: [18, 20, 22]
    os: [ubuntu-latest, macos-latest]
# Genera: 3 × 2 = 6 jobs

jobs:
  build:
    runs-on: ${{ matrix.os }}
    steps:
      - run: echo "Node ${{ matrix.node }}"
```

### Optimizado (Include/Exclude)

```yaml
strategy:
  matrix:
    include:
      - node: 18
        os: ubuntu-latest
      - node: 20
        os: ubuntu-latest
      - node: 20
        os: macos-latest
    exclude:
      - node: 22
        os: windows-latest
```

---

## Version Pinning (Security)

```yaml
# ❌ No seguro
- uses: actions/checkout
- uses: actions/setup-node

# ✅ Seguro
- uses: actions/checkout@v4
- uses: actions/setup-node@v4
- uses: aquasecurity/trivy-action@0.23.0  # Exact es mejor
```

---

## Cache

```yaml
- name: Setup Node
  uses: actions/setup-node@v4
  with:
    node-version: 18
    cache: npm
    cache-dependency-path: package-lock.json

# O manual
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-node-
```

---

## Artifacts

```yaml
# Subir
- uses: actions/upload-artifact@v4
  with:
    name: test-results
    path: coverage/
    retention-days: 7

# Descargar
- uses: actions/download-artifact@v4
  with:
    name: test-results
    path: ./artifacts
```

---

## Environment & Approval

```yaml
deploy:
  environment:
    name: production
    url: https://api.globalfin.com
  
  # En Settings → Environments → production:
  # - Require a review before deploying ✅
  # - Limit deployment branches: main ✅
```

---

## OIDC (Best Practice)

```yaml
permissions:
  id-token: write

jobs:
  deploy:
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      
      - name: Configure AWS
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456:role/GitHubRole
          aws-region: us-east-1
          # No secrets! Token temporal
```

---

## Concurrency

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

# Efecto:
# - Solo 1 workflow por rama
# - Cancela workflow anterior si hay push nuevo
```

---

## Conditions

```yaml
# Success/Failure
if: success()
if: failure()
if: always()

# Contexts
if: github.ref == 'refs/heads/main'
if: github.event_name == 'pull_request'
if: github.actor == 'dependabot[bot]'
if: matrix.os == 'ubuntu-latest'

# Needs
if: needs.previous-job.result == 'success'
if: needs.previous-job.outputs.status == 'ready'

# Combinado
if: github.event_name == 'push' && success()
```

---

## Self-Hosted Runners

```yaml
# GitHub-hosted
runs-on: ubuntu-latest
runs-on: macos-latest
runs-on: windows-latest

# Self-hosted (basic)
runs-on: [self-hosted]

# Self-hosted (labeled)
runs-on: [self-hosted, linux, x64]
runs-on: [self-hosted, staging]
runs-on: [self-hosted, gpu, production]
```

---

## Outputs

### Job Output

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      build-id: ${{ steps.build.outputs.id }}
    steps:
      - id: build
        run: echo "id=abc123" >> $GITHUB_OUTPUT

  deploy:
    needs: build
    run: echo "Built: ${{ needs.build.outputs.build-id }}"
```

---

## Secrets vs Vars

```yaml
# Secrets (oculto, enmascarado)
env:
  API_KEY: ${{ secrets.API_KEY }}
run: echo "Key: ${{ secrets.API_KEY }}"  # Enmascarado en logs

# Vars (público)
env:
  ENV: ${{ vars.ENVIRONMENT }}
run: echo "Env: ${{ vars.ENVIRONMENT }}"  # Visible
```

---

## GitHub Script

```yaml
- uses: actions/github-script@v7
  with:
    script: |
      github.rest.issues.createComment({
        issue_number: context.issue.number,
        owner: context.repo.owner,
        repo: context.repo.repo,
        body: '✅ Tests passed'
      })
```

---

## Markdown Summary

```yaml
- run: |
    echo "# Build Report" >> $GITHUB_STEP_SUMMARY
    echo "- Status: ✅ Success" >> $GITHUB_STEP_SUMMARY
    echo "| Platform | Result |" >> $GITHUB_STEP_SUMMARY
    echo "|----------|--------|" >> $GITHUB_STEP_SUMMARY
    echo "| Linux | ✅ |" >> $GITHUB_STEP_SUMMARY
```

---

## Troubleshooting Common Issues

### Deploy no ejecuta

```yaml
deploy:
  needs: test                    # ← Falta
  if: success()                  # ← Falta o incorrecto
  environment: production        # ← Approval pendiente
  permissions:                   # ← Insuficientes
    deployments: write
```

### Matrix genera demasiados jobs

```yaml
# ❌ 12 jobs (3×2×2)
strategy:
  matrix:
    node: [18, 20, 22]
    os: [ubuntu, macos]
    arch: [x64, arm64]

# ✅ 4 jobs (include específico)
strategy:
  matrix:
    include:
      - node: 18
        os: ubuntu
        arch: x64
```

### Outputs no se reciben

```yaml
# ❌ Output no en workflow_call
on:
  workflow_call:

# ✅ Definir output
on:
  workflow_call:
    outputs:
      result:
        value: ${{ jobs.build.outputs.result }}

jobs:
  build:
    outputs:
      result: ${{ steps.build.outputs.value }}  # ← Step con id
```

---

## Contexts

```yaml
github.*              # PR, branch, repo info
github.token          # Token de autenticación
env.*                 # Variables de entorno
vars.*                # Repository/Org variables
secrets.*             # Secrets
runner.*              # Runner info (os, arch, etc)
matrix.*              # Matrix values
needs.*               # Outputs de jobs anteriores
steps.*               # Outputs de steps anteriores
```

---

## Resources & Limits

```yaml
timeout-minutes: 30           # Per job
concurrency:
  group: ${{ github.ref }}
  max-parallel: 5            # Matrix limit

# Artifacts
retention-days: 7            # Default 90 días
```

---

## Workflow Dispatch (Manual)

```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Environment'
        required: true
        default: 'staging'

jobs:
  deploy:
    run: echo "Deploying to ${{ github.event.inputs.environment }}"
```

---

## Recommended Structure

```
.github/
├── workflows/
│   ├── reusable-test.yml
│   ├── reusable-build.yml
│   ├── main-ci.yml
│   ├── security.yml
│   └── deploy.yml
└── actions/
    ├── setup-env/
    │   └── action.yml
    └── deploy/
        └── action.yml
```

---

## Checklist Antes de Merge

- [ ] ✅ Workflows tienen `permissions` definidos
- [ ] ✅ External actions tienen version pinned
- [ ] ✅ Secrets no aparecen en logs
- [ ] ✅ OIDC usado en lugar de secrets (si aplica)
- [ ] ✅ Matrix está optimizado (include/exclude)
- [ ] ✅ Outputs bien definidos (si reusable)
- [ ] ✅ Condiciones correctas (if statements)
- [ ] ✅ Environment aprobaciones configuradas (prod)
- [ ] ✅ Artifacts retención configurada
- [ ] ✅ Documentación en README

---

**En duda?** Consultar main [README.md](README.md)
