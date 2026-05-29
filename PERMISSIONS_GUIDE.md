# GitHub Actions Permissions - Enterprise Guide

## Principio: Least Privilege (Menor Privilegio)

**Regla de Oro**: Otorgar SOLO los permisos necesarios para cada job/step.

---

## Permisos Disponibles

### 1. `contents`
- **read**: Leer archivos del repo (checkout, leer config)
- **write**: Escribir en repo (commit, push, release)
- **Casos**:
  - ✅ read: CI/CD normal (tests, builds)
  - ✅ write: Deploy que hace commit, releases automáticas

### 2. `pull-requests`
- **read**: Leer info de PRs
- **write**: Crear comentarios en PRs
- **Casos**:
  - ✅ write: Reportes de tests, comentarios automáticos

### 3. `issues`
- **read**: Leer issues
- **write**: Crear/actualizar issues
- **Casos**:
  - ✅ write: Crear issues automáticamente de fallos

### 4. `actions`
- **read**: Leer workflows
- **write**: Crear/modificar workflows (⚠️ Riesgoso)
- **Casos**:
  - ✅ read: Verificar status de otros workflows
  - ❌ write: Muy peligroso, evitar

### 5. `checks`
- **read**: Leer status checks
- **write**: Crear check runs
- **Casos**:
  - ✅ write: Reportar resultados de tests

### 6. `deployments`
- **read**: Leer deployment info
- **write**: Crear deployments
- **Casos**:
  - ✅ write: Deploy tracking en production

### 7. `statuses`
- **write**: Crear commit status
- **Casos**:
  - ✅ write: Status checks personalizados

### 8. `security-events`
- **write**: Escribir eventos de seguridad (SARIF)
- **Casos**:
  - ✅ write: Upload results de Trivy, CodeQL

### 9. `id-token`
- **write**: Generar OIDC token
- **Casos**:
  - ✅ write: OIDC para AWS, GCP, Azure

### 10. `packages`
- **read**: Leer packages
- **write**: Escribir packages (publish)
- **Casos**:
  - ✅ write: Publicar npm, Docker, nuget

### 11. `pages`
- **write**: Deploy a GitHub Pages
- **Casos**:
  - ✅ write: Publicar documentación

---

## Configuración por Escenario

### Escenario 1: CI (Tests & Linting)

```yaml
permissions:
  contents: read  # Solo leer repo

jobs:
  test:
    permissions:
      contents: read
      checks: write    # Reportar tests
    steps:
      - uses: actions/checkout@v4
      - run: npm test
```

### Escenario 2: CI + PR Comments

```yaml
permissions:
  contents: read
  pull-requests: write  # Comentar en PR

jobs:
  report:
    permissions:
      contents: read
      pull-requests: write
    steps:
      - name: Comment on PR
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              body: "Coverage: 85%"
            })
```

### Escenario 3: Deploy a Staging

```yaml
permissions:
  contents: read

jobs:
  deploy-staging:
    environment: staging
    permissions:
      contents: read
      deployments: write
    steps:
      - uses: actions/checkout@v4
      - run: npm deploy
```

### Escenario 4: Deploy a Production (Con OIDC)

```yaml
permissions:
  contents: read

jobs:
  deploy-prod:
    environment: production
    permissions:
      contents: read
      id-token: write      # ⭐ OIDC para AWS
      deployments: write
    steps:
      - uses: actions/checkout@v4
      
      - name: Assume AWS Role
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456:role/GitHubRole
          aws-region: us-east-1
      
      - run: npm deploy
```

### Escenario 5: Publicar Package

```yaml
permissions:
  contents: read

jobs:
  publish:
    permissions:
      contents: read
      packages: write     # Publicar en npm registry
    steps:
      - uses: actions/checkout@v4
      
      - name: Publish to npm
        run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

### Escenario 6: Seguridad (CodeQL, Trivy)

```yaml
permissions:
  contents: read

jobs:
  security:
    permissions:
      contents: read
      security-events: write  # Upload SARIF
    steps:
      - uses: actions/checkout@v4
      
      - name: Run CodeQL
        uses: github/codeql-action/analyze@v3
      
      - name: Run Trivy
        uses: aquasecurity/trivy-action@0.23.0
        with:
          format: sarif
          output: trivy.sarif
      
      - name: Upload SARIF
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: trivy.sarif
```

### Escenario 7: GitHub Pages

```yaml
permissions:
  contents: read

jobs:
  deploy-docs:
    permissions:
      contents: read
      pages: write
    steps:
      - uses: actions/checkout@v4
      - uses: actions/upload-pages-artifact@v2
