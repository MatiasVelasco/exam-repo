# Índice de Documentación - GitHub Actions Enterprise Exam

## 📚 Documentación Principal

### [README.md](README.md) - 📖 Guía Completa del Examen
Documento master con la solución completa del examen. Incluye:
- ✅ Ejercicio 1: Arquitectura Pipeline Enterprise
- ✅ Ejercicio 2: Seguridad Enterprise
- ✅ Ejercicio 3: Matrix y Optimización
- ✅ Ejercicio 4: Self-Hosted Runners
- ✅ Ejercicio 5: Troubleshooting (Casos A, B, C)
- ✅ Preguntas Teóricas
- ✅ Criterios de Evaluación

**Dónde empezar**: 👈 AQUÍ. Es el documento principal.

---

## 📋 Guías de Referencia

### [QUICK_REFERENCE.md](QUICK_REFERENCE.md) - ⚡ Cheat Sheet
Referencia rápida de sintaxis y patrones comunes.
- Workflow básico
- Selective execution
- Reusable workflows
- Permissions
- Matrix strategy
- Cache, artifacts
- Troubleshooting común
- Checklist

**Usar para**: Búsqueda rápida de sintaxis, durante el examen.

---

### [PERMISSIONS_GUIDE.md](PERMISSIONS_GUIDE.md) - 🔐 Permisos Enterprise
Guía detallada de permisos en GitHub Actions.
- Permisos disponibles explicados
- Configuración por escenario
- Matriz de permisos
- Anti-patrones (qué NO hacer)
- Debugging de permisos
- Mejores prácticas

**Usar para**: Entender y configurar permisos correctamente.

---

### [YAML_ANCHORS_REFERENCE.md](YAML_ANCHORS_REFERENCE.md) - 🔗 Reutilización YAML
Guía de YAML anchors y aliases para reutilización.
- Concepto y sintaxis
- Casos de uso
- Limitaciones
- Alternativas modernas (Reusable Workflows)

**Nota**: Reusable Workflows es la recomendación para enterprise.

---

## 🔄 Workflows de Ejemplo

### Workflows Reutilizables

#### [reusable-test.yml](.github/workflows/reusable-test.yml) - 🧪 Testing
Workflow reutilizable para tests con cobertura.
- **Inputs**: component, node-version, coverage-threshold
- **Outputs**: test-report, coverage-percentage
- **Características**: Linting, cobertura, reportes, comentarios PR

**Usar en**: Proyectos que necesitan tests reutilizables.

#### [reusable-build.yml](.github/workflows/reusable-build.yml) - 🏗️ Build
Workflow reutilizable para compilación.
- **Inputs**: component, build-command, artifact-path
- **Outputs**: artifact-id
- **Características**: Cache, artifacts versionados, reproducible

**Usar en**: Projetos que necesitan builds reutilizables.

---

### Workflows Principales

#### [main-ci.yml](.github/workflows/main-ci.yml) - 🎯 Pipeline Principal
Pipeline CI completa con selective execution.
- **Ejercicio 1**: Monorepo architecture
- **Ejercicio 1**: Selective execution (detectar cambios)
- **Ejercicio 1**: Reutiliza reusable-test.yml y reusable-build.yml
- **Ejercicio 3**: Reporting y consolidación

**Características**:
```
├── detect-changes (outputs: frontend, backend, infrastructure)
├── test-frontend (if: cambios en frontend)
├── test-backend (if: cambios en backend)
├── build-frontend (depends on test-frontend)
├── build-backend (depends on test-backend)
└── generate-report (consolidar resultados)
```

**Disparador**: Push/PR a main o develop

---

#### [security-hardening.yml](.github/workflows/security-hardening.yml) - 🔒 Seguridad
Pipeline de seguridad enterprise.
- **Ejercicio 2**: Permissions mínimas
- **Ejercicio 2**: Version pinning
- **Ejercicio 2**: OIDC conceptos

**Jobs**:
- security-scan (Trivy)
- secrets-detection (TruffleHog)
- dependency-check (Dependabot)
- security-report (Resumen)

**Disparador**: Push a main, scheduled diario, manual

---

#### [multi-platform.yml](.github/workflows/multi-platform.yml) - 🖥️ Matrix
Pipeline multi-plataforma optimizado.
- **Ejercicio 3**: Matrix strategy
- **Ejercicio 3**: Include/exclude optimization
- **Ejercicio 3**: Cache por plataforma
- **Ejercicio 3**: Consolidación de reportes

**Combinaciones**:
```
- Node 18/20/22
- Ubuntu/macOS/Windows
- Optimizado con include/exclude
```

**Disparador**: Push a main con cambios en backend, manual

---

#### [self-hosted-runners.yml](.github/workflows/self-hosted-runners.yml) - 🚀 Runners
Estrategia de self-hosted runners.
- **Ejercicio 4**: GitHub-hosted vs self-hosted
- **Ejercicio 4**: Labels para segmentación
- **Ejercicio 4**: Aislamiento (niveles)
- **Ejercicio 4**: Configuración recomendada

