# Changelog

## 3.8.56 — 2026-12-24

- Mise à niveau vers OmniRoute upstream 3.8.56 (`3.8.56-web`, arm64). Voir les [notes de mise à jour](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.56#before-you-upgrade).

## 3.8.55 — 2026-12-06

- Mise à niveau vers OmniRoute upstream 3.8.55 (`3.8.55-web`, arm64).
- Adaptation du `Dockerfile` de l’add-on à la nouvelle base Wolfi d’OmniRoute (`apk add` au lieu de `apt-get`, avec `bash`, `jq`, `openssl` et `gosu`).
- Retrait du tag `stage: experimental` de la configuration de l’add-on.

## 3.8.54 — 2026-11-17

- Mise à niveau vers OmniRoute upstream 3.8.54 (`3.8.54-web`, arm64).

## 3.8.53 — 2026-11-06

- Mise à niveau vers OmniRoute upstream 3.8.53 (`3.8.53-web`, arm64).
- Vérification d’intégration du mot de passe administrateur fourni via `initial_password` / `INITIAL_PASSWORD`.

## 3.8.52 — 2026-10-20

- Mise à niveau vers OmniRoute upstream 3.8.52 (`3.8.52-web`, arm64).

## 3.8.51 — 2026-10-09

- Mise à niveau vers OmniRoute upstream 3.8.51 (`3.8.51-web`, arm64).
- Aucun changement d'entrypoint ni de chemin de données requis.

## 3.8.50 — 2026-09-27

### Initial release

- OmniRoute Web 3.8.50 for aarch64, including Chromium.
- Persistent SQLite data and encryption secrets in the Home Assistant `/data` volume.
- LAN access to the dashboard and API on port 20128.
- Cold Home Assistant backups for SQLite consistency.
