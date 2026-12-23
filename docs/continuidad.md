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

`[VERIFICADO]` Fase 4 (planificación, sin implementar): se revisó el workspace,
`ssss-asset-validator` y su documentación, y se diseñó el lector binario CPK de
solo lectura por rangos. No se abrieron CPK, no se ejecutaron pruebas nuevas y
no se modificó código. El detalle está en la sección «Planificación Fase 4».

## Archivos modificados

- `docs/continuidad.md`: creado en la sincronización previa y actualizado en
  esta planificación. Es el único archivo incluido en este commit.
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

## Planificación Fase 4 — lector binario CPK de solo lectura por rangos

Estado: `[DOCUMENTADO]` planificación completada; implementación pendiente de
autorización expresa. No se programó el lector, no se abrieron CPK y no se
descargaron bytes de CPK.

Revisión del estado `[VERIFICADO]`:

- `ssss-asset-validator/` y `diagnostico.txt` siguen sin trackear.
  `docs/continuidad.md` es el único archivo versionado en esta sincronización.
- El validador actual implementa CSV/JSON, `AddOffsetCalculator`,
  `CheckedArithmetic`, `PathIndex`, `OffsetIndex`, `LayoutAnalyzer`,
  `RuleEngine`, `ValidationReport`, escritores TXT/JSON y CLI
  `validate-inventory`.
- `include/ssss/validator/cpk/` contiene solo `README.md`; no existe lector
  binario, `ByteSource` ni comando `validate-cpk`.
- `cpk_inventory.js` y `docs/formats/cpk.md` de referencia describen el layout
  UTF/TOC y el cálculo de `add_offset`; no se verificó el layout contra bytes
  reales en esta fase.
- Las 7 pruebas CTest y los resultados reales de Fase 3 documentados arriba no
  se volvieron a ejecutar en esta planificación.

Propuesta `[DOCUMENTADO]`:

- Fuente de bytes: interfaz `ByteSource` de solo lectura con `size()` y
  `read_at(offset, size)`, implementaciones `FileByteSource` (búsqueda y
  lectura por rangos con comprobación de `streamoff` de 64 bits) y
  `MemoryByteSource` para fixtures. `ByteSource` abstrae cualquier acceso
  futuro por `pread`/SAF/HTTP Range sin cargar el archivo completo.
- Lectura acotada: prefijo mínimo de cabecera (`CPK ` + ventana UTF en
  `0x10`), lectura exacta de la tabla UTF de cabecera y, solo en modo completo,
  lectura del rango `TocOffset..TocOffset+TocSize` con tope de tamaño
  configurable. Nunca se lee el rango de contenido completo.
- Módulos nuevos: `CpkHeaderReader` (firma y cabecera UTF `CpkHeader`),
  `CpkUtfTableReader` (tabla UTF de solo lectura, offsets/límites/tipos y
  endianness big-endian documentados), `CpkTocReader` (prefijo `TOC `, UTF en
  `0x10`, filas `CpkTocInfo`), `CpkInventoryProjector` (normalización de
  sentinelas y `file_offset = FileOffset + AddOffsetCalculator`),
  `CpkBinaryComparator` y servicio `CpkValidationService`.
- Reglas propuestas `BIN-001..006` (severidad Error salvo indicación):
  - `BIN-001`: firma `CPK `, tamaño mínimo o cabecera UTF ilegible.
  - `BIN-002`: estructura UTF inválida (offsets, `table_size`, columnas, tipos,
    almacenamiento, truncado u overflow).
  - `BIN-003`: `TocOffset`/`TocSize` o firma `TOC `/`@UTF` de la tabla TOC
    inválidos o fuera de límites.
  - `BIN-004`: `add_offset` recomputado desde la cabecera binaria no explica
    `file_offset` de las filas o produce overflow.
  - `BIN-005`: el inventario TOC binario no coincide con el CSV cargado
    (cantidad, orden/entradas faltantes o sobrantes, ruta, tamaño o offset).
  - `BIN-006`: fallo o resumen del muestreo opcional de lectura por rangos
    (`--sample N`); un fallo de lectura es Error y un muestreo correcto puede
    ser Info.
