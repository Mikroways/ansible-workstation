# Changelog

Todos los cambios importantes del rol `mikroways.workstation` se registran en
este archivo. El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/)
y el rol usa [Semantic Versioning](https://semver.org/lang/es/).

## [2.15.1] - 2026-12-22

### Fixed

- `bitwarden` en `workstation_asdf_tools` pasa de `[ latest ]` a `[]`. Con
  `workstation_asdf_install_versions: true`, `asdf install bitwarden latest`
  fallaba desde Bitwarden CLI 2026.11.0: el zip de Linux cambió de nombre
  (`bw-bit-linux-*` / `bw-oss-linux-*`) y el plugin de asdf todavía busca
  `bw-linux-*`. El rol agrega el plugin, pero no instala una versión. Para
  instalar `bw`, fijá una versión anterior a 2026.11.0 (por ejemplo
  `bitwarden: [ "2026.10.1" ]`).

### Tests

- Escenario `asdf-plugins-only`: verifica que el default de `bitwarden` no
  tiene versiones.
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
