# Dockerización

Archivo: [`Dockerfile`](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/blob/main/Dockerfile)

## Las cuatro etapas

| Etapa | Qué hace | ¿Llega al despliegue? |
|---|---|---|
| `base` | Instala las dependencias con `npm ci --ignore-scripts` | No |
| `test` | Copia el código y ejecuta las 21 pruebas unitarias | No |
| `build` | Compila TypeScript a JavaScript en `dist/` | No |
| `runtime` | Imagen final: solo `dist/` y dependencias de producción | **Sí** |

## Por qué multi-etapa

La imagen final **no lleva código fuente, compilador ni dependencias de desarrollo**. El beneficio visible es el peso (66 MB, 191 paquetes); el importante es la **superficie de ataque**: lo que no está en la imagen no se puede explotar. Un compilador dentro de una imagen en producción es una herramienta para quien entre.

## Por qué las pruebas corren dentro del contenedor

Porque así se ejecutan **en el mismo entorno donde correrá la aplicación**. Si pasaran en la máquina del *runner* y fallaran en el contenedor, el pipeline estaría dando una garantía falsa.

La etapa `test` se construye con `--target test` y se ejecuta con `docker run`.

## Decisiones de seguridad de la imagen

### `USER node`

El contenedor **no corre como `root`**. Si una vulnerabilidad de la aplicación llega a explotarse, el atacante queda con los permisos de un usuario sin privilegios. La prueba de aceptación **AC3** verifica esto en cada despliegue.

### `RUN apk upgrade --no-cache`

Actualiza los paquetes del sistema del Alpine base. Se agregó para corregir **`CVE-2026-4738`**, crítico, en `zlib 1.3.2-r1`, detectado por Docker Scout. Ver [Problemas resueltos](Problemas-resueltos).

### `.dockerignore`

Evita que `node_modules`, archivos locales y credenciales entren al contexto de build.

## Etiquetado

Cada imagen publicada lleva **tres etiquetas**:

| Etiqueta | Para qué |
|---|---|
| `latest` | Última publicada desde `develop` |
| `<SHA del commit>` | Trazabilidad: permite saber exactamente qué código hay dentro |
| `production` | La que está desplegada, promovida tras aprobación manual |
