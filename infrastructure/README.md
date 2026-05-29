# Infrastructure as Code (IaC)

## GlobalFin Services - Infrastructure

Componente de infraestructura utilizando Terraform/CloudFormation.

### Estructura

```
infrastructure/
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── staging.tfvars
│   └── production.tfvars
├── cloudformation/
│   ├── vpc-stack.yaml
│   ├── rds-stack.yaml
│   └── ecs-stack.yaml
└── docs/
    └── architecture.md
```

### Deployment

- Staging: Automático en push a develop
- Production: Manual con aprobación

### Cambios detectados en CI

Cuando este directorio cambia en un PR:
1. ✅ Plan de Terraform se ejecuta
2. ✅ Validación de CloudFormation
3. ✅ Review requerido para merge
4. ✅ Apply manual en production
