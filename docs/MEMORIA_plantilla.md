# Memoria — Actividad 3: Laboratorio pipeline de Jenkins

**Asignatura:** Entornos de Integración y Entrega Continua  
**Alumno:** Cristian Bernardo Ruiz Verano  
**Fecha de entrega:** 30/11/2026  

---

## 1. Objetivo

Modificar un pipeline de Jenkins (a partir del caso práctico) para automatizar build, pruebas unitarias, de API y E2E, archivar resultados, publicar informes y notificar por correo solo cuando el pipeline falla.

## 2. Entorno utilizado

- Jenkins: _(versión / local con unir-build-tools / otra)_
- Agente: `agent01`, etiqueta `docker`
- Repositorio de la aplicación: `https://github.com/jafraileni/unir-cicd`
- Docker: _(sí/no, versión)_

## 3. Pasos realizados

1. Arranque de Jenkins y registro del agente con etiqueta `docker`.
2. Creación del trabajo tipo **Pipeline** con *Pipeline script* (código en el propio job).
3. Partí del Jenkinsfile base (Source, Build, Unit tests) y añadí:
   - stage **API tests** → `make test-api` + `archiveArtifacts`
   - stage **E2E tests** → `make test-e2e` + `archiveArtifacts`
4. En `post.always`: `junit 'results/*_result.xml'` y `cleanWs()`.
5. En `post.failure`: mensaje con `${env.JOB_NAME}` y `${env.BUILD_NUMBER}` (correo comentado según enunciado).
6. Ejecución satisfactoria y captura del Stage View.

## 4. Explicación del Jenkinsfile

_(Resume en tus palabras cada stage y el bloque post. ½–1 página.)_

## 5. Problemas encontrados y soluciones

| Problema | Causa | Solución |
|---|---|---|
| | | |

## 6. Evidencias

- Anexo 1: definición del trabajo (Pipeline script).
- Anexo 2: Stage View de una ejecución en verde.
- Anexo 3 (opcional): consola mostrando el aviso en caso de fallo.

## 7. Conclusiones

_(Qué aporta un pipeline declarativo frente a ejecutar `make` a mano; qué cambiarías en un entorno real — SMTP, SCM, ramas, etc.)_

## 8. Código entregado

El `Jenkinsfile` completo se adjunta / se pega en el campus junto a esta memoria.
