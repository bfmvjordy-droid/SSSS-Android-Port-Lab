# Continuidad — SSSS Android Port

Actualizado: 2026-12-23

Este documento conserva el contexto técnico del proyecto para retomar el
trabajo sin repetir investigaciones. Las etiquetas usadas son:

- `[VERIFICADO]`: comprobado en el código, los datos o una ejecución real.
- `[DOCUMENTADO]`: definido en documentación o especificaciones internas.
- `[HIPÓTESIS]`: interpretación o propuesta pendiente de demostración.
- `[NO VERIFICADO]`: no comprobado con los binarios o assets reales.

## Objetivo global

Investigar `SSSS-decomp` como referencia para un futuro port nativo Android de
*Saint Seiya: Soldiers' Soul*, sin emulación ni compatibilidad Windows, y
desarrollar módulos independientes y verificables.

Repositorio de referencia de solo lectura:
`https://github.com/bfmvjordy-droid/SSSS-decomp`, commit
`ded2dcefb91e79cc6f098585e200d4d04b24829e`.

Restricciones permanentes:

- No modificar `SSSS-decomp`.
- No descargar los CPK completos sin autorización.
- No instalar dependencias ni realizar tareas adicionales sin autorización.
- Mantener las etiquetas de verificación en la documentación técnica.
- No incluir tokens, credenciales, código comercial ni datos protegidos del
  juego.

## Último avance

`[VERIFICADO]` Fase 3 completada: se implementó y probó el proyecto
independiente `ssss-asset-validator` (C++20/CMake) dentro del workspace, sin
modificar `SSSS-decomp` ni los archivos versionados existentes. El proyecto
incluye biblioteca estática, CLI `validate-inventory`, reglas `CSV-001..006`,
`PATH-001..006`, `SIZE-001..004`, `OFF-001..009`, `HDR-001..005` y
`SUM-001..008`, informes TXT/JSON, pruebas unitarias/integración y fixtures
sintéticos.

`[VERIFICADO]` Esta sincronización crea `docs/continuidad.md` como archivo de
continuidad versionado. El código de `ssss-asset-validator/` permanece sin
versionar en el workspace a la espera de autorización expresa.

## Archivos modificados

- `docs/continuidad.md`: creado/actualizado en esta tarea de sincronización.
- `ssss-asset-validator/`: proyecto nuevo sin trackear en git, con:
  - `CMakeLists.txt`, `README.md`, `.gitignore`.
  - `docs/RULES.md`, `docs/ARCHITECTURE.md`.
  - `include/ssss/validator/{model,csv,json,analysis,rules,report,cli,cpk}/`.
  - `src/{csv,json,analysis,rules,report,cli}/`.
  - `tests/unit/`, `tests/integration/`, `tests/fixtures/synthetic/` y
    `tests/TestHarness.hpp`.
  - `include/ssss/validator/cpk/README.md` es solo marcador de fase futura; no
    contiene lector binario CPK.
- `diagnostico.txt`: archivo sin trackear preexistente; no modificado ni
  incluido en commits.

No se modificaron archivos versionados del proyecto ni archivos de
`SSSS-decomp`.

## Investigaciones nuevas

No se realizaron investigaciones nuevas en esta tarea de sincronización. Se
conserva el contexto de las fases anteriores:

- `[VERIFICADO]` Inventarios reales analizados: `resource.cpk` (6.112 filas)
  y `localize.cpk` (3.595 filas); CSV UTF-8 sin BOM, sólo LF, 6 campos y
  `full_path == dir_name + "/" + file_name`. Los CSV omiten `ID` y
  `UserString`.
- `[VERIFICADO]` Los totales `stored_bytes`/`extract_bytes` coinciden con las
  sumas de los CSV, y `_result.json` coincide en nombre, `ok`, `files` y
  `bytes`.
- `[VERIFICADO]` `add_offset` no es un campo directo de cabecera: se deriva con
  la fórmula documentada `min(TocOffset, ContentOffset)` con centinelas de
  signo; no debe asumirse `2048`.
- `[VERIFICADO]` Ambos CPK tienen `ContentOffset + ContentSize >
  source_bytes`: exceso nominal de 1904 bytes en `resource` y 800 en
  `localize`, aunque el último archivo termina exactamente en `source_bytes`.
- `[VERIFICADO]` `localize` tiene 1 decremento de `file_offset` en el orden de
  filas del CSV; `Sorted="1"` no implica orden estricto por ruta u offset.
- `[VERIFICADO]` Hay huecos entre archivos: `resource` 6098 huecos (total
  6240358, máximo 2046); `localize` 3554 huecos (total 3769974, máximo 2046).
