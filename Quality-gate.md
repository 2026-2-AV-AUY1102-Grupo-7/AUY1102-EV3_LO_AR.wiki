# Quality gate

Job `quality-gate` en [`ci-cd.yml`](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/blob/main/.github/workflows/ci-cd.yml).

Es el punto donde **criterios objetivos deciden** si el cambio sigue o se detiene. Agrega cinco resultados —build, Snyk, Docker Scout, SonarCloud y GHAS— y corta la publicación si alguno falla.

```yaml
needs: [build-and-test, snyk, docker-scout, sonarcloud, ghas]
if: always()
```

`if: always()` es necesario para que el job se ejecute **aunque alguno de los anteriores falle**: si no, GitHub lo omitiría y no habría nadie que informara la causa.

## Lógica de decisión

1. **¿Falló el build o las pruebas?** → se informa *"Fallo de build o pruebas"* y se corta. Los análisis no llegaron a ejecutarse, así que no hay nada que evaluar.
2. **¿Pasó el build pero falló algún análisis?** → se informa *"Quality gate rechazado"* **nombrando cuál** de los cuatro no pasó.
3. **¿Todo correcto?** → el pipeline continúa hacia las pruebas de aceptación.

## Comprobado en los dos modos de falla

| Ejecución | Qué falló | Qué hizo el gate |
|---|---|---|
| [`47470612075`](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/actions/runs/47470612075) | Docker Scout: CVE crítico en `zlib` | Rechazó y *Publicar en Docker Hub* quedó **omitido** |
| [`47478485527`](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/actions/runs/47478485527) | Las pruebas unitarias | Informó *"Fallo de build o pruebas"*, no un rechazo de seguridad |

> Al revisar una ejecución rechazada, el job *Publicar en Docker Hub* aparece en gris. **Ese "omitido" es la evidencia del corte.**

## La corrección del mensaje (PR #17)

La primera versión del gate tenía un defecto que detectó la docente:

- Cuando fallaba el build, los análisis quedaban en estado `skipped`.
- El job trataba `skipped` igual que `failure`.
- Resultado: informaba *"problemas críticos de seguridad o calidad"* **aunque ningún análisis hubiera corrido**.
- El mensaje **mentía sobre la causa**.

El [PR #17](https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR/pull/17) lo corrigió: el job revisa **primero** el build y, solo si pasó, evalúa los análisis y nombra cuál rechazó.

**La lección:** una compuerta de calidad no sirve solo para cortar; tiene que **explicar por qué cortó**. Si informa mal la causa, el equipo pierde tiempo buscando donde no es y termina desconfiando de la herramienta. Una herramienta en la que no se confía es peor que no tenerla, porque da falsa seguridad.

## QA y testing no son lo mismo

- **Testing** verifica el producto: busca los defectos que ya están.
- **QA** asegura el proceso: evita que se introduzcan.

El pipeline es QA. El principio que lo guía es **shift left**: mover la detección lo más temprano posible, porque un defecto encontrado al escribir el código cuesta minutos y el mismo defecto en producción cuesta un incidente.
