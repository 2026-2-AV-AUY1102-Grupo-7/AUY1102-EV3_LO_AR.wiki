# Despliegue seguro y continuo

Dos controles distintos y complementarios: uno valida **el artefacto**, el otro exige **una autorización**.

## 1. Pruebas de aceptación

Script: [`scripts/pruebas-aceptacion.sh`](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/blob/main/scripts/pruebas-aceptacion.sh) · Job `acceptance-tests`

Corren sobre la **imagen de producción ya construida**, no sobre el código, y después del quality gate. Si alguna falla, el despliegue no ocurre.

| Prueba | Qué comprueba | Por qué importa |
|---|---|---|
| **AC1** | El contenedor arranca y el proceso termina sin error | Detecta una imagen que compila pero no se ejecuta. **Fue un caso real** (ver [Problemas resueltos](Problemas-resueltos)) |
| **AC2** | La librería expone sus 5 exportaciones públicas | Verifica el contrato tal como lo recibe quien la consume |
| **AC3** | El contenedor no corre como `root` | Requisito de seguridad; evita que una regresión en el `Dockerfile` pase inadvertida |

> Las pruebas **unitarias validan el código**. Las de **aceptación validan el artefacto que se va a desplegar**. Una imagen puede pasar las 21 unitarias y aun así no arrancar.

## 2. Entorno `production`

Job `deploy-production`. El entorno está configurado en *Settings → Environments* con dos controles:

| Control | Qué impide |
|---|---|
| **Revisores obligatorios** (`ayra-serv`, `leonortizg`) | Que un despliegue ocurra sin que una persona responsable lo autorice. GitHub registra **quién y cuándo** |
| **Política de rama** | Que una rama no validada alcance producción: solo `develop` puede desplegar |

Mientras no se apruebe, el pipeline muestra *"production require an approval to start deploying changes"* y el job queda en espera.

## 3. Promoción, no reconstrucción

El job **no vuelve a construir la imagen**. Hace `pull` de la imagen del commit ya validado y le pone la etiqueta `production`:

```bash
docker pull  "$USUARIO/auy1102-ev3:$GITHUB_SHA"
docker tag   "$USUARIO/auy1102-ev3:$GITHUB_SHA" "$USUARIO/auy1102-ev3:production"
docker push  "$USUARIO/auy1102-ev3:production"
```

Está verificado: la etiqueta `production` tiene **el mismo digest** que la imagen del commit validado.

> Si se reconstruyera, podría desplegarse algo que nunca se probó: una dependencia puede cambiar entre dos construcciones. **Lo que se probó es, byte por byte, lo que se despliega.**

## 4. Protección de ramas

Complementa al entorno: aquella exige aprobación **del despliegue**, esta exige aprobación **del código**.

| Regla | `main` | `develop` |
|---|---|---|
| Pull Request obligatorio | Sí | Sí |
| Aprobaciones requeridas | 1 | 1 |
| Las aprobaciones caducan al añadir commits | Sí | Sí |
| Checks obligatorios | `Build Docker y pruebas unitarias` y `Quality gate` | — |
| Conversaciones resueltas | Sí | Sí |
| `force push` y eliminación | Bloqueados | Bloqueados |

**Por qué `develop` no exige checks:** el pipeline se dispara en *push* a `develop` y en *pull request* a `main`, **no** en PRs hacia `develop`. Exigir allí un check que nunca se ejecuta bloquearía toda fusión de forma permanente. La validación de `develop` ocurre igual, en el push posterior a la fusión, y es la que habilita o impide el despliegue.

## Evidencia

[Ejecución `49139421917`](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/actions/runs/49139421917): los 11 jobs en verde, el bloque *Deployment protection rules* con el registro de quién aprobó, y la etiqueta `production` creada en Docker Hub.

## Por qué no es totalmente automático

Porque se automatiza **la ejecución, no la decisión**. Quien aprueba responde por el despliegue, y GitHub deja constancia. Automatizar la decisión eliminaría la responsabilidad, que es justamente lo que no debe automatizarse.
