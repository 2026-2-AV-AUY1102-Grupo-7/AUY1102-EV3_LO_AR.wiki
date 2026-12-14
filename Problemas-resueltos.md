# Problemas resueltos

Cada fila es un defecto real, con su causa y su corrección. El detalle completo está en la sección correspondiente del [informe técnico](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/blob/main/INFORME-EV3-AUY1102.md).

## Los más instructivos

### La imagen construía pero no arrancaba

**Síntoma:** el `Dockerfile` compilaba sin errores y la imagen final no ejecutaba.
**Causa:** `tsconfig.json` tenía `importHelpers: true`, lo que hace que el código compilado llame a `tslib`. Pero `tslib` estaba en las dependencias de desarrollo y la imagen final se instala con `npm ci --omit=dev`.
**Corrección:** `importHelpers: false`, que no obliga a regenerar el `package-lock.json`.
**Lo detectó:** la prueba de aceptación **AC1**, no el build. Es el mejor argumento para justificar que existan pruebas sobre el artefacto.

### CVE crítico en la imagen publicada

**Síntoma:** Docker Scout reportaba **1C** en la imagen.
**Causa:** `CVE-2026-4738` en `zlib 1.3.2-r1`, un paquete del **sistema operativo Alpine base**, no del código ni de las dependencias del proyecto.
**Corrección:** `RUN apk upgrade --no-cache` en la etapa `runtime`. Hoy la imagen reporta 0 vulnerabilidades.

### El quality gate informaba mal la causa

**Síntoma:** al fallar el build, el gate decía *"problemas críticos de seguridad o calidad"* aunque ningún análisis hubiera corrido.
**Causa:** el job trataba el estado `skipped` igual que `failure`.
**Corrección:** [PR #17](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/pull/17). Ver [Quality gate](Quality-gate).

### Token de GitHub en el `.npmrc`

**Síntoma:** un token de acceso personal en texto plano, en un repositorio público.
**Causa:** el archivo venía heredado del repositorio plantilla de la asignatura (commit de 2024) y se arrastró en cada fork.
**Corrección:** hotfix `v1.1.1` — se eliminó el archivo y se agregó a `.gitignore`. Se verificó antes que ninguna dependencia usaba ese registro.
**Lo detectó:** una **revisión humana**, no una herramienta.

## Tabla completa

| Problema | Causa | Corrección |
|---|---|---|
| 9 de 10 suites Jest fallaban en el contenedor | `@faker-js/faker` v10 es solo ESM | `transformIgnorePatterns` en `jest.config.js` |
| `datatype.number is not a function` | Cambio de API en faker v10 | `number.int()` en `IntegerMother` |
| `No words found that match the given length` | `WordMother` con longitud 0 | Guardia para longitud 0 |
| Build fallaba: `TS1208`, `TS7006`, `TS2304` | `src/quality/*` es código inseguro intencional de la EV2 | Excluido en `tsconfig.json` |
| SonarCloud rechazaba por `githubactions:S7637` | Acciones de terceros sin fijar por SHA | Todas fijadas por SHA + permisos mínimos por job |
| TruffleHog: `flag 'fail' cannot be repeated` | `--fail` duplicado | Se quitó el duplicado |
| Docker Scout: `pull-requests: write permission is required` | Permisos insuficientes del job | Permisos ajustados |
| `CVE-2026-4738` crítico en `zlib` | Paquete del Alpine base | `apk upgrade --no-cache` en `runtime` |
| `Snyk Code is not enabled (SNYK-CODE-0005)` | Snyk Code sin habilitar en la organización | Habilitado en app.snyk.io |
| Snyk Code: XSS y credenciales en código | Entrada sin sanear y secreto escrito | Lista blanca de valores; credencial a variable de entorno |
| SonarCloud: log injection `tssecurity:S5145` y cobertura < 80 % | Se registraba una respuesta externa en el log | La función devuelve el dato sin registrarlo; 3 pruebas nuevas |
| HTTP 403 al consultar el gate de Sonar en `develop` | El plan gratuito solo expone el gate de PRs y `main` | El paso solo corre en *pull requests* |
| `startup_failure` en el job `ghas` | Faltaba `packages: read` | Permiso agregado |
| El gate informaba mal la causa | `skipped` tratado como `failure` | [PR #17](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/pull/17) |
| La imagen no arrancaba | `tslib` fuera de la imagen final | `importHelpers: false` |
| `pruebas-aceptacion.sh` sin permiso de ejecución | Commiteado con modo `100644` | `git update-index --chmod=+x` |
| Token `ghp_` en `.npmrc` | Heredado del repositorio plantilla | Hotfix `v1.1.1` |

## Riesgos residuales conocidos

| Tema | Estado |
|---|---|
| Token del `.npmrc` | Eliminado del repositorio, pero **sigue en el historial heredado**. Debe considerarse comprometido y revocarse en su origen |
| Dependabot | 38 alertas abiertas, **37 de dependencias de desarrollo** que no se instalan en la imagen final (`npm ci --omit=dev`). Docker Scout reporta 0 vulnerabilidades en la imagen publicada |
| Quality gate de SonarCloud en `develop` | Solo se verifica en PRs, por el límite del plan gratuito |
| `src/quality/*` | Código inseguro intencional de la EV2. Excluido de la compilación y de la cobertura |
