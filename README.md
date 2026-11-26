# Actividad 3 — Pipeline de Jenkins (individual)

Entrega: **30/11/2026 17:59** · 5 puntos  
Enunciado: `../mudevops07_act3.docx`

## Qué hay aquí

| Archivo | Para qué |
|---|---|
| `Jenkinsfile` | Script listo para pegar en el job Pipeline |
| `docs/APRENDIZAJE.md` | Conceptos: stages, agente, post, junit… |
| `docs/GUIA_JENKINS.md` | Arrancar Jenkins local y sacar capturas |
| `docs/MEMORIA_plantilla.md` | Esqueleto de la memoria |
| `docs/CHECKLIST_ENTREGA.md` | Rúbrica y entregables |
| `capturas/` | Guarda aquí las pantallas de la entrega |

## Arranque rápido (aprender haciendo)

1. Lee `docs/APRENDIZAJE.md` (15 min).
2. Sigue `docs/GUIA_JENKINS.md` y pega el `Jenkinsfile` en un job nuevo.
3. Primera build en verde → captura Stage View.
4. Rellena la memoria con lo que te falló de verdad (no inventes problemas).

## Criterios (resumen)

1. Fases completas (Source, Build, Unit, API, E2E).
2. Correo/aviso solo en `failure`, con `JOB_NAME` y `BUILD_NUMBER`.
3. Ejecución correcta en Jenkins.