```

---

## Matriz de Permisos por Job Type

| Job Type | contents | pull-requests | checks | deployments | id-token | packages | security-events |
|----------|----------|---------------|--------|-------------|----------|----------|-----------------|
| **Test** | read | — | write | — | — | — | — |
| **Lint** | read | — | write | — | — | — | — |
| **Build** | read | — | — | — | — | — | — |
| **Deploy Staging** | read | — | — | write | — | — | — |
| **Deploy Prod** | read | — | — | write | write | — | — |
| **Release** | write | write | — | — | — | write | — |
| **Security Scan** | read | — | — | — | — | — | write |

---

## Anti-Patrones (❌ NO hacer)

### Anti-Patrón 1: Permisos globales `write`

```yaml
# ❌ NUNCA hacer esto
permissions:
  contents: write  # Global write a todo
  
jobs:
  test:
    # Hereda write, incluso si solo necesita read
    steps:
      - run: npm test
```

**Riesgo**: Cualquier job puede hacer push al repo.

**Correcto**:
```yaml
permissions:
  contents: read  # Global read

jobs:
  test:
    # Mantiene read
    steps:
      - run: npm test
  
  deploy:
    permissions:
      contents: write  # Solo este job escribe
```

---

### Anti-Patrón 2: Usar `actions: write`

```yaml
# ❌ Muy peligroso
permissions:
  actions: write

jobs:
  build:
    steps:
      - run: npm test
```

**Riesgo**: Job puede modificar otros workflows.

**Nunca necesario**.

---

### Anti-Patrón 3: Ignorar `permissions`

```yaml
# ❌ Por defecto GitHub otorga permisos amplios
name: My Workflow
on: [push]

jobs:
  build:
    # Sin permisos explícitos = PELIGRO
    steps:
      - run: npm test
```

**Riesgo**: Permisos ampliados por defecto (DEPRECATED pero aún existe).

**Correcto**:
```yaml
name: My Workflow
on: [push]

permissions:
  contents: read  # 👈 Siempre explícito

jobs:
  build:
    steps:
      - run: npm test
```

---

## Debugging de Permisos

### Error: "Insufficient permissions"

```
Error: Resource not accessible by integration
```

**Causa**: Job no tiene permiso necesario.

**Solución**: Agregar permiso en job level
```yaml
jobs:
  deploy:
    permissions:
      deployments: write  # ← Agregar
```

### Verificar Permisos en Job

```yaml
- name: Check permissions
  run: |
    echo "GITHUB_TOKEN permissions:"
    # El token auto-enmascarado, no se puede ver el valor
    # Pero sí se puede usar para verificar disponibilidad
```

---

## Mejores Prácticas

### 1. Definir Permisos Globales

```yaml
name: Secure Workflow

permissions:
  contents: read  # Default para todos
```

### 2. Sobrescribir por Job si es Necesario

```yaml
jobs:
  test:
    # Hereda 'contents: read'
    steps:
      - run: npm test
  
  deploy:
    permissions:
      contents: read
      deployments: write  # Adicional
    steps:
      - run: npm deploy
```

### 3. Usar OIDC en lugar de Secrets

```yaml
# ❌ No
env:
  AWS_ACCESS_KEY_ID: ${{ secrets.AWS_KEY }}

# ✅ Sí
permissions:
  id-token: write

- uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: arn:aws:iam::123456:role/GitHubRole
```

### 4. Revisar Permisos Regularmente

```bash
# En Settings → Actions → Workflow permissions
# Verificar que está en "Read repository contents permission"
# NO "Read and write permissions"
```

### 5. Usar Environments para Production

```yaml
deploy:
  environment: production
  permissions:
    contents: read
    deployments: write
    id-token: write
```

---

## Resumen: Checklist de Permisos

- [ ] ¿Definí permisos globales?
- [ ] ¿Cada job tiene permisos específicos?
- [ ] ¿Solo otorgo permisos necesarios?
- [ ] ¿Uso OIDC en lugar de secrets?
- [ ] ¿Production tiene environment con aprobación?
- [ ] ¿Revisé anti-patrones?
- [ ] ¿Probé el workflow con permisos mínimos?

---

## Referencias

- [GitHub Actions - Permissions](https://docs.github.com/en/actions/using-jobs/assigning-permissions-to-jobs)
- [Security Hardening - Permissions](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions#using-permissions)
- [OIDC Documentation](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/about-security-hardening-with-openid-connect)

---

**Principio**: Least Privilege, siempre. ✅
