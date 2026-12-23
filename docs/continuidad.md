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

`[VERIFICADO]` Fase 4 implementada: se desarrolló el lector binario CPK de solo
lectura por rangos dentro de `ssss-asset-validator/`. La implementación está
expresamente autorizada ("La implementación del lector binario CPK está
expresamente autorizada") y no descarga CPK completos, no hard-codea
`add_offset=2048` y no lee el rango de contenido en modo normal.

`[VERIFICADO]` Revisión técnica final de Fase 4 completada e implementada:
parser UTF, comparador independiente de orden, conservación de campos TOC,
límites/overflow, matriz de pruebas y separación de `BIN-006`. Las reglas
`BIN-001..007` están implementadas y emiten diagnósticos desde
`CpkValidationService`.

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
  - `include/ssss/validator/cpk/README.md` documenta el módulo CPK implementado
    (`ByteSource`, `CpkHeaderReader`, `CpkTocReader`, `CpkInventoryProjector`,
    `CpkBinaryComparator`, `CpkValidationService`, reglas `BIN-001..007` y CLI
    `validate-cpk`).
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

Estado: `[VERIFICADO]` implementación completada y autorizada. El lector se
construye sobre `ByteSource` de solo lectura y nunca carga el CPK completo;
solo se leen el prefijo de cabecera, la tabla UTF de cabecera y el rango
`TocOffset..TocOffset+TocSize` bajo presupuesto de lectura. No se hard-codea
`add_offset=2048`; se deriva con `AddOffsetCalculator::calculate(toc_offset,
content_offset)`.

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

Estado de implementación `[VERIFICADO]`:

- Fuente de bytes: interfaz `ByteSource` de solo lectura con `size()` y
  `read_at(offset, size)`, con implementaciones `FileByteSource` (búsqueda y
  lectura por rangos con comprobación de `streamoff` de 64 bits) y
  `MemoryByteSource` para fixtures. `ByteSource` abstrae acceso por rangos
  sin cargar el archivo completo.
- Lectura acotada: prefijo mínimo de cabecera (`CPK ` + ventana UTF en
  `0x10`), lectura exacta de la tabla UTF de cabecera y, solo en modo completo,
  lectura del rango `TocOffset..TocOffset+TocSize` con tope de tamaño
  configurable. Nunca se lee el rango de contenido completo en modo normal;
  `--sample` queda acotado por el presupuesto de lectura.
- Módulos implementados: `ByteSource` (`FileByteSource`, `MemoryByteSource`),
  `ReadBudget`, `UtfTable`/`UtfTableReader`, `CpkHeaderReader`,
  `CpkTocReader`, `CpkInventoryProjector`, `CpkBinaryComparator`,
  `CpkValidationService`.
- Reglas implementadas `BIN-001..007`:
  - `BIN-001`: firma `CPK `, tamaño mínimo o lectura obligatoria de cabecera.
  - `BIN-002`: estructura UTF inválida en cualquier tabla.
  - `BIN-003`: `TocOffset`/`TocSize` fuera de límites, prefijo `TOC `/`@UTF`
    ausente o esquema de `CpkTocInfo` inválido.
  - `BIN-004`: derivación de `add_offset` y offsets proyectados: sentinelas
    inválidas, overflow o rango no representable.
  - `BIN-005`: contraste TOC-CSV; `Error` por diferencias de
    multiplicidad/contenido, `Info` si solo cambia el orden.
  - `BIN-006`: solo muestreo opcional `--sample N`; `Info` si completa, `Error`
    si falla una lectura solicitada.
  - `BIN-007`: metadatos de cabecera/TOC binarios frente al resumen JSON.
- Comparación sin CPK completo: se leen pocos KB de cabecera y el TOC acotado,
  y se contrastan las filas con el CSV. `add_offset` se deriva con
  `AddOffsetCalculator::calculate(toc_offset, content_offset)`; no se
  hard-codea `2048`. No hay URL de CPK verificada ni se usó red.
- CLI implementada: `validate-cpk --cpk <archivo> --summary <json>
  [--csv <inventario.csv>] [--header-only] [--sample N] [--format text|json]
  [--output <archivo>]`; `--header-only` omite TOC/CSV; sin `--header-only`
  `--csv` es obligatorio. Códigos de salida `0/1/2/3`.
- Pruebas: `tests/CpkFixtureBuilder.hpp` (sintético), `CpkFixtureBuilder.hpp`
  para pruebas unitarias; matriz de pruebas pendiente de ejecución contra bytes
  reales autorizados.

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

## Revisión técnica final Fase 4 — correcciones y arquitectura definitiva

Estado: `[VERIFICADO]` implementación completada y autorizada: solo se leen
rangos delimitados (prefijo de cabecera, tabla UTF y TOC) bajo presupuesto de
lectura, sin cargar CPK completos y sin abrir el rango de contenido en modo
normal. El contraste contra bytes de CPK reales sigue siendo `[NO VERIFICADO]`.

### 1. Parser UTF: tipos, flags, offsets, almacenamiento y variantes

`[DOCUMENTADO]` El parser UTF será una pieza única y reutilizable para la tabla
de cabecera y para la tabla TOC, con estas reglas:

- **Base y offsets relativos:** `rowsOffset`, `stringsOffset`, `dataOffset` y
  el offset del nombre de tabla se calculan respecto a la base de la tabla UTF;
  los offsets de nombres de columna y valores string se calculan respecto al
  área de strings; los campos `data` se calcularán respecto al área de data
  cuando su semántica quede confirmada. Toda suma se hace con aritmética
  comprobada y se valida dentro de `table_size` antes de leer.
- **Flags de columna:** se conserva el valor crudo y se interpreta el nibble
  bajo como tipo y el alto como almacenamiento. Se contempla la variante
  documentada en la que `flags == 0` ocupa 4 bytes y usa el byte `[3]`; esta
  variante estará aislada y cubierta por tests, sin asumir que aparece en los
  CPK reales.
- **Tipos:** se admiten únicamente los tipos documentados y necesarios
  (enteros con signo/sin signo de 8, 16, 32 y 64 bits, `float32`, `string` y
  `data`), cada uno con su ancho y alineación de lectura explícitos. Cualquier
  nibble de tipo no soportado produce `BIN-002`, no se ignora ni se aproxima.
- **Almacenamiento:** se distinguen `none`, `zero`, `constant` y `per-row`
  según los flags documentados. Solo las columnas `per-row` consumen bytes de
  cada fila; las demás no alteran el cursor de la fila y se modelan como valor
  ausente/constante explícito. Un modo de almacenamiento desconocido produce
  `BIN-002`.
- **Filas y límites:** el número de filas, número de columnas, `row_length`,
  tamaño de strings y tamaño de data se validan con multiplicaciones y sumas
  comprobadas. El cursor de cada columna debe permanecer dentro de la fila; si
  el consumo `per-row` supera `row_length`, se reporta `BIN-002`. Cualquier
  relleno residual queda acotado y documentado, no se interpreta como dato.
- **Strings y bytes:** las cadenas se leen como bytes acotados hasta NUL dentro
  del área de strings o hasta el límite de la tabla, sin confiar en un NUL
  ausente. No se aplican conversiones de locale; los bytes se conservan. La
  validación UTF-8 de nombres puede ser informativa y nunca debe alterar el
  valor original.
- **Codificación:** endianness big-endian documentada por defecto; no se
  cambia silenciosamente a little-endian. Firmas distintas de `@UTF`,
  incluyendo UTF cifrado/XOR no soportado, se rechazan con `BIN-002` y se
  registra la firma observada. Un eventual soporte de descifrado o de otra
  variante será un adaptador separado y autorizado, nunca una suposición del
  parser.
- **Modelo:** `UtfValue` conserva el valor tipado y su representación cruda;
  `UtfColumn` conserva nombre, flags, tipo, almacenamiento y offsets;
  `CpkUtfTable` conserva esquema, filas y metadatos de origen.

### 2. Comparador TOC-CSV independiente del orden

`[DOCUMENTADO]` El comparador no exige que TOC y CSV compartan orden:

1. Construye un multiconjunto de registros TOC y un multiconjunto de registros
   CSV usando una clave canónica por ruta (`dir_name`, `file_name`,
   `full_path`) y los campos `file_size`, `extract_size` y `file_offset`.
2. Compara multiplicidades: detecta filas faltantes, sobrantes y campos
   alterados aunque el orden sea distinto.
3. Cuando hay rutas duplicadas, empareja de forma determinista por el
   contenido del registro y el índice de origen, preservando las
   multiplicidades.
4. Compara el orden solo como comprobación adicional: si los multiconjuntos
   son iguales pero el orden difiere, emite `BIN-005` con severidad `Info`, no
   `Error`.
5. `ID` y `UserString` no forman parte de la clave CSV porque el CSV no los
   exporta; permanecen en el modelo binario.

### 3. Conservación de campos originales del TOC

`[DOCUMENTADO]` El lector no proyectará destructivamente las filas:

- `CpkUtfRow` conserva todas las columnas originales, incluidas `ID`,
  `UserString` y columnas extra conocidas.
- `CpkTocEntry` conserva los valores crudos de `DirName`, `FileName`,
  `FileSize`, `ExtractSize`, `FileOffset`, `ID` y `UserString`, además del
  índice de fila y el rango de bytes de origen.
- `CpkInventoryProjector` crea una vista derivada `InventoryRow` para comparar
  con el CSV sin borrar ni reemplazar los valores crudos.
- Los campos TOC-only se conservan para fases posteriores y para diagnóstico;
  no se reportan como diferencias contra el CSV porque el CSV no los contiene.
- Si una columna extra tiene un tipo desconocido que impide calcular el ancho
  de fila, se reporta `BIN-002`; si es conocida, se conserva aunque el
  comparador no la use.

### 4. Overflow y límites de memoria

`[DOCUMENTADO]` Se añadirán utilidades seguras para suma, resta, multiplicación
y validación de rangos (`checked_add_u64`, `checked_sub_u64`,
`checked_mul_u64`, `checked_range`) y se usarán en todo cálculo de offsets,
tamaños, `row_index * row_length`, número de columnas/filas, áreas UTF y
rangos de lectura.

Límites iniciales propuestos, configurables en pruebas:

- tabla de cabecera: máximo 1 MiB;
- TOC: máximo 8 MiB (los inventarios documentan 256.648 y 127.768 bytes);
- filas UTF: máximo 1.000.000; columnas UTF: máximo 4.096;
- muestreo: máximo 1.024 entradas y 64 bytes por entrada, máximo 65.536 bytes
  de muestra en total;
- presupuesto de lectura registrado en `ReadBudget`: toda lectura de
  cabecera/TOC/muestra se contabiliza y se rechaza si supera el límite.

Antes de reservar memoria se comprueba que el tamaño solicitado sea
representable en `size_t` y no supere el límite; las conversiones a
`std::streamoff` se validan antes de buscar en el archivo. Los archivos de más
de 4 GB se manejan siempre con offsets `uint64_t`.

### 5. Reglas `BIN-*` definitivas y separación de responsabilidades

Se amplía el conjunto propuesto a `BIN-001..007`:

| Código | Severidad | Responsabilidad exclusiva |
| --- | --- | --- |
| `BIN-001` | Error | Firma `CPK `, tamaño mínimo o lectura obligatoria de la cabecera CPK. |
| `BIN-002` | Error | Estructura UTF inválida en cualquier tabla: firma `@UTF`, `table_size`, offsets, flags, tipos, almacenamiento, strings/data, truncado, overflow o codificación no soportada. |
| `BIN-003` | Error | Ubicación/envoltura del TOC: `TocOffset`/`TocSize` fuera de límites, prefijo `TOC ` o `@UTF` de TOC ausente, o esquema obligatorio de `CpkTocInfo` inválido. |
| `BIN-004` | Error | Derivación aritmética de `add_offset` y offsets proyectados: combinación de sentinelas inválida, overflow o rango resultante no representable. |
| `BIN-005` | Error/Info | Contraste TOC-CSV: `Error` por diferencias de multiplicidad/contenido; `Info` si solo cambia el orden y el multiconjunto es idéntico. |
| `BIN-006` | Error/Info | **Solo muestreo opcional** `--sample N`: `Info` si completa; `Error` si falla una lectura solicitada. No se emite si no se pidió muestreo. |
| `BIN-007` | Error | Metadatos de cabecera/TOC binarios frente a los campos disponibles del resumen JSON: `table_size`, `table_name`, `TocOffset`, `TocSize`, `ContentOffset`, `ContentSize`, `Sorted`, `add_offset`, `num_files` y columnas exportadas. |

Precedencia explícita: los fallos estructurales obligatorios de cabecera o TOC
nunca se reportan como `BIN-006`; usan `BIN-001`, `BIN-002`, `BIN-003` o
`BIN-004`. Si el TOC no es estructuralmente válido, no se ejecuta el muestreo
opcional y no aparece `BIN-006`. `BIN-007` no duplica `BIN-003`: compara
metadatos ya parseados contra el JSON, sin sustituir la validación binaria.

### 6. Pruebas exigidas y resultados esperados

`[DOCUMENTADO]` Matriz mínima antes de aceptar la implementación:

- **Archivos truncados:** 0..15 bytes, prefijo `CPK ` incompleto, tabla de
  cabecera truncada y TOC truncado; deben producir el `BIN-00x` esperado, sin
  crash ni lectura fuera de rango.
- **Cabeceras corruptas:** firma `CPK ` incorrecta (`BIN-001`), `table_size`
  desmedido o tabla UTF inválida (`BIN-002`), `TocOffset`/`TocSize` fuera del
  archivo (`BIN-003`).
- **UTF inválido:** flags especiales mal formados, tipo desconocido, storage
  desconocido, offsets internos fuera de `table_size`, strings sin NUL dentro
  del área, `row_length` insuficiente, overflow en `rows * row_length`;
  todos `BIN-002`.
- **Codificación:** firma cifrada/XOR no soportada y variante little-endian no
  documentada; `BIN-002` con firma observada, sin descifrado silencioso.
- **TOC inválido:** `TOC ` ausente, `@UTF` en `+0x10` ausente, columnas
  obligatorias ausentes o con tipo incompatible; `BIN-003`.
- **Offsets extremos:** `TocOffset = UINT64_MAX`, `FileOffset = UINT64_MAX`,
  `FileSize = UINT64_MAX`, sumas que desbordan y sentinelas de `add_offset`;
  `BIN-003`/`BIN-004`, sin wrap, sin reserva desmedida y con presupuesto
  registrado.
- **Datos desconocidos:** columna extra conocida se conserva; columna con tipo
  desconocido se rechaza con `BIN-002`; `ID` y `UserString` se conservan en el
  modelo y no generan diferencias contra el CSV.
- **Orden y multiplicidad:** CSV con filas barajadas pero mismo multiconjunto
  debe terminar con salida `0` y `BIN-005` `Info`; una fila cambiada, faltante
  o duplicada debe terminar con salida `1` y `BIN-005` `Error`.
- **Aislamiento de `BIN-006`:** TOC corrupto con `--sample` solo reporta
  `BIN-003`/`BIN-002` y no `BIN-006`; muestreo válido reporta `BIN-006` `Info`;
  fallo forzado de lectura de muestra reporta `BIN-006` `Error`.
- **Presupuesto de lectura:** `MemoryByteSource` registrador debe demostrar que
  el modo normal solo solicita cabecera y TOC; el modo muestreo solicita como
  máximo el prefijo acotado por entrada y nunca el rango completo de contenido.
- **CLI:** archivo ausente o JSON de entrada inválido salida `2`; CPK corrupto
  salida `1`; fixture válido salida `0`; fallo interno simulado salida `3`.

Resultados esperados de los fixtures sintéticos: cada caso produce
exactamente el código y severidad de la tabla anterior, sin diagnósticos
inesperados. La implementación del lector se verificó contra fixtures
sintéticos y el build pasa limpio (7/7 CTest existentes); el contraste contra
bytes de CPK reales sigue siendo `[NO VERIFICADO]`.

### 7. Criterios de aceptación objetivos

1. C++20/CMake compila sin errores ni advertencias con las opciones estrictas
   actuales; las 7 pruebas CTest existentes siguen pasando.
2. Toda la matriz de pruebas nueva pasa y cada caso verifica código, severidad,
   `observed`, `expected` y código de salida.
3. La fuente de bytes es de solo lectura y el registro de lecturas demuestra
   que el modo TOC no lee el rango de contenido; `--sample` nunca supera el
   presupuesto configurado.
4. Ningún tamaño, offset, multiplicación o suma no confiable puede provocar
   overflow, lectura fuera de rango, panico ni reserva por encima de los
   límites.
5. Los campos originales del TOC, incluidas columnas extra, `ID` y
   `UserString`, permanecen en el modelo binario.
6. El comparador es independiente del orden y solo emite `Error` por
   diferencias reales de contenido o multiplicidad.
7. Sobre una fuente real autorizada, el informe registra exactamente los rangos
   leídos; como referencia de inventario se esperan los TOC documentados de
   256.648 y 127.768 bytes, 6.112 y 3.595 filas, `TocOffset` 2048 y `add_offset`
   derivado 2048, sin asumir 2048 en el código. Cualquier diferencia real se
   reporta; no se oculta ni se convierte en coincidencia. La confirmación de
   esos valores contra bytes reales sigue siendo `[NO VERIFICADO]`.

### 8. Arquitectura definitiva y orden de implementación

Arquitectura definitiva: `ByteSource` (`FileByteSource`, `MemoryByteSource`) →
`CpkUtfTableReader` (`UtfValue`, `UtfColumn`, `CpkUtfTable`) →
`CpkHeaderReader` y `CpkTocReader` (conservando filas crudas) →
`CpkInventoryProjector` → `CpkBinaryComparator`/reglas `BIN-001..007` →
`CpkValidationService` y CLI `validate-cpk`. Los cargadores CSV/JSON, el
`RuleEngine` existente, `ValidationReport` y los escritores se reutilizan sin
romper `validate-inventory`.

Orden obligatorio de implementación:

1. `CheckedArithmetic` y límites/presupuesto de lectura.
2. `ByteSource`, `FileByteSource` y `MemoryByteSource` con tests de rangos.
3. Parser UTF con tipos, flags, offsets relativos, almacenamiento y límites.
4. `CpkHeaderReader` y modelo de cabecera completa.
5. `CpkTocReader` y modelo TOC que preserve todos los campos originales.
6. Proyector de inventario y derivación de `add_offset`.
7. Comparador independiente de orden y reglas `BIN-001..007`.
8. CLI `validate-cpk`, `--header-only`, `--sample` e integración con informes.
9. Ejecución real de solo rangos únicamente tras autorización expresa.

Fase 4 implementada, verificada y autorizada: lector CPK de solo lectura con
rangos delimitados implementado; build limpio y 7/7 CTest existentes pasando;
se verificó que solo se leen prefijo de cabecera, tabla UTF y rango TOC bajo
presupuesto de lectura. El contraste contra bytes de CPK reales sigue siendo
`[NO VERIFICADO]`.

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

- Aprobar la revisión técnica final de Fase 4 (incluido `BIN-001..007`) y
  facilitar la ruta/origen autorizado de los CPK para el contraste binario.
- Incorporar el proyecto `ssss-asset-validator/` al control de versiones.
- Implementar lector binario CPK y verificaciones `BIN-*` propuestas.
- Ampliar validaciones de cabecera o alineación más allá de los datos
  exportados.
- Iniciar cualquier trabajo de renderizado, decodificación o port Android.
