# Changelog

Todos los cambios importantes del rol `mikroways.workstation` se registran en
este archivo. El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/)
y el rol usa [Semantic Versioning](https://semver.org/lang/es/).

## [Unreleased]

### Changed

- `geerlingguy.docker` pasa de 8.0.0 a 8.0.1. En Debian y Ubuntu suma la variable
  `docker_apt_repo_url`, con el mismo valor de antes por defecto.
- `geerlingguy.docker` se baja de GitHub y no de Galaxy.

### Added

- Renovate (`renovate.json5` y `.github/workflows/renovate.yml`) propone las
  versiones nuevas de los roles de `meta/requirements.yml`.

### Tests

- Los escenarios de Molecule corren en el CI con un servidor de Galaxy inválido.

## [2.15.1] - 2026-12-22

### Fixed

- `bitwarden` en `workstation_asdf_tools` pasa de `[ latest ]` a
  `[ "2026.10.1" ]`. Con `workstation_asdf_install_versions: true`,
  `asdf install bitwarden latest` fallaba desde Bitwarden CLI 2026.11.0: el zip
  de Linux cambió de nombre (`bw-bit-linux-*` / `bw-oss-linux-*`) y el plugin
  de asdf todavía busca `bw-linux-*`. 2026.10.1 es la última versión que baja
  el plugin. Además, los clientes 2026.12.0 en adelante requieren
  Vaultwarden 1.38.0, y el servidor tiene la 1.37.5. Por eso el rol no usa
  `latest`.

### Tests

- Escenario `asdf-plugins-only`: verifica que el default de `bitwarden` es
  `2026.10.1`.
- Escenario `default`: instala `bitwarden` 2026.10.1 y verifica `bw --version`.

## [2.15.0] - 2026-12-21

### Added

- Variable `workstation_asdf_install_versions` (default `true`). Con `false`,
  el rol agrega los plugins de `workstation_asdf_tools`, pero no instala
  versiones ni fija la versión global.
- Escenario de Molecule `asdf-plugins-only` (Ubuntu 22.04) y su paso en el CI.

### Removed

- `gohugo` de `workstation_asdf_tools`. El repositorio del plugin en el índice
  de asdf ya no existe y `asdf plugin add gohugo` falla con
  `Repository not found`.

### Known issues

- `bitwarden: [latest]` sigue en los defaults. Con
  `workstation_asdf_install_versions: true`, `asdf install bitwarden latest`
  falla desde Bitwarden CLI 2026.11.0: el zip de Linux cambió de nombre
  (`bw-bit-linux-*` / `bw-oss-linux-*`) y el plugin de asdf todavía busca
  `bw-linux-*`. Corregido en 2.15.1.

## [2.14.0]

- Versión anterior a este archivo. Ver el historial de git y los tags.
