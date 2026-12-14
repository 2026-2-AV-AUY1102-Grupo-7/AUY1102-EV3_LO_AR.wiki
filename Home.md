# AUY1102-EV3_LO_AR · Wiki del proyecto

Pipeline de **CI/CD** con GitHub Actions y Docker sobre una librería TypeScript de *value objects*.
Asignatura **AUY1102 · Ciclo de Vida del Software I** — Duoc UC.

| | |
|---|---|
| **Integrantes** | Leonardo Ortiz · Albert Ruiz |
| **Repositorio** | [AUY1102-EV3_LO_AR](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR) (público) |
| **Imagen publicada** | [`ayraserv/auy1102-ev3`](https://hub.docker.com/r/ayraserv/auy1102-ev3/tags) |
| **Versiones** | [`v1.1.0`](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/releases/tag/v1.1.0) · [`v1.1.1`](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/releases/tag/v1.1.1) |
| **Informe técnico** | [INFORME-EV3-AUY1102.md](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/blob/main/INFORME-EV3-AUY1102.md) |

---

## Qué resuelve este proyecto

El repositorio de partida tenía código y pruebas, pero **ninguna automatización**: alguien debía acordarse de construir, probar y revisar. Eso dejaba tres huecos:

- Sin contenedor, **no había un entorno común**: funcionaba en una máquina y fallaba en otra.
- Sin análisis automático, **una vulnerabilidad solo aparecía si alguien la buscaba**.
- Sin compuerta de calidad, **un fallo llegaba igual hasta el final**.

Hoy cada cambio atraviesa **nueve etapas automáticas** y nada se despliega sin pasar por una compuerta que puede cortar el proceso.

```
Build y 21 pruebas → 4 análisis → Quality gate → 3 pruebas de aceptación → Docker Hub → Producción
   (en contenedor)   (en paralelo)  (corta aquí)     (sobre la imagen)      (etiqueta=SHA)  (con aprobación)
```

---

## Índice

| Página | Qué contiene |
|---|---|
| **[Arquitectura del pipeline](Arquitectura-del-pipeline)** | Los 9 jobs, disparadores y seguridad del propio pipeline |
| **[Dockerizacion](Dockerizacion)** | Dockerfile multi-etapa y las decisiones detrás |
| **[Analisis y seguridad](Analisis-y-seguridad)** | SonarCloud, Snyk, Docker Scout y GHAS: qué ve cada uno |
| **[Quality gate](Quality-gate)** | Cómo corta el despliegue y por qué el mensaje importa |
| **[Despliegue](Despliegue)** | Pruebas de aceptación, entorno `production` y aprobación |
| **[Ramificacion y versionado](Ramificacion-y-versionado)** | Git Flow adaptado y Semantic Versioning |
| **[Pruebas](Pruebas)** | Unitarias, aceptación, regresión y lo que no se cubre |
| **[Problemas resueltos](Problemas-resueltos)** | Cada defecto encontrado, su causa y su corrección |
| **[Como reproducir](Como-reproducir)** | Comandos, secretos y requisitos para levantarlo |

---

## Cifras

| Cifra | Qué es |
|---|---|
| **9** | Jobs en el pipeline |
| **21** | Pruebas unitarias (11 suites), ejecutadas dentro del contenedor |
| **3** | Pruebas de aceptación sobre la imagen final |
| **0** | Vulnerabilidades en la imagen publicada (antes: 1 crítica) |
| **83,33 %** | Cobertura sobre código nuevo |
| **≈ 2 min 41 s** | Duración del pipeline completo |
