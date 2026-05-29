# YAML Anchors & Aliases - GitHub Actions Reference

## Concepto

YAML anchors (`&`) y aliases (`*`) permiten reutilizar contenido dentro del mismo archivo.

## Caso A: Reutilizar configuración de steps

```yaml
# ❌ Sin anchors (repetición)
jobs:
  test-frontend:
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "18"
          cache: npm
      - run: npm ci
      - run: npm test
  
  test-backend:
    steps:
      - uses: actions/checkout@v4  # 👈 Repetido
      - uses: actions/setup-node@v4  # 👈 Repetido
        with:  # 👈 Repetido
          node-version: "18"
          cache: npm
      - run: npm ci  # 👈 Repetido
      - run: npm test  # 👈 Repetido

# ✅ Con anchors (limpio)
.common_setup: &common_setup
  - uses: actions/checkout@v4
  - uses: actions/setup-node@v4
    with:
      node-version: "18"
      cache: npm
  - run: npm ci

jobs:
  test-frontend:
    steps:
      - *common_setup
      - run: npm test
  
  test-backend:
    steps:
      - *common_setup
      - run: npm test
```

## Caso B: Reutilizar configuración de jobs

```yaml
# ❌ Sin anchors
jobs:
  lint-frontend:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm run lint
  
  lint-backend:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm run lint

# ✅ Con anchors
.lint_job: &lint_job
  runs-on: ubuntu-latest
  permissions:
    contents: read
  steps:
    - uses: actions/checkout@v4
    - run: npm ci && npm run lint

jobs:
  lint-frontend:
    <<: *lint_job  # 👈 Usar como base y extender

  lint-backend:
    <<: *lint_job
```

## Caso C: Extender con sobrescritura

```yaml
.ubuntu_job: &ubuntu_job
  runs-on: ubuntu-latest
  permissions:
    contents: read

jobs:
  test-ubuntu:
    <<: *ubuntu_job
    # Hereda: runs-on, permissions
    steps:
      - run: npm test
  
  build-ubuntu:
    <<: *ubuntu_job
    timeout-minutes: 30  # 👈 Adicional/sobrescribe
    steps:
      - run: npm build
```

## Limitaciones

### Limitación 1: No puede haber YAML después de alias

```yaml
# ❌ Error
steps:
  - *common_steps
  - run: extra step  # 👈 No se puede agregar

# ✅ Correcto
steps:
  - run: extra step
  - *common_steps
```

### Limitación 2: No sobrescribir parcialmente

```yaml
# ❌ No funciona (intenta sobrescribir dentro del alias)
jobs:
  test:
    <<: *common_job
    steps:
      - *common_steps
      - run: extra  # 👈 No se fusiona, reemplaza
```

## Alternativas Modernas

GitHub Actions ahora recomienda **workflows reutilizables** en lugar de YAML anchors:

### YAML Anchors (⚠️ Limitado)
```yaml
.common: &common
  runs-on: ubuntu-latest
  steps:
    - run: npm test

jobs:
  test1:
    <<: *common
```

### Reusable Workflows (✅ Recomendado)
```yaml
# .github/workflows/reusable-test.yml
on:
  workflow_call:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: npm test

# main.yml
jobs:
  call-test:
    uses: ./.github/workflows/reusable-test.yml
```

**Ventajas de Reusable Workflows**:
- ✅ Reutilización entre archivos
- ✅ Inputs/outputs explícitos
- ✅ Mejor documentación
- ✅ Versionamiento posible
- ✅ Mayor control
- ✅ Escalable a enterprise

## Resumen

| Aspecto | YAML Anchors | Reusable Workflows |
|--------|--------------|-------------------|
| **Dentro del archivo** | ✅ | ❌ |
| **Entre archivos** | ❌ | ✅ |
| **Inputs/outputs** | ❌ | ✅ |
| **Versionamiento** | ❌ | ✅ |
| **Documentación** | Pobre | Excelente |
| **Escalabilidad** | Limitada | Enterprise |
| **Recomendado** | Casos simples | Producción |

---

**Recomendación**: Usar **reusable workflows** para enterprise, no YAML anchors.
