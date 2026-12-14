# Ramificación y versionado

Documento de referencia en el repositorio: [`BRANCHING.md`](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/blob/main/BRANCHING.md)

Modelo **Git Flow adaptado**. Ninguna rama admite `push` directo: todo cambio entra por **Pull Request** revisado y aprobado por el otro integrante.

## Ramas permanentes

| Rama | Propósito |
|---|---|
| `main` | Estado de entrega. Cada punto de su historia es publicable y está etiquetado |
| `develop` | Rama de integración. Única autorizada a desplegar a `production` |

## Ramas temporales

| Rama | Nace de | Se integra en | Para qué |
|---|---|---|---|
| `feature/*` | `develop` | `develop` | Una funcionalidad nueva |
| `release/*` | `develop` | `main` + tag | Preparar una versión. **No admite funcionalidades nuevas** |
| `hotfix/*` | **`main`** | **`main` y `develop`** | Corrección urgente sobre lo ya entregado |
| `fix/*` | `develop` | `develop` | Defecto detectado durante el desarrollo, no urgente |
| `docs/*` | su origen | su origen | Documentación o evidencias |

## Las tres preguntas que importan

**¿Para qué sirve `release/*` si ya existe `develop`?**
Para **congelar el alcance**. Mientras se valida la versión, `develop` sigue recibiendo trabajo que entrará en la siguiente. Sin `release/*`, o se paraliza el equipo o se entrega algo que cambió mientras se validaba.

**¿Por qué `hotfix/*` nace de `main` y no de `develop`?**
Porque corrige **lo que ya está entregado**. Si naciera de `develop`, arrastraría a producción trabajo todavía sin validar. El hotfix debe llevar solo la corrección.

**¿Por qué el hotfix exige un segundo PR hacia `develop`?**
Porque si solo se fusionara a `main`, `develop` seguiría conteniendo el defecto y **la siguiente versión lo reintroduciría**.

## Flujos ejecutados

```
develop ──▶ release/1.1.0 ──PR #28──▶ main ──▶ tag v1.1.0

main ──▶ hotfix/1.1.1-npmrc-token ──PR #29──▶ main ──▶ tag v1.1.1
                                  └──PR #30──▶ develop
```

El hotfix corrigió un problema real: un token de GitHub en texto plano en el `.npmrc`, heredado del repositorio plantilla desde 2024.

## Semantic Versioning

`MAJOR.MINOR.PATCH`

| Se incrementa | Cuándo | En este proyecto |
|---|---|---|
| **MAJOR** | Cambio **incompatible**: lo que funcionaba puede romperse | — |
| **MINOR** | Funcionalidad nueva **compatible** | [`v1.1.0`](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/releases/tag/v1.1.0): pruebas de aceptación y despliegue |
| **PATCH** | Corrección **compatible**, sin funcionalidad nueva | [`v1.1.1`](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/releases/tag/v1.1.1): se elimina el token del `.npmrc` |

Al subir MAJOR, MINOR y PATCH vuelven a 0. Al subir MINOR, PATCH vuelve a 0.

**El número no indica calidad: indica el riesgo de actualizar.** De `1.1.0` a `1.1.1` se actualiza sin pensar; de `1.x` a `2.0` hay que leer qué se rompió.

Y hay coherencia entre ambos sistemas: **`release/*` produce MINOR y `hotfix/*` produce PATCH**. La estrategia de ramas y el versionado dicen lo mismo con dos lenguajes distintos.

## Alternativa considerada

**Trunk-based development**: una sola rama de larga vida y ramas de vida muy corta. Encaja con equipos que despliegan muchas veces al día. Git Flow se ajusta mejor a versiones discretas y entregas evaluables, que es el caso de este proyecto.