- Comparación sin CPK completo: abrir una copia local autorizada en solo
  lectura, leer pocos KB para la cabecera, leer el TOC acotado (los resúmenes
  documentan 256.648 y 127.768 bytes) y contrastar sus filas con el CSV. Para
  un origen remoto solo se admitiría `HTTP Range` con `206 Partial Content`,
  `Content-Range` verificado y aborto si el servidor intenta devolver el
  archivo completo; no hay URL de CPK verificada ni se usó red en esta fase.
- CLI futura propuesta: `validate-cpk --cpk <archivo> --summary <json>
  [--csv <inventario.csv>] [--header-only] [--sample N] [--format text|json]
  [--output <archivo>]`; `--header-only` omite TOC/CSV; sin `--header-only`
  `--csv` es obligatorio. Se conservarán los códigos de salida `0/1/2/3` y los
  escritores de informe existentes. No se implementó el comando.
- Pruebas futuras: `MemoryByteSource` sintético con CPK/UTF/TOC mínimos,
  ramas de `add_offset`, overflow/truncado/límites, tipos no soportados,
  comparador CSV-TOC, muestreo y CLI; complementar con una ejecución real
  autorizada de rangos sin descargar ni extraer los CPK.

Datos y evidencia necesarios `[NO VERIFICADO]`:

- Copia local legítima de `resource.cpk` y `localize.cpk` o un origen con
  `HTTP Range` autorizado; no se dispone de ruta local verificada.
- Confirmación byte a byte del layout de cabecera/TOC, semántica exacta de
  `TocSize`, flags de almacenamiento reales, sentinelas, encriptación/compresión
  y campos `Align`/`Sorted`; solo podrá resolverse leyendo rangos concretos con
  autorización.
- Decisión sobre alcance de muestreo y si se acepta soporte XOR de UTF o se
  reporta como no soportado.

Riesgos y mitigaciones `[HIPÓTESIS]`/`[DOCUMENTADO]`:

- Offsets/tamaños maliciosos: usar `checked_add_u64`, validar `offset + size <=
  source_size`, imponer topes de bytes y de filas/columnas, y no asignar según
  cabeceras sin cotas.
- Diferencias de formato: UTF tiene casos especiales (flags de columna,
  sentinelas, tipos); el parser debe rechazar lo desconocido sin adivinar y
  contrastarse con fixtures y, cuando se autorice, con bytes reales.
- Riesgo de descargar un CPK completo: el cliente HTTP debe exigir `206` y
  abortar ante `200`; la implementación local no debe leer content ranges en
  modo TOC.
- Portabilidad Android futura: `std::ifstream` con `streamoff` de 64 bits ahora
  y adaptador `pread`/SAF después; no se introduce una dependencia externa en
  esta fase.

Decisiones pendientes de autorización específicas de Fase 4:

- Aprobar o corregir la arquitectura, reglas `BIN-001..006`, CLI y criterios de
  aceptación anteriores.
- Facilitar una ruta local autorizada de los CPK o autorizar explícitamente un
  origen `HTTP Range`; sin ello no se puede ejecutar el contraste binario real.
- Autorizar la implementación del lector y de las pruebas sintéticas, y decidir
  si `ssss-asset-validator/` se versiona en el mismo cambio o en uno separado.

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

- Aprobar la planificación Fase 4 descrita arriba y facilitar la ruta/origen
  autorizado de los CPK para el contraste binario.
- Incorporar el proyecto `ssss-asset-validator/` al control de versiones.
- Implementar lector binario CPK y verificaciones `BIN-*` propuestas.
- Ampliar validaciones de cabecera o alineación más allá de los datos
  exportados.
- Iniciar cualquier trabajo de renderizado, decodificación o port Android.
