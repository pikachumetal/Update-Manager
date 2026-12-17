---
id: 20261217-103625-patch-0014-proto-test-fixtures
task: 0014
title: Patch — fixtures reales de proto en los tests de `parseProtoOutput`
type: patch
solution: causa raíz
status: done
created: 2026-12-17
branch: patch/0014-proto-test-fixtures
commit: 5002763
---

# Patch 0014 — fixtures reales de proto en los tests de `parseProtoOutput`

Validación: dev-lead — es el gate de la release de la 0012; el dev-lead confirma que la suite queda en verde.

## Capacidades

- Ninguna, porque ninguna capacidad describe los tests de `parseProtoOutput`: el parser no cambia.

## 1. Síntoma

Fila de «Por triar» de `steering/debt.md`: «`bun test`: 2 tests en rojo en `parseProtoOutput` (`parses proto outdated output`, `ignores invalid lines`): esperan 2 y 1 resultados y reciben 0». Medido el 2026-12-17 sobre `develop` (`5ba2f8c`): `bun test` → `104 pass · 2 fail`, `Expected length: 1 · Received length: 0` en `src/providers/parsers.test.ts:120`. Bloquea el corte de la release de la 0012.

## 2. Causa raíz

Los tests prueban un formato que proto ya no escribe y que el parser ya no lee. `ed9aa67` (2026-01-07) creó los tests con el formato de flecha `node 20.10.0 -> 20.11.0`, que el parser de entonces leía con la regex `(?:->|→)`. `9e4b25f` (2026-01-15, «Fix multiple provider issues…») reescribió `parseProtoOutput` para la tabla con bordes que escribe `proto outdated` (`│bun   1.4.3   1.4.5 …│`, columnas separadas por 2 o más espacios) y no tocó los tests, que siguen con el formato de flecha: ninguna línea suya tiene 4 columnas, y el parser devuelve `[]`.

Evidencia: con la salida real de proto 0.65 (`proto outdated` fuera del entorno de agente, en este repo), `parseProtoOutput` devuelve `bun 1.4.3 → 1.4.5` y `moon 2.6.2 → 2.6.10`. El parser es correcto para lo que proto escribe hoy; el fallo es del test (`prueba o molde`).

Fuera de alcance: dentro de un agente proto escribe NDJSON, recorta sufijos de build y no sabe instalarlos (la fila de feature «Provider de proto» de «Por triar»).

## 3. Fix

- **Fichero(s)**: `src/providers/parsers.test.ts`
- **Cambio**: los fixtures de los dos tests pasan a salida real de proto 0.65 en vez del formato de flecha. `parses proto outdated output` usa `proto outdated` de este repo (bun y moon con update). `ignores invalid lines` pasa a `ignores up-to-date tools`, con filas de `proto outdated --config-mode global` sin update, incluidas java y python, que parten la versión en dos líneas; espera 0.
- **Decisiones**:
  - Los fixtures van en una plantilla normal con las barras escapadas (`\\code`), no en `String.raw`: Bun convierte los caracteres no ASCII de la plantilla en escapes `\u2502` y `String.raw` los deja literales, y el parser recibía `\u2502bun` — sin el dev-lead (no cambia nada que vea el usuario)

## 4. Verificación

Gate: `moon run :test` → 106/106

| # | Caso | Resultado |
| --- | --- | --- |
| 1 | reproducir el síntoma → ahora OK | ✅ antes: `bun test` → `104 pass · 2 fail` (`Expected length: 1 · Received length: 0`). Después: `bun test src/providers/parsers.test.ts` → `33 pass · 0 fail` |
| 2 | el test nuevo falla con el parser de flecha (`git show 9e4b25f^:src/providers/parsers.ts`) | ✅ `(fail) parseProtoOutput > parses proto outdated output` · `Expected length: 2 · Received length: 0` |
| 3 | mutación: quitar `current !== newest` del parser | ✅ `(fail) parseProtoOutput > ignores up-to-date tools` · `Received length: 3` |
| 4 | `moon run :lint :typecheck` | ✅ `Tasks: 2 completed` |

Revisión (sonnet, effort medium), 2026-12-17:

- Línea de «Decisiones» cortada; `commit` y «Esfuerzo real» vacíos — rechazado: la línea está completa, y `commit` y el tiempo real los escribe el cierre.
- El segundo test no ejerce las celdas partidas: java y python no tienen update, y `current !== newest` los descarta igual. Con update, la fila de continuación de java (`.0.1.1+4  .0.2.0+4  …`) sale como un tool `.0.1.1+4` — corregido el nombre del test (`ignores up-to-date tools`). El falso positivo es del parser y queda fuera de este patch: va a la fila de feature «Provider de proto» de `debt.md` al cerrar.

Validado: 2026-12-17 · «si el guion es pasar test eso lo puedes hacer tu, validado»

## 5. Tiempo (ligero)

- Estimación: 0,15 h + ~0,01 h del cierre (suite unitaria entera, ~40 s, medida el 2026-12-17)
- Inicio: 2026-12-17T10:36Z
- Esfuerzo real: 0,15 h — reloj de la sesión 0,34 h desde 2026-12-17T10:36Z, sin 11 min de espera al dev-lead (1 espera)
