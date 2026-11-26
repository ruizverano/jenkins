# Guía: Jenkins en local y primer build verde

Requisito: Docker. Comandos en Linux.

## A. Levantar Jenkins (oficial del curso)

```bash
git clone https://github.com/srayuso/unir-build-tools.git
cd unir-build-tools
make build-agents
make start-jenkins
make jenkins-password   # pegar en http://localhost:8080
```

Completa el asistente inicial. Luego crea el agente:

| Campo | Valor |
|---|---|
| Nombre | `agent01` |
| Remote root directory | `/var/jenkins` |
| Etiquetas | `docker` |

Copia el secreto del agente al `Makefile` (`JENKINS_DOCKER_AGENT_SECRET`), luego:

```bash
make stop-jenkins
make start-jenkins
```

Comprueba en *Build Executor Status* que `agent01` está online.

Detalle completo: README de [unir-build-tools](https://github.com/srayuso/unir-build-tools).

## B. Crear el trabajo Pipeline

1. *New Item* → nombre p. ej. `act3-pipeline-jenkins` → tipo **Pipeline**.
2. En *Pipeline* → *Definition*: **Pipeline script**.
3. Pega el contenido de `Jenkinsfile` de este repo.
4. *Save* → *Build Now*.

No hace falta SMTP: el `echo` del bloque `failure` basta para la rúbrica si demuestras job + número de build.

## C. Capturas que pide la entrega

Guárdalas en `capturas/`:

1. **Definición del trabajo** — pantalla donde se ve el Pipeline script.
2. **Stage View en verde** — una ejecución satisfactoria con Source → Build → Unit → API → E2E.
3. (Recomendado) Consola del `failure` con el echo, si documentas la prueba del correo.

## D. Problemas frecuentes

| Síntoma | Causa habitual | Qué hacer |
|---|---|---|
| Job en cola eterna | Agente `docker` offline | Revisar agent01 / secretos |
| `make: command not found` | Agente sin herramientas | Usar la imagen de unir-build-tools |
| Fallo en E2E / Cypress | Recursos o red Docker | Reintentar; mirar logs del stage |
| `junit` no encuentra XML | `results/` vacío tras el make | Revisar que el stage anterior corrió |
| Permisos Docker | Usuario del agente sin acceso al socket | Revisar contenedor del agente |

## E. Snippet Generator (para aprender)

En cualquier job Pipeline: *Pipeline Syntax*.

Prueba a generar:

- `archiveArtifacts`
- `junit`
- `mail` / `emailext`
- `git`

Así ves la sintaxis oficial sin memorizarla.
