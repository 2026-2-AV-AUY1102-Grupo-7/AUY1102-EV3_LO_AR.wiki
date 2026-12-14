# Pruebas

## Lo que se cubre

| Tipo | Qué valida | En este proyecto |
|---|---|---|
| **Unitarias** | Una unidad aislada, sin dependencias externas | **21 pruebas Jest** (11 suites), en cada push, **dentro del contenedor** |
| **Aceptación** | El artefacto construido, desde el punto de vista de quien lo consume | **3 pruebas** sobre la imagen, antes de desplegar |
| **Regresión** | Que lo que ya funcionaba siga funcionando tras un cambio | **Automática**: cada push vuelve a ejecutar toda la suite |

**Sobre la regresión:** no es una suite aparte que se escriba a propósito. Es que cada push vuelva a ejecutar todo. Si un cambio rompe una prueba que antes pasaba, eso es una regresión detectada.

## Lo que no se cubre, y por qué

**Pruebas de estrés: no implementadas.** El proyecto es una **librería, no un servicio con servidor**. Una prueba de estrés mide peticiones por segundo, tiempo de respuesta y degradación bajo carga; sin un endpoint que atacar, no hay qué medir.

Dónde irían si existiera el servicio: **después del despliegue al entorno simulado y antes de promover a producción**, con **k6**, **JMeter** o **Artillery**, y con un umbral que corte el despliegue — por ejemplo, *percentil 95 por debajo de 300 ms con 100 usuarios concurrentes*.

**DAST: no implementado**, por la misma razón. Ver [Analisis y seguridad](Analisis-y-seguridad).

## Configuración

`jest.config.js` incluye:

```js
transformIgnorePatterns: ['/node_modules/(?!@faker-js/faker)']
```

Necesario porque `@faker-js/faker` v10 se publica **solo en formato ESM** y Jest, por defecto, no transforma lo que está en `node_modules`.

## Cobertura

**83,33 %** sobre código nuevo en el PR #12, medida por SonarCloud a partir del reporte lcov.

> La cobertura es una **señal, no una meta**. Se puede tener 100 % sin una sola aserción útil: basta ejecutar el código sin comprobar nada de lo que devuelve.

## Pirámide de pruebas

Muchas unitarias (rápidas y baratas), menos integradas, pocas de extremo a extremo (lentas y frágiles). Invertir la pirámide encarece cada cambio, porque cada corrección obliga a esperar las pruebas lentas.
