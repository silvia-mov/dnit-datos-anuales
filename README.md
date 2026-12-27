# Datos anuales de comercio exterior de Paraguay (DNIT)

[![DOI](https://zenodo.org/badge/github/1462827156.svg)](https://doi.org/10.5281/zenodo.24783054)

Un Excel por año (2004–2026) y por operación (exportación e importación), armado con los datos abiertos
"Nivel Item" de la Dirección Nacional de Ingresos Tributarios (DNIT, https://datosabiertos.aduana.gov.py).

Cada archivo tiene: **Datos** (Calibri 10), **Columnas** (qué es cada columna y su nombre original en la DNIT),
**Descripciones** (texto de cada posición), **Regímenes** (qué es cada código y si se cuenta) y **Notas**.

**Columnas limpias (desde el 26/12/2026)**, iguales en todos los años y fáciles de usar en Excel, R, Stata o Python:

- Nombres sin espacios ni barras: `ANIO`, `MEDIO_TRANSPORTE`, `FOB_USD`, `IMPONIBLE_GS`, `DERECHO_GS`, etc. Las que terminan
  en `_USD` están en dólares y las que terminan en `_GS`, en guaraníes.
- **País con una sola forma**: la DNIT escribió algunos países de dos maneras (por ejemplo «COLOMBIA» y «CO - COLOMBIA»;
  en 2019, más de 100 países). Ahora hay dos columnas por país: código de 2 letras (`COD_PAIS_ORIGEN`,
  `COD_PAIS_PROC_DESTINO`) y nombre (`PAIS_ORIGEN`, `PAIS_PROC_DESTINO`). El código «NA» es **Namibia**: al leer los
  archivos con R, Python o Stata, tomarlo como texto y no como dato vacío.
- `NCM_8`: código NCM a 8 dígitos (por ejemplo 0201.30.00), al lado de la posición completa de la DNIT.
- Textos sin espacios sobrantes y año como número. **Ningún valor cambió**: las filas y los totales son los mismos.

- Los meses se juntaron por año: se suman los ítems que coinciden en todos los campos de la DNIT, salvo los
  que cambian en cada despacho (número, fechas, mes, ítem, cotización, canal, mercadería y marca).
- No se filtró ningún régimen.
- **SE_CUENTA**: para sumar el comercio sin contar dos veces, filtrar SE_CUENTA = SI (solo regímenes
  definitivos). La mercadería que pasa por zona franca figura al entrar (NO) y al salir al país (SI).
- **MOTIVO_ARANCEL** (importaciones): con acuerdo, pagó arancel, AEC 0%, o la lista de Paraguay notificada al
  MERCOSUR que explica el arancel cero (Bienes de Capital, Informática y Telecomunicaciones, Lista Nacional de
  Excepciones, Materias Primas); si no, otra ley o régimen nacional.
  "Con acuerdo, pero AEC 0%" = declaró un acuerdo para un producto que ya tiene arancel 0 para todos (el acuerdo
  no le da ventaja). El AEC es el de la versión de la NCM vigente cada año (63 versiones de SAREM, 2002–2026, en
  [nomenclaturas-y-correlaciones-del-mercosur](https://github.com/silvia-mov/nomenclaturas-y-correlaciones-del-mercosur)).
- **Noviembre de 2022** (importaciones): la DNIT publicó el arancel (DERECHO) en 0 en todos los ítems de ese mes y el monto quedó
  sumado en OTROS. Esas dos columnas están como las publicó la DNIT. La columna ARANCEL_NOV_2022_ESTIMADO_GS del archivo de
  2022 es una estimación propia de lo que falta: arancel del año = DERECHO + ARANCEL_NOV_2022_ESTIMADO_GS. MOTIVO_ARANCEL ya la
  tiene en cuenta. Código: `python/arancel_nov_2022.py`, en el repositorio que se indica abajo.
- **REGIMEN_TRIBUTARIO** (importaciones): según el IVA pagado sobre la base imponible: sin IVA, IVA 5%, IVA 10%,
  Turismo de Compras (IVA ≈ 1,25%) u otro IVA reducido.
- **MOTIVO_ARANCEL y REGIMEN_TRIBUTARIO** se clasifican ítem por ítem antes de sumar, así ninguna fila mezcla casos distintos. Las dos columnas
  son cálculo propio, no vienen de la DNIT.
- **ALERTA_PESO**: avisa cuando el valor por kilo se aleja 50 veces o más de lo habitual para ese código NCM en el
  año (posible error en los kilos), o cuando no hay kilos.
- **2004–2010**: comparados con el Banco Central del Paraguay (series por partida y país, sin electricidad,
  SE_CUENTA = SI), las importaciones coinciden (98–101%) y las exportaciones quedan algo por debajo (85–97%;
  el porcentaje de cada año está en la hoja Notas). Antes de 2004 los datos abiertos de la DNIT están incompletos
  (exportaciones desde julio de 2002, importaciones con meses faltantes o con valores imposibles) y no se publican.
- Valores en dólares (`_USD`) o en guaraníes (`_GS`). 2026: enero a noviembre.

Código: `python/dnit_raw_por_anio.py` y `python/limpiar_dnit_anual.py` en
[comercio-exterior-paraguay-acuerdos](https://github.com/silvia-mov/comercio-exterior-paraguay-acuerdos).
Proyecto independiente; no representa a la DNIT.

## Cómo citar

> Ortiz Valenzano, S. M. (2026). *Datos anuales de comercio exterior de Paraguay (DNIT), 2004–2026* [Conjunto de datos]. Zenodo. https://doi.org/10.5281/zenodo.24783054

El DOI lleva siempre a la última versión archivada en Zenodo.
