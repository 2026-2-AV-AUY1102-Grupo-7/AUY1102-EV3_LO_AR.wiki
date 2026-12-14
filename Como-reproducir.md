# Cómo reproducir

## Requisitos

- **Docker** con el motor en ejecución
- **Git**
- Opcionalmente **Node.js 24** si se quiere ejecutar las pruebas fuera del contenedor

## Clonar y construir

```bash
git clone https://github.com/2026-2-AV-AUY1102-Grupo-7/AUY1102-EV3_LO_AR.git
cd AUY1102-EV3_LO_AR
```

### Pruebas unitarias dentro del contenedor

```bash
docker build --target test -t auy1102-ev3:test .
docker run --rm auy1102-ev3:test
```

### Imagen de producción

```bash
docker build --target runtime -t auy1102-ev3:local .
```

### Pruebas de aceptación

```bash
scripts/pruebas-aceptacion.sh auy1102-ev3:local
```

Ejecuta las tres: que la imagen arranque, que exponga su API pública y que no corra como `root`. Devuelve código distinto de cero si alguna falla.

### Usar la imagen publicada

```bash
docker pull ayraserv/auy1102-ev3:production
docker run --rm ayraserv/auy1102-ev3:production
```

## Secretos requeridos en GitHub

Para que el pipeline funcione en un fork hay que configurar, en *Settings → Secrets and variables → Actions*:

| Secreto | Para qué |
|---|---|
| `DOCKERHUB_USERNAME` | Usuario de Docker Hub |
| `DOCKERHUB_TOKEN` | Token de acceso de Docker Hub con permiso de escritura |
| `SNYK_TOKEN` | Token de Snyk |
| `SONAR_TOKEN` | Token de SonarCloud |

## Configuración adicional

| Qué | Dónde |
|---|---|
| Entorno `production` con revisores y política de rama | *Settings → Environments* |
| Protección de ramas en `main` y `develop` | *Settings → Branches* |
| Secret scanning y push protection | *Settings → Code security* |
| Proyecto de SonarCloud vinculado | [sonarcloud.io](https://sonarcloud.io) |

> Al transferir un repositorio entre cuentas u organizaciones, **GitHub desactiva el secret scanning y la push protection**. Hay que volver a activarlos.

## Cómo contribuir

1. Crear una rama desde `develop` siguiendo la convención de [Ramificacion y versionado](Ramificacion-y-versionado).
2. Abrir un Pull Request. El pipeline se ejecuta solo.
3. Esperar la aprobación del otro integrante: `main` y `develop` exigen una revisión y los checks en verde.
4. Para una versión, usar `release/*`; para una corrección urgente sobre lo entregado, `hotfix/*` desde `main`, con el segundo PR de vuelta a `develop`.
