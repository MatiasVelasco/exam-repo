# 🎓 Guía de Estudio - GitHub Actions Enterprise GH-200

## Bienvenida

Este repositorio contiene la **solución completa** del Examen Final de GitHub Actions Enterprise para GlobalFin Services.

### Qué encontrarás aquí

✅ **7 Workflows de Producción** - Ejemplos reales implementados  
✅ **Guías Detalladas** - Documentación completa en README  
✅ **Cheat Sheets** - Referencias rápidas para el examen  
✅ **Troubleshooting Detallado** - Análisis de casos reales  
✅ **Preguntas Teóricas Respondidas** - Todas las preguntas incluidas  

---

## 📚 Comienza Aquí

### Paso 1: Lee el README Principal (15 min)
```bash
# Abre y lee
README.md

# Cubre:
# - Ejercicio 1: Arquitectura
# - Ejercicio 2: Seguridad
# - Ejercicio 3: Matrix
# - Ejercicio 4: Runners
# - Ejercicio 5: Troubleshooting
```

### Paso 2: Explora la Estructura (10 min)
```bash
# Entender cómo está organizado
ls -la

# .github/workflows/ → Todos los workflows
# frontend/, backend/, infrastructure/ → Monorepo simulado
# *.md → Guías de referencia
```

### Paso 3: Revisa INDEX.md (5 min)
```bash
INDEX.md

# Índice de navegación completo
# Mapeo de conceptos a archivos
# Hipervínculos rápidos
```

### Paso 4: Estudia por Ejercicio (30 min cada uno)
```bash
# Para cada ejercicio:
# 1. Lee la sección en README.md
# 2. Revisa el workflow correspondiente
# 3. Consulta QUICK_REFERENCE.md si necesitas sintaxis
```

---

## 📖 Ruta de Estudio Recomendada

### Semana 1: Conceptos Fundamentales

**Lunes: Arquitectura Enterprise (Ejercicio 1)**
```
- Qué es un monorepo
- Selective execution (detectar cambios)
- Reusable workflows (definir, usar)
- Demo: main-ci.yml
Tiempo: 2-3 horas
```

**Martes: Seguridad (Ejercicio 2)**
```
- Permissions (principio del menor privilegio)
- Version pinning (supply chain security)
- Secrets vs Vars vs Environment
- OIDC (tokens temporales)
Demo: security-hardening.yml
PERMISSIONS_GUIDE.md completo
Tiempo: 2-3 horas
```

**Miércoles: Matrix y Optimización (Ejercicio 3)**
```
- Matrix básica
- Include/exclude para optimización
- Cache por plataforma
- Reporting consolidado
Demo: multi-platform.yml
Tiempo: 2 horas
```

**Jueves: Runners (Ejercicio 4)**
```
- GitHub-hosted vs Self-hosted
- Labels para segmentación
- Aislamiento (niveles)
- Riesgos de seguridad
Demo: self-hosted-runners.yml
Tiempo: 2 horas
```

**Viernes: Troubleshooting (Ejercicio 5)**
```
- Caso A: Deploy no ejecuta
- Caso B: Matrix explosion
- Caso C: Outputs no se reciben
- Preguntas teóricas
Demo: troubleshooting-cases.yml
Tiempo: 2-3 horas
```

---

## 🎯 Objetivos de Aprendizaje

### Después de completar este curso, deberías saber:

#### Arquitectura Enterprise
- [ ] Diseñar workflows para monorepo
- [ ] Implementar selective execution
- [ ] Crear workflows reutilizables
- [ ] Reutilizar lógica sin duplicación

#### Seguridad
- [ ] Aplicar principio del menor privilegio
- [ ] Hacer version pinning de actions
- [ ] Separar secrets por scope
- [ ] Configurar environments con aprobación
- [ ] Entender y usar OIDC

#### Optimización
- [ ] Crear matrix strategies eficientes
- [ ] Usar include/exclude
- [ ] Implementar cache
- [ ] Generar reportes consolidados

#### Runners
- [ ] Decidir GitHub-hosted vs Self-hosted
- [ ] Segmentar con labels
- [ ] Implementar aislamiento
- [ ] Mitigar riesgos de seguridad

