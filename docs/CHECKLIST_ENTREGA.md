# Checklist de entrega (30/11/2026 17:59)

## Rúbrica

- [ ] **Criterio 1 (40%)** — Jenkinsfile con todas las fases: Source, Build, Unit, API, E2E
- [ ] **Criterio 2 (40%)** — `post` con envío/aviso de correo solo en fallo, con nombre del trabajo y número de ejecución
- [ ] **Criterio 3 (20%)** — Pipeline ejecutado correctamente (Stage View en verde)

## Entregables

- [ ] Código del `Jenkinsfile`
- [ ] Captura: definición del trabajo
- [ ] Captura: Stage View con ejecución satisfactoria
- [ ] Memoria (PDF o Word) con pasos, problemas y soluciones

## Antes de subir

- [ ] Quitar cualquier `exit 1` de prueba
- [ ] Dejar el `mail`/`emailext` comentado si no hay SMTP (el `echo` sí debe quedar)
- [ ] Revisar que `junit` y `archiveArtifacts` están presentes
