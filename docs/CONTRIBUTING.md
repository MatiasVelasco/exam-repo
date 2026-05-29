# Contributing to GlobalFin Services

## Reporte de Issues

1. Verificar que el issue no existe
2. Usar template proveído
3. Incluir versión de Node.js

## Pull Requests

1. Fork el repositorio
2. Crear rama feature (`feature/mi-feature`)
3. Commit con mensajes descriptivos
4. Push a la rama
5. Crear PR con descripción clara

## CI/CD

Todos los PRs deben:
- ✅ Pasar tests
- ✅ Tener coverage > 80% (frontend), 75% (backend)
- ✅ Pasar linting
- ✅ Pasar escaneo de seguridad

## Ambiente de Desarrollo

```bash
# Frontend
cd frontend
npm install
npm run dev

# Backend
cd backend
npm install
npm run dev
```

---

**Nota**: Los cambios en este archivo no disparan CI/CD completo. Se ignora la documentación en selective execution.
