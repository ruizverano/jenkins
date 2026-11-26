# Qué estás aprendiendo con esta actividad

El objetivo no es solo pegar un script: es entender **qué problema resuelve cada pieza** del pipeline.

## 1. Pipeline as code

Antes de Jenkins 2, los trabajos se configuraban a mano en la UI. Un `Jenkinsfile` versiona ese comportamiento: mismo código, mismo resultado en cualquier instancia.

En esta actividad usas la forma del **segundo caso práctico**: el script vive **dentro del trabajo** (más rápido para experimentar). Si sobra tiempo, puedes pasarlo a un fork (`Pipeline script from SCM`).

## 2. Agente con etiqueta `docker`

```groovy
agent { label 'docker' }
```

Jenkins **orquesta**; el agente **ejecuta**. La etiqueta `docker` apunta al agent01 de `unir-build-tools`, que tiene Docker y puede correr `make build` / `make test-*`.

Sin ese agente conectado, el job se queda en cola: no es un fallo del Jenkinsfile.

## 3. Las etapas (stages)

| Stage | Qué hace | Por qué existe |
|---|---|---|
| Source | Clona `jafraileni/unir-cicd` | Material sobre el que corre el CI |
| Build | `make build` (imágenes Docker de API y web) | Sin artefacto no hay qué probar |
| Unit tests | `make test-unit` | Rápidas, sin red ni UI |
| API tests | `make test-api` | Validan la API REST levantada en Docker |
| E2E tests | `make test-e2e` | Cypress contra API + web |

El Makefile del repo ya encapsula redes, contenedores y copia de `results/*.xml` al workspace. El pipeline **orquesta**; no reinventas Docker a mano.

## 4. Artefactos e informes

- `archiveArtifacts` → guarda los XML en la ejecución (descargables).
- `junit` → los interpreta y muestra el informe de pruebas en Jenkins.

Ambos cubren el enunciado: *archivar XML* y *presentar informes* de API y E2E.

## 5. Bloque `post`

Se ejecuta **después** de los stages, según el resultado:

- `always` → informe JUnit + limpiar workspace (`cleanWs`).
- `failure` → aviso con `${env.JOB_NAME}` y `${env.BUILD_NUMBER}`.

Variables útiles (Snippet Generator → “Global variables”):

- `JOB_NAME` — nombre del trabajo
- `BUILD_NUMBER` — número de ejecución
- `BUILD_URL` — enlace a la build (opcional en el cuerpo del correo)

## 6. Cómo forzar el camino `failure` (para aprender)

1. Ejecuta una build en verde (captura Stage View).
2. Rompe a propósito una etapa (por ejemplo `sh 'exit 1'` al final de E2E).
3. Vuelve a lanzar: en la consola debe verse el `echo` con job y número.
4. Quita el `exit 1` antes de la entrega.

## 7. Mapa mental CI

```
commit/código base
        │
        ▼
   [Source] clonar
        │
        ▼
   [Build]  imágenes
        │
        ├──────────────┬──────────────┐
        ▼              ▼              ▼
   unitarias         API            E2E
        │              │              │
        └──────────────┴──────────────┘
                       │
                       ▼
              post: informes + (si falla) aviso
```

Cuando puedas explicar este diagrama en voz alta sin mirar el archivo, el laboratorio ya te ha servido para el examen.