- `[NO VERIFICADO]` La causa binaria del exceso nominal de cabecera, la
  extracción real de assets y el significado exacto de `Sorted`/`Align` a nivel
  de bytes.

## Pruebas realizadas y resultados

`[VERIFICADO]` Pruebas de la Fase 3 ejecutadas en `/tmp/ssss-validator-build`
con CMake 3.28.3 y g++ 13.3.0:

```bash
cmake -S ssss-asset-validator -B /tmp/ssss-validator-build \
  -DSSSS_VALIDATOR_BUILD_TESTS=ON -DCMAKE_BUILD_TYPE=Debug
cmake --build /tmp/ssss-validator-build --clean-first -j2
ctest --test-dir /tmp/ssss-validator-build --output-on-failure
```

- Compilación completa sin errores ni advertencias.
- `ctest`: `100% tests passed, 0 tests failed out of 7` (`test_csv`,
  `test_json`, `test_inventory_loader`, `test_summary_loader`, `test_analysis`,
  `test_rules`, `test_cli`).
- Validación real de inventarios (solo CSV/JSON, sin CPK completos):
  - `resource.cpk`: salida `0`; 0 errores, 1 advertencia `HDR-001`
    (`excess=1904`), información `SIZE-003` y `OFF-008`.
  - `localize.cpk`: salida `0`; 0 errores, 1 advertencia `HDR-001`
    (`excess=800`), información `SIZE-003`, `OFF-008` y `OFF-009`.
  - `resource.cpk` con `--strict-header-bounds --format json`: salida `1` y
    `HDR-001` como error.
- No aparecieron errores `PATH`, `SIZE-001/002/004`, `OFF-001..007`,
  `HDR-002..005` ni `SUM` en los inventarios reales; todos los totales,
  conteos, `_result` y `add_offset` coincidieron.

Pruebas de esta tarea de sincronización: no se ejecutaron compilaciones ni
pruebas nuevas; solo se actualizó el documento de continuidad y se verificó su
sincronización con git.

## Problemas encontrados

- `[VERIFICADO]` `HDR-001` es una condición real de los dos inventarios:
  `ContentOffset + ContentSize` supera `source_bytes` en 1904/800 bytes. Se
  implementó como advertencia configurable, no como error por defecto.
- `[VERIFICADO]` `OFF-009` detecta un decremento de orden de offsets en
  `localize`; se reporta como información salvo `--row-order-as-warning`.
- `[VERIFICADO]` Limitaciones conocidas del validador:
  - No lee bytes de CPK, no extrae assets y no verifica rangos reales byte a
    byte.
  - `ID` y `UserString` no están en el CSV y no se validan.
  - `_result.json` es opcional; sin `--result` no se ejecutan `SUM-003` ni
    `SUM-007`.
  - `header.columns` solo se valida como lista no vacía; `toc.columns` se
    compara con las 7 columnas documentadas.
  - El parser JSON no valida UTF-8 byte a byte.
  - `OFF-003` detecta solapamientos contra la cobertura activa; no enumera
    todos los pares posibles en grupos con múltiples solapamientos.
- `[NO VERIFICADO]` Causa binaria del exceso nominal de cabecera y cualquier
  comportamiento de extracción real desde los CPK.

## Estado actual

- `[VERIFICADO]` `ssss-asset-validator` compila y pasa 7/7 pruebas CTest.
- `[VERIFICADO]` La CLI distingue códigos de salida `0` (válido), `1` (errores
  de validación), `2` (uso/IO/parseo) y `3` (error interno).
- `[VERIFICADO]` `ssss-asset-validator/` y `diagnostico.txt` siguen sin
  trackear; esta sincronización solo versiona `docs/continuidad.md`.
- `[NO VERIFICADO]` Lector binario CPK, extracción real, muestreo de bytes y
  decodificadores EMB/EMO/EMG/EMM/EMA no implementados por estar fuera de
  alcance de la autorización vigente.

## Siguiente paso recomendado

Esperar autorización expresa antes de:

1. Versionar `ssss-asset-validator/` y sus pruebas en el repositorio.
2. Implementar un lector binario CPK de solo lectura por rangos y contrastar
   los inventarios contra el TOC crudo.
3. Abordar la validación byte a byte de extracción o decodificadores en una
   fase separada.

## Decisiones pendientes de autorización

- Incorporar el proyecto `ssss-asset-validator/` al control de versiones.
- Implementar lector binario CPK y verificaciones `BIN-*` propuestas.
- Ampliar validaciones de cabecera o alineación más allá de los datos
  exportados.
- Iniciar cualquier trabajo de renderizado, decodificación o port Android.
