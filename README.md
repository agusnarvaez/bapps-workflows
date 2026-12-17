# bapps-workflows

Reusable workflows de GitHub Actions para los repos de bapps. Este repo es público y **nunca lleva secretos**:
los secretos los pasa cada repo que llama, con `secrets: inherit`.

Se llaman siempre con el tag móvil `@v1`.

### Mover `v1` (publicar una versión de los workflows)

Mover `v1` cambia lo que corre en **todos** los repos a la vez. El ruleset "Tags de versión (v*): solo admin" bloquea
crear, mover o borrar tags `v*` a todos menos al admin del repo (Agustín): ni las GitHub Apps del panel ni un token
filtrado pueden hacerlo.

1. El cambio entra a `main` por PR.
2. Esperar `selftest` en verde **sobre ese mismo commit**: `gh run list --workflow selftest.yml --commit <sha>`.
3. `git tag -f v1 <sha> && git push -f origin v1` (lo hace el admin).

## Workflows

### `qa.yml`

Valida `bapps.yml` contra `bapps.schema.json` y corre install, lint, test y build (Node y/o Python, se detecta solo).

| Input | Default | Para qué |
|---|---|---|
| `working-directory` | `.` | Carpeta del proyecto |
| `node-version` | `24` | Versión de Node |
| `python-version` | `3.12` | Versión de Python |
| `test-command` | `''` | Pisa la detección (`test:ci`, `test`, `manage.py test`, `pytest`) |
| `manifest-path` | `bapps.yml` | Ruta del manifiesto a validar |

```yaml
jobs:
  qa:
    uses: agusnarvaez/bapps-workflows/.github/workflows/qa.yml@v1
    secrets: inherit
```

### `security.yml`

gitleaks (historial completo, lee `.gitleaksignore`) y osv-scanner.

| Input | Default | Para qué |
|---|---|---|
| `working-directory` | `.` | Carpeta que escanea osv-scanner |

```yaml
jobs:
  security:
    uses: agusnarvaez/bapps-workflows/.github/workflows/security.yml@v1
```

### `release.yml`

release-please: mantiene el release PR y, al mergearse, crea el tag y dispara `deploy-prod.yml` del repo sobre ese tag. Outputs: `release_created`, `tag_name`. El job que lo llama necesita `contents`, `pull-requests`, `issues` y `actions` en `write` (ver `templates/release.yml`).

Opcional: con los secretos `RELEASE_APP_CLIENT_ID` y `RELEASE_APP_KEY` (GitHub App "bapps-release", con Contents, Pull
requests e Issues en escritura) y `secrets: inherit` en el job que lo llama, release-please abre el release PR con el
token de la App. Así el PR no lo abre `github-actions[bot]` y el CI del repo corre solo: los PRs de ese bot quedan en
`action_required` o fallan al arrancar. Sin esos secretos usa `github.token`, como antes.

Las plantillas para los repos están en `templates/`.

### `deploy-vps.yml`: herramienta de revisión de diseño

En `env: testing` y `kind: static`, si el `bapps.yml` del repo tiene `design_review`, agrega a cada `.html` del build el
`<script>` de la herramienta de revisión de mailing-api (`/review/review.js`) con `data-site` = `id` y las claves de
`design_review` como `data-*`, más `noindex`. Prod nunca la lleva. Así un proyecto en etapa de diseño no toca código:

```yaml
# bapps.yml
design_review: { color: '#1A1A1A', bg: '#FFF9F0', what: las maquetas }
```

### `selftest.yml`

Prueba los dos de arriba contra los fixtures de `tests/`. No se llama desde afuera.

## `bapps.schema.json`

Generado desde el zod de bapps-console (`pnpm --dir apps/api schema:gen`). No se edita a mano.
