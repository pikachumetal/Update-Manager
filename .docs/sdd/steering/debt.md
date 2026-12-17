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
| Chocolatey y Scoop parsean dentro de su provider, fuera de `parsers.ts` y sin tests | sin determinar | roadmap 2.x | bajo: los dos providers están desactivados por defecto | — | 2026-10-06 |
| No hay CI de tests ni de typecheck: `.github/workflows/` solo lanza Claude Code | sin determinar | roadmap 2.x | medio: los rojos de arriba llegaron a `develop` sin aviso | — | 2026-10-06 |
| `src/index.ts` concentra 557 líneas: comandos, menús, render y flujo de force | sin determinar | roadmap 2.x | bajo: crece con cada comando | — | 2026-10-06 |
| `um check` no lista WinGet (ni con updates ni con ✓) en la máquina del autor; igual en `develop` antes de la 0001. Re-medido el 2026-10-20 ([walkthrough 0012](../changes/20261020-071630-feature-0012-agents-provider/walkthrough.md)): `um check` sí lista WinGet con sus updates | sin determinar | [walkthrough 0012](../changes/20261020-071630-feature-0012-agents-provider/walkthrough.md) | bajo: no se reproduce hoy | si vuelve a fallar | 2026-10-06 |
| `src/ui/CheckApp.tsx` (feature 0005): `pc.createColors` ignora `NO_COLOR`/`FORCE_COLOR` en el aviso de stderr; `Summary` sale vacío si todas las updates son `error` (develop omitía la línea); `key={update.id}` duplicable; sin test del rechazo de `load`; un rechazo que no sea `Error` cuenta como resultado | defecto del producto | [walkthrough 0005](../changes/20261008-150312-feature-0005-ink-base-check/walkthrough.md) | bajo: casos que hoy no se dan con los parsers actuales | — | 2026-10-08 |
| `src/ui/` (feature 0006): colores del prompt no calcados de clack (`◼` verde, `│`/`└` cian con el prompt activo, `/` atenuado); dos componentes `Rail` con el mismo nombre (`UpdateApp.tsx`, `UpdateProgress.tsx`); pausas fijas de 250 ms en `UpdateApp.test.tsx` (~35 s la suite UI sola) | defecto del producto | [walkthrough 0006](../changes/20261008-175953-feature-0006-ink-update/walkthrough.md) | bajo: cosmético y lentitud de tests | — | 2026-10-08 |
| `src/ui/` (feature 0007): `lists only registered providers` (`menu.test.tsx`) prueba el mapeo 1:1, no el filtrado del registro (renombrar a `maps one option per row in order`); `PromptApp` con ~21 líneas; su efecto depende de `onDone` (una flecha nueva por render) y un re-render tras responder repite `onDone` y `exit()` | prueba o molde | [walkthrough 0007](../changes/20261008-165945-feature-0007-ink-menu-providers-ignore/walkthrough.md) | bajo: nombre engañoso y repetición sin efecto visible | — | 2026-10-08 |
| `src/ui/` (feature 0009): `menu.tsx` (`print`) y `CheckApp.tsx` (`printCheckError`) siguen partiendo a 80 columnas; el `■` de `printErrorLine` pierde el rojo con stdout redirigido (chalk decide por stdout); `ProviderStatus` (`commands.tsx`) duplica `ProviderState` (`menu.tsx`); `IGNORED_TITLE` exportado y repetido frente a `printProvidersNotice`; el handler de `main` imprime `stack` y pierde `cause` y los `errors` de un `AggregateError`; los `print*` sin test propio salvo `printNotice` y `printErrorLine` | defecto del producto | [walkthrough 0009](../changes/20261015-092338-feature-0009-ink-rest-cli/walkthrough.md) | bajo: líneas largas raras y cosmético | — | 2026-10-15 |
| Providers `cargo`/`rustup` (feature 0010): `(unknown version)` de un toolchain sale como `(unknown`; crates de git ignorados; `rustup self update` con 60 s; `runCommand` solo mata `cmd.exe` al agotar el timeout (`cargo install` huérfano, común a todos los providers) | defecto del producto | [walkthrough 0010](../changes/20261019-100523-feature-0010-cargo-provider/walkthrough.md) | bajo: casos raros o previos | — | 2026-10-19 |
| TypeScript sigue en 6.0.3: `typescript-eslint` 8.71.1 exige `typescript <6.1.0` y bloquea pasar a TS 7 | sin determinar | roadmap 2.x | bajo: sin impacto en `um`; se pierde el compilador nativo de TS 7 | a que `typescript-eslint` admita TS 7 | 2026-10-06 |

## Lista

| Ítem | Causa | Origen | Impacto | Evidencia | Remedio temporal | Arreglo | Destino |
| --- | --- | --- | --- | --- | --- | --- | --- |
