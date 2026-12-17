# Update Manager

CLI interactiva (Bun + TypeScript) que consulta y aplica actualizaciones de varios gestores de paquetes en Windows. El proyecto se trabaja con el kit SDD: la documentación de anclaje vive en `.docs/sdd/`.

## Documentos

- `PRODUCT.md`: qué hace el sistema y su glosario (provider, status, force, `installedVersions`…).
- `.docs/sdd/steering/operations.md`: comandos `moon run` (lint, typecheck, test, build, deps-update) y política de testing.
- `.docs/sdd/steering/architecture.md`: piezas, comandos reales de cada provider, flujo y dónde va lo nuevo.
- `.docs/sdd/steering/constitution.md`: principios, convenciones (ramas, commits) y reglas de producto. Manda sobre cualquier spec.
- `ROADMAP.md`: Now, Next y Later.
- `.docs/sdd/steering/debt.md`: deuda técnica.

## Comandos

- Antes de commitear: `moon run :lint :typecheck :test`. Todo corre con Bun (`bunfig.toml`), sin Node.
- moon cachea por inputs: cuando cambien dependencias o `tsconfig.json`, añade `--force` para no fiarte de un verde cacheado.

## Reglas críticas

- `~/.config/update-manager/config.json` es del usuario: un cambio de `ConfigSchema` nunca rompe un fichero ya existente.
- Los comandos externos pasan siempre por `runCommand` / `runPowerShell` (`src/runner.ts`).
- Un parser nuevo va en `src/providers/parsers.ts`, con su test en `parsers.test.ts` y una salida real como fixture.
- Nada de refactor oportunista: la deuda se salda desde `.docs/sdd/steering/debt.md`, en su propio patch.
- Gitflow: se trabaja desde `develop`. `main` y los tags los mueve una persona.
- Cada vez que se sube `main` con un tag `vX.Y.Z`, se crea su GitHub Release con las notas de esa versión del changelog y `bin/um.exe` adjunto, usando la cuenta `pikachumetal` de `gh` (`GH_TOKEN=$(gh auth token --user pikachumetal)`). Detalle en `constitution.md`, «Ramas».
