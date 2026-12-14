# Análisis de código y seguridad

Cuatro herramientas, **cada una en una capa distinta**. Ninguna ve lo que ven las otras: eso es *defensa en profundidad*.

| Herramienta | Qué ve | Qué **no** ve |
|---|---|---|
| **SonarCloud** | Calidad y seguridad del código propio — SAST | Dependencias y sistema operativo |
| **Snyk** | Dependencias de terceros (SCA) y también código | El sistema de la imagen |
| **Docker Scout** | CVE en los paquetes del sistema dentro de la imagen | El código propio |
| **GHAS** | Dependencias, secretos en código e historial, y CodeQL | La imagen construida |

## Por qué cuatro y no una

Tres casos reales de este proyecto, cada uno detectado por una capa distinta:

1. El código puede ser perfecto y **la dependencia** tener un CVE crítico → lo ve el SCA.
2. Código y dependencias pueden estar limpios y **el Alpine base** traer un `zlib` vulnerable → lo vio Docker Scout.
3. Todo puede estar limpio y haber **un token en el `.npmrc`** → no lo vio ninguna herramienta; lo vio una revisión humana.

## Tipos de análisis

| Sigla | Qué significa | Qué examina |
|---|---|---|
| **SAST** | *Static Application Security Testing* | El código fuente, **sin ejecutarlo** |
| **SCA** | *Software Composition Analysis* | Las dependencias de terceros, contra bases de CVE |
| Escaneo de contenedor | — | Los paquetes del sistema operativo de la imagen |
| Escaneo de secretos | — | Credenciales en el código o en el historial |
| **DAST** | *Dynamic Application Security Testing* | La aplicación corriendo. **No implementado**: el proyecto es una librería, sin endpoints que atacar |

## Qué aporta cada una

### SonarCloud
Workflow: [`sonarcloud.yml`](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/blob/main/.github/workflows/sonarcloud.yml) · [Panel del proyecto](https://sonarcloud.io/summary/overall?id=2026-2-AV-AUY1102-Grupo-7_AUY1102-EV3_LO_AR)

Analiza calidad y seguridad del código propio, exige cobertura sobre código nuevo y aplica reglas sobre los propios workflows. Detectó un caso de **log injection** (`tssecurity:S5145`) y exigió fijar las acciones por SHA (`githubactions:S7637`).

### Snyk
Dos análisis en un job: **Snyk Open Source** (dependencias) y **Snyk Code** (SAST). Detectó un **XSS** y credenciales escritas en el código.

### Docker Scout
Escanea la imagen construida. Detectó **`CVE-2026-4738`**, crítico, en `zlib`. Hoy la imagen reporta **0 vulnerabilidades**.

### GitHub Advanced Security
Workflow: [`ghas.yml`](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/blob/main/.github/workflows/ghas.yml) · [Pestaña Security](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/security)

Tres jobs:

| Job | Qué hace |
|---|---|
| `dependency-review` | Bloquea dependencias nuevas con vulnerabilidades críticas. Solo en PR |
| `secret-scanning` | **TruffleHog** sobre el código y el historial |
| `codeql` | Análisis semántico de JavaScript y TypeScript |

Además, en el repositorio están activos el *secret scanning* de GitHub y la *push protection*.

## Vocabulario

- **CVE**: identificador público y único de una vulnerabilidad conocida (`CVE-2026-4738`).
- **CVSS**: puntaje de 0 a 10 que gradúa su severidad; de ahí salen Low, Medium, High y Critical.
- **Falso positivo**: hallazgo que no es explotable en este contexto. Se revisa caso a caso; silenciar en bloque es la forma más rápida de volver inútil una herramienta.
