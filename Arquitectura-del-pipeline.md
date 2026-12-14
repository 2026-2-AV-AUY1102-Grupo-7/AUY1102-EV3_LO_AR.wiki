# Arquitectura del pipeline

Archivo principal: [`.github/workflows/ci-cd.yml`](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/blob/main/.github/workflows/ci-cd.yml)

## Disparadores

```yaml
on:
  push:
    branches: [develop]      # valida la integración y publica la imagen
  pull_request:
    branches: [main]         # ejecuta los mismos análisis sin publicar
```

La diferencia es deliberada: en un *pull request* hacia `main` se quiere **revisar antes de entregar**, no publicar.

## Los nueve jobs

| # | Job | Nombre visible | Qué hace |
|---|---|---|---|
| 1 | `build-and-test` | Build Docker y pruebas unitarias | Construye la imagen y ejecuta las 21 pruebas **dentro del contenedor** |
| 2 | `snyk` | Snyk | SCA de dependencias y Snyk Code (SAST) |
| 3 | `docker-scout` | Docker Scout | CVE en los paquetes del sistema de la imagen |
| 4 | `sonarcloud` | SonarCloud | Análisis estático y quality gate de SonarCloud |
| 5 | `ghas` | GitHub Advanced Security | `dependency-review`, escaneo de secretos y CodeQL |
| 6 | `quality-gate` | Quality gate | Agrega los cinco resultados y decide si el proceso sigue |
| 7 | `acceptance-tests` | Pruebas de aceptacion | Tres pruebas sobre la imagen ya construida |
| 8 | `publish` | Publicar en Docker Hub | Publica la imagen (solo en *push* a `develop`) |
| 9 | `deploy-production` | Desplegar a produccion | Promueve la imagen al entorno `production`, con aprobación |

Los jobs **2 a 5 corren en paralelo**: son independientes entre sí. Las dependencias se declaran con `needs:`. En serie, el pipeline tardaría el triple sin ganar nada.

## Diagrama

```mermaid
flowchart LR
    A[Build Docker y<br/>pruebas unitarias] --> B[Snyk<br/>SCA + Code]
    A --> C[Docker Scout]
    A --> D[SonarCloud]
    A --> E[GHAS: dependencias,<br/>secretos, CodeQL]
    B --> G{Quality gate}
    C --> G
    D --> G
    E --> G
    G -- falla algún análisis --> X[Despliegue interrumpido]
    G -- todo OK --> T[Pruebas de aceptación<br/>sobre la imagen]
    T -- alguna falla --> X
    T -- todas pasan + push a develop --> H[Publicar en Docker Hub]
    H --> P{Aprobación manual<br/>del entorno production}
    P -- aprobado --> Z[Promover imagen<br/>a la etiqueta production]
    P -- sin aprobar --> W[El despliegue queda en espera]
```

## Seguridad del propio pipeline

Un pipeline también es software y también se ataca. Tres medidas:

### Acciones fijadas por SHA de commit

Todas las acciones de terceros se referencian por el SHA del commit, no por etiqueta:

```yaml
uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4
```

Una etiqueta como `v4` **puede ser movida** por su autor a otro código; un SHA no. Es protección de **cadena de suministro**, y la exigió SonarCloud con la regla `githubactions:S7637`.

### Permisos mínimos por job

El workflow declara `permissions: contents: read` a nivel global y cada job añade solo lo que necesita (por ejemplo, `pull-requests: write` en Docker Scout para comentar en el PR).

### Secretos en GitHub Secrets

`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `SNYK_TOKEN` y `SONAR_TOKEN` se configuran en *Settings → Secrets and variables → Actions*. Nunca aparecen en el código.

## Workflows reutilizables

[`sonarcloud.yml`](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/blob/main/.github/workflows/sonarcloud.yml) y [`ghas.yml`](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/blob/main/.github/workflows/ghas.yml) se invocan desde el pipeline principal mediante `workflow_call`. Así el workflow central queda legible y cada herramienta se mantiene aparte.

> **Limitación conocida:** el quality gate de SonarCloud solo se consulta en *pull requests*. El plan gratuito no permite leer el estado de ramas que no sean `main`, y en `develop` devolvía HTTP 403.