#### Troubleshooting
- [ ] Diagnosticar deploy que no ejecuta
- [ ] Optimizar matrix jobs
- [ ] Debuggear outputs de reusable workflows
- [ ] Responder preguntas teóricas

---

## 📝 Ejercicios Prácticos

### Ejercicio Práctico 1: Crear tu monorepo
```bash
# Crea tu propio workflow main-ci.yml que:
# 1. Detecte cambios en frontend y backend
# 2. Ejecute tests solo si hay cambios
# 3. Ejecute build solo después de tests exitosos
# 4. Genere reporte consolidado

Tiempo estimado: 1-2 horas
```

### Ejercicio Práctico 2: Hardening de seguridad
```bash
# Toma un workflow existente y:
# 1. Aplica permissions mínimas
# 2. Agrega version pinning
# 3. Configura environment con aprobación
# 4. Implementa OIDC si aplica

Tiempo estimado: 1-2 horas
```

### Ejercicio Práctico 3: Optimizar matrix
```bash
# Dado un workflow con matrix que genera 12 jobs:
# 1. Identifica qué combinaciones son inválidas
# 2. Usa include/exclude para optimizar
# 3. Reduce a 6 jobs
# 4. Verifica que funciona

Tiempo estimado: 1 hora
```

### Ejercicio Práctico 4: Troubleshooting
```bash
# Te damos 3 workflows defectuosos:
# 1. Deploy no ejecuta
# 2. Matrix tiene demasiados jobs
# 3. Outputs no se reciben

# Para cada uno:
# - Identifica el problema
# - Propone solución
# - Implementa fix
# - Verifica que funciona

Tiempo estimado: 2-3 horas
```

---

## 🔍 Verificación de Comprensión

### Preguntas de Verificación

**Sobre Arquitectura**
- [ ] ¿Cómo detectarías cambios en componentes específicos?
- [ ] ¿Qué ventajas tiene un reusable workflow vs copiar steps?
- [ ] ¿Cómo evitarías ejecutar tests innecesarios?

**Sobre Seguridad**
- [ ] ¿Qué permisos mínimos necesita un job de CI?
- [ ] ¿Por qué hacer version pinning de actions?
- [ ] ¿Cómo funciona OIDC vs secrets?

**Sobre Matrix**
- [ ] ¿Cuántos jobs genera una matriz 3×2×2?
- [ ] ¿Cómo optimizarías esa matriz?
- [ ] ¿Cuándo usar `include` vs `exclude`?

**Sobre Runners**
- [ ] ¿Cuándo usar GitHub-hosted vs Self-hosted?
- [ ] ¿Cómo segmentarías runners por entorno?
- [ ] ¿Qué riesgos de seguridad hay en self-hosted?

**Sobre Troubleshooting**
- [ ] ¿Por qué un deploy no se ejecuta aunque tests pasen?
- [ ] ¿Cómo se calcula el número de jobs en una matriz?
- [ ] ¿Cómo se comunican jobs via outputs?

---

## 📊 Tiempo Total de Estudio

| Actividad | Tiempo |
|-----------|--------|
| Leer README.md | 30 min |
| Entender workflows (7 archivos) | 2 horas |
| Revisar guías de referencia | 1 hora |
| Ejercicios prácticos | 6-8 horas |
| Repasar preguntas teóricas | 1 hora |
| **Total** | **10-13 horas** |

**Recomendación**: Distribuir en 1-2 semanas, 1-2 horas diarias.

---

## 🚀 Antes del Examen

### Checklist 24 horas antes

- [ ] Leí TODO el README.md
- [ ] Entiendo todos los 5 ejercicios
- [ ] Sé explicar cada workflow
- [ ] Puedo responder todas las preguntas teóricas
- [ ] Hice los ejercicios prácticos
- [ ] Tengo QUICK_REFERENCE.md marcado

### Checklist 1 hora antes

- [ ] Abierto README.md (referencia)
- [ ] Abierto QUICK_REFERENCE.md
- [ ] Abierto PERMISSIONS_GUIDE.md
- [ ] Puedo acceder a los workflows
- [ ] Tengo claro el tempo (2 horas)

### Durante el Examen