**Ejemplos**:
```yaml
runs-on: [self-hosted, linux, x64]        # Básico
runs-on: [self-hosted, linux, staging]    # Staging
runs-on: [self-hosted, linux, gpu, prod]  # Prod + GPU
```

**Disparador**: Manual (workflow_dispatch)

---

#### [troubleshooting-cases.yml](.github/workflows/troubleshooting-cases.yml) - 🔧 Troubleshooting
Análisis de casos problemáticos.
- **Ejercicio 5 - Caso A**: Deploy no ejecuta aunque tests pasan
- **Ejercicio 5 - Caso B**: Matrix genera más jobs que esperado
- **Ejercicio 5 - Caso C**: Reusable workflow no recibe outputs
- **Ejercicio 5**: Preguntas teóricas (8 preguntas)

**Genera artifacts**:
- case-a-analysis
- case-b-analysis
- case-c-analysis
- theoretical-questions

**Disparador**: Manual (workflow_dispatch)

---

## 📁 Estructura del Monorepo

```
exam-repo/
├── frontend/                      # Componente frontend
│   ├── package.json
│   └── package-lock.json
├── backend/                       # Componente backend
│   ├── package.json
│   └── package-lock.json
├── infrastructure/                # IaC
│   └── README.md
├── docs/                          # Documentación
│   └── CONTRIBUTING.md
├── .github/workflows/
│   ├── reusable-test.yml         # 🧪 Reutilizable
│   ├── reusable-build.yml        # 🏗️ Reutilizable
│   ├── main-ci.yml               # 🎯 Principal (selective)
│   ├── security-hardening.yml    # 🔒 Seguridad
│   ├── multi-platform.yml        # 🖥️ Matrix
│   ├── self-hosted-runners.yml   # 🚀 Runners
│   └── troubleshooting-cases.yml # 🔧 Análisis
├── README.md                      # 📖 Guía principal
├── QUICK_REFERENCE.md            # ⚡ Cheat sheet
├── PERMISSIONS_GUIDE.md          # 🔐 Permisos
├── YAML_ANCHORS_REFERENCE.md     # 🔗 Reutilización
└── INDEX.md                       # 📋 Este archivo
```

---

## 🎯 Cómo Navegar por Concepto

### Quiero aprender sobre...

