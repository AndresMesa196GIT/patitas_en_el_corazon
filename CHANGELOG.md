# Changelog

Todos los cambios relevantes de Patitas en el Corazón se documentan aquí.
El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y las versiones siguen [Versionado Semántico](https://semver.org/lang/es/).

## [1.3.0] - 2026-12-05

Entrega final: documentación de versiones.

### Añadido

- Este archivo `CHANGELOG.md` con el historial de versiones.

## [1.2.0] - 2026-12-02

Entrega 3 (parcial): integración continua en la nube y publicación de imágenes.

### Añadido

- Etiquetado de las imágenes de Jenkins con número de build y commit (`dbd0f57`).
- Prueba de comunicación entre contenedores en el workflow de GitHub Actions (`9988327`).
- Configuración de CircleCI, `.circleci/config.yml` (`3a4a1f2`) y su prueba (`393be0b`).
- Publicación de las imágenes `patitas-app` y `patitas-db` en GitHub Container Registry (`2e7d874`).

### Corregido

- Reintentos al publicar en GHCR por fallos de red intermitentes (`bae8b08`).
- Nombre del host de la base de datos tras la prueba de fallo en los tres servicios (`8cf210b` provoca el fallo, `c231df4` lo corrige).

## [1.1.0] - 2026-11-22

Entrega 2: Jenkins con pipeline como código.

### Añadido

- Jenkins en contenedor con volumen persistente (`fe0f52e`).
- `Jenkinsfile` y `Dockerfile` de la base de datos (`7177c1b`).
- Etapa Test con prueba de comunicación entre contenedores (`1e2034d`).

### Corregido

- Nombre de host de la base de datos incorrecto, probado a propósito en `2c12ac6` y corregido en `3492cc3`.

## [1.0.0] - 2026-11-09

Entrega 1: dos contenedores con Docker Compose.

### Añadido

- Sitio estático movido a `app/public` (`a6a6596`).
- Docker, Compose y workflow de CI (`2708bba`).
- Conexión de las adopciones con la API de mascotas (`896634c`).
- Opción de borrar mascotas (`0f1bf48`).
- Sección de créditos en el README (`6b7593f`).

### Corregido

- Carpeta CSS servida también en minúsculas (`f8c59bb`).

## Antes de v1.0.0 (aplicación base, abril 2026)

Código base de un proyecto de un semestre anterior.

- Commit inicial del proyecto (`41e9d16`).
- Funcionalidad de favoritos (`0499f74`).
- Validación de formularios, estilos de login y refactor del formulario de adopción (`bf1640c`, `917126d`, `734c97a`).

[1.3.0]: https://github.com/AndresMesa196GIT/patitas_en_el_corazon/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/AndresMesa196GIT/patitas_en_el_corazon/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/AndresMesa196GIT/patitas_en_el_corazon/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/AndresMesa196GIT/patitas_en_el_corazon/releases/tag/v1.0.0