✅ **Lee cuidadosamente** cada pregunta  
✅ **Planifica antes de escribir** - dibuja flujo si es necesario  
✅ **Escribe YAML limpio** - indentación perfecta  
✅ **Explica tu razonamiento** - no solo código  
✅ **Revisa después** - sintaxis, lógica, permisos  

---

## 💡 Tips para el Éxito

### Tip 1: Entiende, no memorices
No intentes memorizar YAML. Entiende POR QUÉ cada cosa existe.

### Tip 2: La documentación es tu amiga
Puedes consultar README, QUICK_REFERENCE durante el examen. No es "hacer trampa", es ser pragmático.

### Tip 3: Explica tu lógica
No solo escribas código. Explica:
- Por qué usas `if: needs.test.result == 'success'`
- Por qué `permissions: contents: read` es mejor que `write`
- Por qué el matrix se optimiza con include/exclude

### Tip 4: Casos reales
Todos los workflows aquí son basados en casos REALES de empresas. No son teóricos.

### Tip 5: Repite
Lee cada workflow 2-3 veces. La repetición crea comprensión.

---

## 🎓 Recursos Externos

### Documentación Oficial
- [GitHub Actions Docs](https://docs.github.com/en/actions)
- [Workflow Syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [Security Hardening](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)

### Videos (Si disponibles)
- GitHub Actions official tutorials
- Enterprise CI/CD patterns
- Security best practices

### Comunidad
- GitHub Discussions
- Stack Overflow (tag: github-actions)
- Reddit r/github

---

## 📞 Dudas Frecuentes

**P: ¿Necesito ejecutar realmente los workflows?**
R: No obligatorio, pero recomendado. Te muestra cómo funcionan en la práctica.

**P: ¿El examen es online o presencial?**
R: Ambos formatos son posibles. Pero lo importante es el conocimiento, no el formato.

**P: ¿Cuánto tiempo dura el examen?**
R: 2 horas. Doable si estudias bien.

**P: ¿Puedo llevar cheat sheets?**
R: Sí, normalmente. Por eso este repo tiene QUICK_REFERENCE.md.

**P: ¿Qué pasa si fallo una pregunta?**
R: Enfócate en explicar bien. Partial credit es mejor que no escribir nada.

---

## ✨ Extras

### YAML Anchors
Ver [YAML_ANCHORS_REFERENCE.md](YAML_ANCHORS_REFERENCE.md) si te interesa la reutilización YAML (aunque es más una curiosidad).

### Archivos del Monorepo
- [frontend/](frontend/) - Ejemplo de componente frontend
- [backend/](backend/) - Ejemplo de componente backend
- [infrastructure/](infrastructure/) - Ejemplo de IaC
- [docs/](docs/) - Documentación del proyecto

---

## 🎯 Objetivo Final

**Después de esto, deberías poder:**

✅ Diseñar una arquitectura CI/CD enterprise para un monorepo  
✅ Implementar workflows seguros con permissions mínimas  
✅ Optimizar matrix strategies para reducir costos  
✅ Explicar cuándo usar self-hosted vs GitHub-hosted  
✅ Debuggear y solucionar problemas comunes  
✅ Responder preguntas teóricas con confianza  

---

## 📅 Plan de Acción

### Ahora Mismo (5 min)
```
1. Leen esta guía (✓ terminando)
2. Abren README.md
```

### Hoy (2-3 horas)
```
1. Leen README.md completo
2. Ven los primeros 3 workflows
3. Hacen el ejercicio práctico 1
```

### Mañana (2-3 horas)
```
1. Estudian seguridad (README + PERMISSIONS_GUIDE)
2. Hacen ejercicio práctico 2
3. Repasan preguntas teóricas
```

### Siguiente día (1-2 horas)
```
1. Estudian matrix y runners
2. Hacen ejercicios prácticos 3 y 4
3. Ejecutan todos los workflows
```

### Antes del examen (1 hora)
```
1. Revisión rápida de QUICK_REFERENCE
2. Repasan casos de troubleshooting
3. Se sienten confiados 💪
```

---

## ¡Éxito! 🚀

Tienes aquí TODO lo que necesitas para aprobar con excelencia.

**Próximo paso:** Abre [README.md](README.md) y comienza.

---

**Examen GH-200 - GitHub Actions Enterprise**  
Solución Completa para GlobalFin Services  
Última actualización: 2026
