# Operations — update-manager

## Comandos

Cada tarea de moon ejecuta su script de `package.json` con `bun run`:

- **Arrancar**: `moon run :start` (o `:dev`, en modo watch). Instalado: `um`.
- **Build**: `moon run :build`, que compila `bin/update-manager.exe` y lo copia a `bin/um.exe` (en `.gitignore`).
- **Calidad**: `moon run :lint` (`prettier --check` + `eslint src`), `:lint-fix` y `:typecheck` (`tsc --noEmit`).
- **Dependencias**: `moon run :deps-update`, que lanza `ncu --interactive --format group`.
- **Instalación local**: `moon run :link`.

- **Solo Bun**: `bunfig.toml` lleva `[run] bun = true`, así que `eslint`, `prettier` y `tsc` corren con Bun aunque su shebang diga `node`. No hay `engines.node`. `@types/node` sí es devDep, porque son los tipos de la API de Node que implementa Bun, y `bun-types` la pide con `*`.
- **Versiones exactas**: `package.json` no lleva `^` ni `~`, y `bunfig.toml` (`[install] exact = true`) hace que `bun add` también fije la versión exacta. Se suben a mano con `moon run :deps-update`.

## Testing

TDD con `bun test` para la lógica pura y la vista de ink (`src/ui/*.test.tsx`, con `renderToString` de ink, sin `ink-testing-library`; los prompts se prueban con el stdin falso de `src/ui/testStdin.ts`, y entre teclas que montan otro prompt hay que esperar ~250 ms, porque ink tarda en suscribir el `useInput` de un componente montado de forma asíncrona y la tecla anterior se pierde; con la CPU cargada esas pausas rebasan el tope de 5 s de `bun test`, y `--timeout 30000` separa el timeout del fallo real. `renderToString` parte a 80 columnas si no recibe `columns`: lo que sustituye a un `console.log` pasa `{ columns: Infinity }`. Prettier colapsa los espacios repetidos del texto JSX: un literal como `└  …` va como expresión de cadena): los parsers de salida de cada gestor viven en `src/providers/parsers.ts` y se prueban en `src/providers/parsers.test.ts`. La parte que lanza procesos (`runCommand`, `updatePackage`, el flujo de `index.ts`) no tiene tests. Se verifica con smoke manual: `um check` y, si el cambio toca actualizaciones, `um update <provider>` en la máquina real. No hay CI.

- **Suites**: `test` · `moon run :test` (`:test-coverage` para cobertura) · ~35 s · unitario
- **Sin filtro**: `package.json`, `bun.lock`, `bunfig.toml`, `tsconfig.json`, `moon.yml`, `.moon/**`, `.prototools`, `src/ui/testStdin.ts`
- **Lint**: `moon run :lint` (`prettier --check` + `eslint src`); no hay pre-commit
- **CI de la base**: `ninguna`
- **Temporales**: `test` · `no declarado`
