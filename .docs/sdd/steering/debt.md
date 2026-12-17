# Deuda técnica — update-manager

## Por triar

| Ítem | Origen | Fecha |
| --- | --- | --- |
| `loadConfig` (`src/config.ts`) devuelve los defaults en silencio si `config.json` no valida, y el siguiente `saveConfig` lo sobrescribe · impacto: alto | roadmap 2.x | 2026-10-06 |
| `check <provider>` y `update <provider>` (`src/index.ts`) no filtran `ignoredPackages` ni `installedVersions`; el filtro solo vive en `checkAllProviders` · impacto: medio | roadmap 2.x | 2026-10-06 |
| Código sin uso: `updateAll()` en `BaseProvider` y en 9 providers, `requiresAdmin` y `parseTableOutput` (`runner.ts`) · impacto: bajo | [walkthrough 0001](../changes/20261006-120318-feature-0001-tooling-moon/walkthrough.md) | 2026-10-06 |
| `um update --yes` (sin provider) toma `--yes` como provider y falla con `Provider "--yes" not found` (`src/index.ts`, `updateCommand(args[1], …)`); `printHelp` lo anuncia · impacto: medio | roadmap 2.x | 2026-10-06 |
| pnpm: `um check` muestra un update `[WARN] Using → skips`. Causa: `pnpm outdated -g --json` escribe `[WARN] Using --global skips…` antes del JSON, `parseNpmJsonOutput` falla el `JSON.parse` y devuelve `[]`, y `pnpm.ts` recurre a `parsePnpmTableOutput`, que toma la línea como paquete. Fix: `parseNpmJsonOutput` parsea desde el primer `{` · impacto: bajo | roadmap 2.x | 2026-10-06 |
| Provider de proto: parsea la tabla de texto (corta `3.14.8+20261003` a `3.14.8+202`; con un agente en el entorno proto 0.62 escribe NDJSON, de ahí los 2 tests en rojo de `parseProtoOutput`) y actualiza con `proto install <tool>`, que no instala un `newest_version` con sufijo de build (python exige `proto install python 3 --pin`) · impacto: medio | roadmap 2.x | 2026-10-06 |
| `um check`: un provider cuyo `checkUpdates` lanza sale igualmente como `<icono> <nombre> ✓` (`collectUpdates` lo cuenta como consultado); visto con Cargo sin cargo-update en la feature 0010 · impacto: medio | [walkthrough 0010](../changes/20261019-100523-feature-0010-cargo-provider/walkthrough.md) | 2026-10-19 |
| `parseProtoOutput` toma la fila de continuación de una versión partida como un tool: con un update de java, `.0.1.1+4  .0.2.0+4  …` sale como el tool `.0.1.1+4` (4 columnas, `current !== newest`, `newest` casa `/^[\d.]+/`); misma familia que la fila «Provider de proto» · impacto: medio | [patch 0014](../changes/20261217-103625-patch-0014-proto-test-fixtures/patch.md) | 2026-12-17 |

## En espera

| Ítem | Causa | Origen | Impacto | Falta | Fecha |
| --- | --- | --- | --- | --- | --- |
| Providers `cargo`/`rustup` (feature 0010): `(unknown version)` de un toolchain sale como `(unknown`; crates de git ignorados; `rustup self update` con 60 s; `runCommand` solo mata `cmd.exe` al agotar el timeout (`cargo install` huérfano, común a todos los providers) | defecto del producto | [walkthrough 0010](../changes/20261019-100523-feature-0010-cargo-provider/walkthrough.md) | bajo: casos raros o previos | — | 2026-10-19 |

## Lista

| Ítem | Causa | Origen | Impacto | Evidencia | Remedio temporal | Arreglo | Destino |
| --- | --- | --- | --- | --- | --- | --- | --- |