#### **Arquitectura Enterprise**
1. Lee: [README.md](README.md#ejercicio-1--arquitectura-pipeline-enterprise)
2. Revisa: [main-ci.yml](.github/workflows/main-ci.yml)
3. Referencia: [QUICK_REFERENCE.md](QUICK_REFERENCE.md#selective-execution-detectar-cambios)

#### **Seguridad**
1. Lee: [README.md](README.md#ejercicio-2--seguridad-enterprise)
2. Guía detallada: [PERMISSIONS_GUIDE.md](PERMISSIONS_GUIDE.md)
3. Workflow: [security-hardening.yml](.github/workflows/security-hardening.yml)

#### **Matrix y Optimización**
1. Lee: [README.md](README.md#ejercicio-3--matrix-y-optimización)
2. Ejemplo: [multi-platform.yml](.github/workflows/multi-platform.yml)
3. Cheat: [QUICK_REFERENCE.md](QUICK_REFERENCE.md#matrix-strategy)

#### **Self-Hosted Runners**
1. Lee: [README.md](README.md#ejercicio-4--self-hosted-runners)
2. Estrategia: [self-hosted-runners.yml](.github/workflows/self-hosted-runners.yml)
3. Casos prácticos: Dentro del workflow

#### **Troubleshooting**
1. Lee: [README.md](README.md#ejercicio-5--troubleshooting)
2. Análisis detallado: [troubleshooting-cases.yml](.github/workflows/troubleshooting-cases.yml)
3. O ejecuta: `gh workflow run troubleshooting-cases.yml`

#### **Preguntas Teóricas**
1. Lee: [README.md](README.md#preguntas-teóricas)
2. Ejecuta workflow: `gh workflow run troubleshooting-cases.yml`
3. Descarga artifacts: theoretical-questions

---

## 🚀 Ejecución de Workflows

### Ejecutar Main CI
```bash
# Cambiar archivo en frontend/
echo "test" >> frontend/index.js
git add .
git commit -m "Update frontend"
git push origin main
# → main-ci.yml se dispara
```

### Ejecutar Security Scan
```bash
gh workflow run security-hardening.yml
# O manual en Actions tab
```

### Ejecutar Multi-Platform Build
```bash
gh workflow run multi-platform.yml
# O en Workflow_dispatch
```

### Ejecutar Troubleshooting Analysis
```bash
gh workflow run troubleshooting-cases.yml
# Genera artifacts con análisis
```

---

## 📊 Mapeo Ejercicios → Archivos

| Ejercicio | Archivo Principal | Archivos de Apoyo |
|-----------|------------------|-------------------|
| **1. Arquitectura** | [main-ci.yml](.github/workflows/main-ci.yml) | [reusable-test.yml](.github/workflows/reusable-test.yml), [reusable-build.yml](.github/workflows/reusable-build.yml) |
| **2. Seguridad** | [security-hardening.yml](.github/workflows/security-hardening.yml) | [PERMISSIONS_GUIDE.md](PERMISSIONS_GUIDE.md), [README.md](README.md#ejercicio-2--seguridad-enterprise) |
| **3. Matrix** | [multi-platform.yml](.github/workflows/multi-platform.yml) | [QUICK_REFERENCE.md](QUICK_REFERENCE.md#matrix-strategy), [README.md](README.md#ejercicio-3--matrix-y-optimización) |
| **4. Runners** | [self-hosted-runners.yml](.github/workflows/self-hosted-runners.yml) | [README.md](README.md#ejercicio-4--self-hosted-runners) |
| **5. Troubleshooting** | [troubleshooting-cases.yml](.github/workflows/troubleshooting-cases.yml) | [README.md](README.md#ejercicio-5--troubleshooting) |

---

## ✅ Checklist de Revisión

### Antes del Examen
- [ ] Leí [README.md](README.md) completo
- [ ] Revisé todos los workflows en `.github/workflows/`
- [ ] Tengo [QUICK_REFERENCE.md](QUICK_REFERENCE.md) como referencia rápida
- [ ] Entiendo [PERMISSIONS_GUIDE.md](PERMISSIONS_GUIDE.md)
- [ ] Comprendo los 5 ejercicios
- [ ] Puedo explicar los 3 troubleshooting cases
- [ ] Conozco respuestas a preguntas teóricas

### Durante el Examen
- [ ] ✅ Usar QUICK_REFERENCE para sintaxis rápida
- [ ] ✅ Revisar ejemplos en los workflows
- [ ] ✅ Consultar README si falta contexto
- [ ] ✅ No copiarpegar, entender qué hace cada línea
- [ ] ✅ Documentar decisiones de diseño

---

## 🔗 Hipervínculos Rápidos

**Documentación**:
- [README Principal](README.md)
- [Cheat Sheet](QUICK_REFERENCE.md)
- [Guía de Permisos](PERMISSIONS_GUIDE.md)
- [YAML Anchors](YAML_ANCHORS_REFERENCE.md)

**Workflows**:
- [Main CI Pipeline](main-ci.yml)
- [Security Hardening](security-hardening.yml)
- [Multi-Platform Matrix](multi-platform.yml)
- [Self-Hosted Runners](self-hosted-runners.yml)
- [Troubleshooting Analysis](troubleshooting-cases.yml)
- [Reusable Test](reusable-test.yml)
- [Reusable Build](reusable-build.yml)

**Estructura**:
- [frontend/](frontend/)
- [backend/](backend/)
- [infrastructure/](infrastructure/)
- [docs/](docs/)

---

## 📞 Dudas Frecuentes

**P: ¿Por dónde empiezo?**
R: Lee [README.md](README.md) de principio a fin. Es la guía maestra.

**P: ¿Dónde está la sintaxis rápida?**
R: [QUICK_REFERENCE.md](QUICK_REFERENCE.md)

**P: ¿Cómo configuro permisos?**
R: [PERMISSIONS_GUIDE.md](PERMISSIONS_GUIDE.md)

**P: ¿Cómo ejecuto los workflows?**
R: `gh workflow run <nombre>.yml` o en Actions tab.

**P: ¿Qué genera cada workflow?**
R: Ver sección "Workflows de Ejemplo" arriba.

---

## 🎓 Recomendación de Estudio

### Día 1: Fundamentos
1. Leer [README.md](README.md) - Ejercicio 1
2. Estudiar [main-ci.yml](.github/workflows/main-ci.yml)
3. Practicar: Crear workflow con monorepo

### Día 2: Seguridad
1. Leer [README.md](README.md) - Ejercicio 2
2. Estudiar [PERMISSIONS_GUIDE.md](PERMISSIONS_GUIDE.md)
3. Practicar: Agregar permisos a workflow

### Día 3: Optimización
1. Leer [README.md](README.md) - Ejercicio 3
2. Estudiar [multi-platform.yml](.github/workflows/multi-platform.yml)
3. Practicar: Crear matrix con include/exclude

### Día 4: Runners y Troubleshooting
1. Leer [README.md](README.md) - Ejercicios 4 y 5
2. Revisar [self-hosted-runners.yml](.github/workflows/self-hosted-runners.yml)
3. Ejecutar [troubleshooting-cases.yml](.github/workflows/troubleshooting-cases.yml)

### Día 5: Revisión y Preguntas
1. Revisar QUICK_REFERENCE para preguntas rápidas
2. Ejecutar todos los workflows
3. Practicar escribir workflows desde cero

---

**¡Listo para el examen!** 🚀
