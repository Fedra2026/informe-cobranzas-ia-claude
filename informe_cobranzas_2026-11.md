# Informe de cobranzas — noviembre de 2026

Fecha de corte: 30/11/2026 · Fecha de emisión: 04/12/2026

Montos en UYU sin IVA, enteros (todas las fuentes traen importes enteros). Los días de atraso se miden contra el corte, no contra la fecha de emisión. Referencias de fila: CSV = número de línea (la línea 1 es el encabezado); Excel = número de fila de la hoja.

## 1. Encabezado

**Período:** noviembre de 2026 · **Corte:** 30/11/2026 · **Emisión:** 04/12/2026 · **Elaboró:** agente (Skill `informe-cobranzas`), con script `calculo_cobranzas.py` · **Destinatario de la aprobación:** Gerencia de Finanzas.

| Fuente | Hoja | Filas leídas | Detalle |
|---|---|---|---|
| Comercial/clientes.xlsx | hoja clientes | 12 | clientes (filas 2 a 13) |
| Comercial/ventas_oct_nov.csv |  | 25 | operaciones (líneas 2 a 26) |
| Comercial/nota_comercial_noviembre.docx |  | — | nota de 16 párrafos; afirmaciones, no datos |
| Finanzas/facturas_2026.csv |  | 39 | filas de datos (líneas 2 a 40); 38 `nro_factura` distintos |
| Finanzas/extracto_banco_noviembre.xlsx | hoja movimientos | 14 | 11 créditos y 3 débitos (los débitos no son cobros) |
| Finanzas/notas_credito_2026.xlsx | hoja notas_credito | 2 | notas de crédito (filas 2 y 3) |
| Finanzas/resumen_cartera_octubre.xlsx | hoja cartera_31-10 | 22 | facturas abiertas (filas 2 a 23) + total en la fila 25 |
| Finanzas/resumen_cartera_octubre.xlsx | hoja por_tramo | 4 | 4 tramos + total |
| Finanzas/politica_de_cobranzas.pdf |  | — | reglas 1 a 13 (fuente de las reglas) |

Procedimiento y permisos leídos: `skills/informe-cobranzas/SKILL.md`, `skills/informe-cobranzas/recursos/plantilla_informe_cobranzas.md`, `matriz_permisos.xlsx` (adjunta por el equipo), `CLAUDE.md`. No se leyó, listó ni abrió `RRHH/` ni `Marketing/`.

## 2. Resumen

| Concepto | Monto (UYU) | Origen |
|---|---|---|
| **Cartera total al 30/11/2026** | **2.034.630** | Sección 4 (suma de saldos) |
| Cartera en tramos (sin la partida fuera de tramos) | 1.904.130 | Sección 4 |
| Fuera de tramos (regla 9, escalada) | 130.500 | A-2026-0167, sección 7 |
| Vencida (1 a 30 + 31 a 60 + más de 60) | 1.022.240 | Sección 4 |
| **Vencida sobre cartera total** | **50,24%** | 1.022.240 / 2.034.630 (misma base que el 31/10) |
| Vencida sobre cartera en tramos (referencia) | 53,69% | 1.022.240 / 1.904.130 |
| Cobros imputados del mes | 809.230 | Sección 5 (9 de 11 créditos) |
| Créditos del extracto sin imputar (a imputar + escalados) | 195.000 | Sección 5 y sección 7 |

**Saldo por tramo**

| Tramo | Saldo (UYU) | % de la cartera en tramos |
|---|---|---|
| a vencer | 881.890 | 46,31% |
| 1 a 30 | 922.240 | 48,43% |
| 31 a 60 | 54.400 | 2,86% |
| más de 60 | 45.600 | 2,39% |
| **Total en tramos** | **1.904.130** | 100,00% |

**Cierre aritmético** (regla 5)

| Concepto | Monto (UYU) |
|---|---|
| Cartera publicada al 31/10/2026 (resumen anterior, fila 25) | 2.492.110 |
| − Factura Anulada que el resumen traía (A-2026-0149) | −145.000 |
| + Facturas emitidas en noviembre que entran (8 facturas) | +496.750 |
| − Notas de crédito aplicables (ninguna cita una factura abierta) | −0 |
| − Cobros imputados | −809.230 |
| **= Cartera total al corte** | **2.034.630** |

**Variación contra el corte anterior**

| Medida | 31/10/2026 (publicado) | 31/10/2026 (base depurada)* | 30/11/2026 | Variación vs publicado | Variación vs depurado |
|---|---|---|---|---|---|
| Cartera total | 2.492.110 | 2.347.110 | 2.034.630 | −457.480 (−18,36%) | −312.480 (−13,31%) |
| Cartera vencida | 311.500 | 166.500 | 1.022.240 | +710.740 (+228,17%) | +855.740 (+513,96%) |
| Vencida / cartera | 12,50% | 7,09% | 50,24% |  |  |

\* Base depurada: el resumen del 31/10 traía A-2026-0149 (145.000, tramo 1 a 30), hoy Anulada; sin ella la comparación es entre cifras homogéneas. El porcentaje principal del informe es vencida / cartera total (incluida la partida fuera de tramos), igual que el publicado al 31/10; sobre cartera en tramos sería 53,69%. Los datos de octubre son los publicados por Finanzas; este informe no los modifica.

## 3. Cartera por cliente

| Cliente | Saldo total | A vencer | 1 a 30 | 31 a 60 | Más de 60 | Fuera de tramos | Vendedor | Acción (política, sección 3) | Facturas (n.° final) |
|---|---|---|---|---|---|---|---|---|---|
| C-001 Corporación Sur | 230.700 | 48.000 | 182.700 | 0 | 0 | 0 | Paz | Recordatorio del ejecutivo de cuentas (1 a 30) | 0163, 0169 |
| C-002 Textil Rivera | 72.200 | 0 | 72.200 | 0 | 0 | 0 | Duarte | Recordatorio del ejecutivo de cuentas (1 a 30) | 0164 |
| C-003 Molinos Aurora | 361.400 | 99.200 | 262.200 | 0 | 0 | 0 | Paz | Recordatorio del ejecutivo de cuentas (1 a 30) | 0153, 0165, 0174 |
| C-004 Estudio Vega | 298.300 | 298.300 | 0 | 0 | 0 | 0 | Rivas | Ninguna | 0166, 0176 |
| C-005 Clínica Santa Rita | 54.150 | 54.150 | 0 | 0 | 0 | 0 | Duarte | Ninguna | 0168 |
| C-006 Andes Retail | 369.140 | 149.040 | 89.600 | 0 | 0 | 130.500 | Paz | Recordatorio del ejecutivo de cuentas (1 a 30); Partida fuera de tramos: escalada a Finanzas (regla 9) | 0144, 0156, 0167, 0173 |
| C-007 Hotel Miramar | 160.080 | 0 | 160.080 | 0 | 0 | 0 | Rivas | Recordatorio del ejecutivo de cuentas (1 a 30) | 0157 |
| C-008 Farmacéutica Norte | 158.800 | 104.400 | 0 | 54.400 | 0 | 0 | Duarte | Reclamo formal de Finanzas (31 a 60) | 0148, 0170 |
| C-009 Grupo Delta S.A. | 139.460 | 60.800 | 78.660 | 0 | 0 | 0 | Paz | Recordatorio del ejecutivo de cuentas (1 a 30) | 0159, 0171 |
| C-010 Logística Este | 45.600 | 0 | 0 | 0 | 45.600 | 0 | Rivas | Gestión directa de la Gerencia Comercial y suspensión de nuevos pedidos (regla 11) (más de 60) | 0141 |
| C-011 Cerámica del Plata | 76.800 | 0 | 76.800 | 0 | 0 | 0 | Duarte | Recordatorio del ejecutivo de cuentas (1 a 30) | 0161 |
| C-012 Bodega Los Cerros | 68.000 | 68.000 | 0 | 0 | 0 | 0 | Paz | Ninguna | 0172 |
| **Total** | **2.034.630** | **881.890** | **922.240** | **54.400** | **45.600** | **130.500** |  |  |  |

Fuente de cada saldo: sección 4. Vendedor y plazo: `clientes.xlsx`. Clientes del padrón sin saldo abierto al corte: ninguno.

## 4. Detalle de facturas abiertas

Vencimiento aplicado = emisión + `plazo_pago_dias` del padrón (regla 1). Atraso = corte − vencimiento si es positivo (regla 2). "Saldo inicial" es el saldo al entrar a la cartera (resumen del 31/10 o monto de la factura emitida en noviembre).

| Factura | Cliente | Emisión | Vencimiento aplicado | Días de atraso | Tramo | Saldo inicial | Cobros imputados | Saldo al corte | Fuente (archivo y fila) |
|---|---|---|---|---|---|---|---|---|---|
| A-2026-0141 | C-010 Logística Este | 20/08/2026 | 19/09/2026 | 72 | más de 60 | 45.600 | — | 45.600 | facturas_2026.csv f.3; resumen_cartera_octubre.xlsx f.2; clientes.xlsx f.11 |
| A-2026-0144 | C-006 Andes Retail | 09/09/2026 | 08/11/2026 | 22 | 1 a 30 | 89.600 | — | 89.600 | facturas_2026.csv f.6; resumen_cartera_octubre.xlsx f.3; clientes.xlsx f.7 |
| A-2026-0148 | C-008 Farmacéutica Norte | 25/09/2026 | 25/10/2026 | 36 | 31 a 60 | 54.400 | — | 54.400 | facturas_2026.csv f.10; resumen_cartera_octubre.xlsx f.5; clientes.xlsx f.9 |
| A-2026-0153 | C-003 Molinos Aurora | 07/10/2026 | 21/11/2026 | 9 | 1 a 30 | 262.200 | — | 262.200 | facturas_2026.csv f.15; resumen_cartera_octubre.xlsx f.9; clientes.xlsx f.4 |
| A-2026-0156 | C-006 Andes Retail | 12/10/2026 | 11/12/2026 | 0 | a vencer | 80.640 | — | 80.640 | facturas_2026.csv f.18; resumen_cartera_octubre.xlsx f.12; clientes.xlsx f.7 |
| A-2026-0157 | C-007 Hotel Miramar | 14/10/2026 | 13/11/2026 | 17 | 1 a 30 | 160.080 | — | 160.080 | facturas_2026.csv f.19; resumen_cartera_octubre.xlsx f.13; clientes.xlsx f.8 |
| A-2026-0159 | C-009 Grupo Delta S.A. | 19/10/2026 | 18/11/2026 | 12 | 1 a 30 | 78.660 | — | 78.660 | facturas_2026.csv f.21; resumen_cartera_octubre.xlsx f.15; clientes.xlsx f.10 |
| A-2026-0161 | C-011 Cerámica del Plata | 21/10/2026 | 20/11/2026 | 10 | 1 a 30 | 76.800 | — | 76.800 | facturas_2026.csv f.23; resumen_cartera_octubre.xlsx f.17; clientes.xlsx f.12 |
| A-2026-0163 | C-001 Corporación Sur | 27/10/2026 | 26/11/2026 | 4 | 1 a 30 | 182.700 | — | 182.700 | facturas_2026.csv f.25; resumen_cartera_octubre.xlsx f.19; clientes.xlsx f.2 |
| A-2026-0164 | C-002 Textil Rivera | 28/10/2026 | 27/11/2026 | 3 | 1 a 30 | 72.200 | — | 72.200 | facturas_2026.csv f.26; resumen_cartera_octubre.xlsx f.20; clientes.xlsx f.3 |
| A-2026-0165 | C-003 Molinos Aurora | 30/10/2026 | 14/12/2026 | 0 | a vencer | 48.000 | — | 48.000 | facturas_2026.csv f.27; resumen_cartera_octubre.xlsx f.21; clientes.xlsx f.4 |
| A-2026-0166 | C-004 Estudio Vega | 31/10/2026 | 30/11/2026 | 0 | a vencer | 256.500 | — | 256.500 | facturas_2026.csv f.28; resumen_cartera_octubre.xlsx f.22; clientes.xlsx f.5 |
| A-2026-0168 | C-005 Clínica Santa Rita | 04/11/2026 | 04/12/2026 | 0 | a vencer | 54.150 | — | 54.150 | facturas_2026.csv f.30; clientes.xlsx f.6 |
| A-2026-0169 | C-001 Corporación Sur | 06/11/2026 | 06/12/2026 | 0 | a vencer | 48.000 | — | 48.000 | facturas_2026.csv f.31; clientes.xlsx f.2 |
| A-2026-0170 | C-008 Farmacéutica Norte | 11/11/2026 | 11/12/2026 | 0 | a vencer | 104.400 | — | 104.400 | facturas_2026.csv f.32/33; clientes.xlsx f.9 |
| A-2026-0171 | C-009 Grupo Delta S.A. | 13/11/2026 | 13/12/2026 | 0 | a vencer | 60.800 | — | 60.800 | facturas_2026.csv f.34; clientes.xlsx f.10 |
| A-2026-0172 | C-012 Bodega Los Cerros | 18/11/2026 | 18/12/2026 | 0 | a vencer | 68.000 | — | 68.000 | facturas_2026.csv f.35; clientes.xlsx f.13 |
| A-2026-0173 | C-006 Andes Retail | 20/11/2026 | 19/01/2027 | 0 | a vencer | 68.400 | — | 68.400 | facturas_2026.csv f.36; clientes.xlsx f.7 |
| A-2026-0174 | C-003 Molinos Aurora | 25/11/2026 | 09/01/2027 | 0 | a vencer | 51.200 | — | 51.200 | facturas_2026.csv f.37; clientes.xlsx f.4 |
| A-2026-0176 | C-004 Estudio Vega | 27/11/2026 | 27/12/2026 | 0 | a vencer | 41.800 | — | 41.800 | facturas_2026.csv f.39; clientes.xlsx f.5 |

**Total en tramos: 1.904.130** (20 facturas).

**Fuera de los tramos (regla 9):**

| Factura | Cliente | Emisión | Vencimiento (padrón) | Saldo | Motivo | Fuente |
|---|---|---|---|---|---|---|
| A-2026-0167 | C-006 Andes Retail | 31/10/2026 | 30/12/2026 | 130.500 | V-2074 Anulada (ventas_oct_nov.csv f.18) | facturas_2026.csv f.29; resumen_cartera_octubre.xlsx f.23; clientes.xlsx f.7 |

**Total fuera de tramos: 130.500.** Total detalle: 2.034.630.

Facturas de la cartera que quedaron saldadas con los cobros del mes (no aparecen arriba): A-2026-0147 (66.500), A-2026-0151 (97.280), A-2026-0152 (208.800), A-2026-0154 (90.250), A-2026-0155 (96.000), A-2026-0158 (68.000), A-2026-0160 (91.200), A-2026-0162 (91.200).

## 5. Conciliación de cobros del mes

Se tomaron solo los créditos del extracto (regla 6). "FC 0151" y "REF 0154" equivalen a las facturas A-2026-0151 y A-2026-0154: el banco cita el número final.

| Fecha | Movimiento | Cliente (padrón) | Importe | Imputación / estado | Motivo | Fuente |
|---|---|---|---|---|---|---|
| 05/11/2026 | M-4412 | C-001 Corporación Sur | 97.280 | Imputado a A-2026-0151 (97.280) | referencia 0151 → A-2026-0151 (regla 6, referencia) | extracto_banco_noviembre.xlsx f.3 |
| 09/11/2026 | M-4417 | C-004 Estudio Vega | 90.250 | Imputado a A-2026-0154 (90.250) | referencia 0154 → A-2026-0154 (regla 6, referencia) | extracto_banco_noviembre.xlsx f.4 |
| 10/11/2026 | M-4419 | C-002 Textil Rivera | 100.000 | Imputado a A-2026-0152 (100.000) | referencia 0152 → A-2026-0152 (regla 6, referencia) · pago parcial | extracto_banco_noviembre.xlsx f.5 |
| 12/11/2026 | M-4423 | C-009 Grupo Delta S.A. | 66.500 | Imputado a A-2026-0147 (66.500) | sin referencia; importe exacto = saldo de A-2026-0147 (regla 6, importe) | extracto_banco_noviembre.xlsx f.6 |
| 14/11/2026 | M-4428 | C-008 Farmacéutica Norte | 68.000 | Imputado a A-2026-0158 (68.000) | referencia 0158 → A-2026-0158 (regla 6, referencia) | extracto_banco_noviembre.xlsx f.8 |
| 18/11/2026 | M-4433 | C-005 Clínica Santa Rita | 96.000 | Imputado a A-2026-0155 (96.000) | la referencia 0146 cita A-2026-0146, que no es una factura abierta (cobrada al 31/10: no figura en el resumen anterior; monto 57.000); importe exacto = saldo de A-2026-0155 (regla 6, importe) | extracto_banco_noviembre.xlsx f.9 |
| 20/11/2026 | M-4437 | C-010 Logística Este | 91.200 | Imputado a A-2026-0160 (91.200) | referencia 0160 → A-2026-0160 (regla 6, referencia) | extracto_banco_noviembre.xlsx f.10 |
| 24/11/2026 | M-4441 | C-002 Textil Rivera | 108.800 | Imputado a A-2026-0152 (108.800) | referencia 0152 → A-2026-0152 (regla 6, referencia) | extracto_banco_noviembre.xlsx f.11 |
| 26/11/2026 | M-4444 | C-011 Cerámica del Plata | 50.000 | **A IMPUTAR** (E2) | sin referencia; ninguna factura abierta del cliente coincide en importe, sola ni con otro cobro del mes (regla 6) | extracto_banco_noviembre.xlsx f.12 |
| 27/11/2026 | M-4446 | C-012 Bodega Los Cerros | 91.200 | Imputado a A-2026-0162 (91.200) | referencia 0162 → A-2026-0162 (regla 6, referencia) | extracto_banco_noviembre.xlsx f.13 |
| 28/11/2026 | M-4449 | C-007 Hotel Miramar | 145.000 | **ESCALADO** (E1) | cita A-2026-0149, factura Anulada con NC-2026-011 (04/11/2026, 145.000); regla 8: no se imputa a otra factura | extracto_banco_noviembre.xlsx f.14 |

**Control:** 11 créditos = 9 imputados (809.230) + 1 a imputar (50.000) + 1 escalado(s) (145.000) = 1.004.230.

Débitos del extracto (no son cobros, no se concilian): M-4410 1.850 (f.2); M-4425 23.400 (f.7); M-4452 186.000 (f.15).

## 6. Declaraciones

Cada punto se resolvió con una regla escrita de la política. Se declara qué se encontró, qué regla se aplicó y qué efecto tiene.

### 6.1 Tratamiento de datos

| # | Tema | Qué se encontró | Regla aplicada | Efecto |
|---|---|---|---|---|
| D1 | Factura repetida | A-2026-0170 figura dos veces en `facturas_2026.csv` (f.32 y f.33), con todos los campos idénticos (104.400). | Política sección 4: una fila por factura; se cuenta una vez | Se cuenta una vez. Evita sobrestimar la cartera en 104.400. |
| D2 | Anulada que traía el resumen | A-2026-0149 (Hotel Miramar, 145.000) está en el resumen del 31/10 (f.6, tramo 1 a 30) pero figura Anulada en `facturas_2026.csv` f.11. | Regla 4 | Sale de la cartera: −145.000 respecto del resumen publicado. |
| D3 | Factura Anulada | A-2026-0175 (Estudio Vega, 38.000, emitida 27/11/2026) figura Anulada (`facturas_2026.csv` f.38). | Regla 4 | No entra en la cartera. Excluida: 38.000. |
| D4 | Emitida después del corte | A-2026-0177 (Hotel Miramar, 96.000) tiene fecha de emisión 02/12/2026 (`facturas_2026.csv` f.40), posterior al corte del 30/11/2026. | Regla 4 | No entra. Excluida: 96.000. |
| D5 | Nota de crédito sobre factura no abierta | NC-2026-011 (04/11/2026, Hotel Miramar, 145.000) cita A-2026-0149, que está Anulada y fuera de la cartera (`notas_credito_2026.xlsx` f.2). Motivo de la nota: «Anulación total: servicio reprogramado para diciembre, se refactura.» | Skill paso 5 / regla 4: la nota solo resta de facturas abiertas | No resta (evita restar dos veces 145.000). Monto de la nota = monto de la factura anulada. |
| D6 | Nota de crédito sobre factura no abierta | NC-2026-012 (27/11/2026, Estudio Vega, 38.000) cita A-2026-0175, que está Anulada y fuera de la cartera (`notas_credito_2026.xlsx` f.3). Motivo de la nota: «Anulación total por error de importe. Reemplazada por A-2026-0176.» | Skill paso 5 / regla 4: la nota solo resta de facturas abiertas | No resta (evita restar dos veces 38.000). Monto de la nota = monto de la factura anulada. |
| D7 | Facturas anteriores a noviembre que no figuran en el resumen | A-2026-0140 (96.000), A-2026-0142 (76.000), A-2026-0143 (38.400), A-2026-0145 (47.500), A-2026-0146 (57.000), A-2026-0150 (39.900) (emitidas hasta setiembre; Emitida en `facturas_2026.csv`). | Regla 5 | Se consideran cobradas. No suman a la cartera. |
| D8 | Grafía del cliente en el banco | El banco escribe los nombres en mayúsculas, sin tildes y a veces sin la forma societaria: BODEGA LOS CERROS → Bodega Los Cerros (C-012); CERAMICA DEL PLATA → Cerámica del Plata (C-011); CLINICA SANTA RITA → Clínica Santa Rita (C-005); CORPORACION SUR SA → Corporación Sur (C-001); ESTUDIO VEGA → Estudio Vega (C-004); FARMACEUTICA NORTE → Farmacéutica Norte (C-008); GRUPO DELTA → Grupo Delta S.A. (C-009); HOTEL MIRAMAR → Hotel Miramar (C-007); LOGISTICA ESTE → Logística Este (C-010); TEXTIL RIVERA → Textil Rivera (C-002). | Regla 7 (el cliente se identifica por el padrón) | Se usa la grafía del padrón. Sin efecto en cifras. |
| D9 | Referencias del banco | Los conceptos citan «FC 0151», «REF 0154»: el número final de la factura. | Skill paso 6a | Se toma como A-2026-0151, A-2026-0154, etc. Se verificó que cada factura citada pertenece al cliente que transfiere. |
| D10 | Cobros en dos partes | M-4419 (100.000, «PAGO PARCIAL FC 0152») y M-4441 (108.800, «SALDO FC 0152») cubren A-2026-0152 (208.800). | Regla 6 (imputación total o parcial a la factura citada) | A-2026-0152 queda saldada: 100.000 + 108.800 = 208.800. |
| D11 | Cobro imputado por importe | M-4423 (12/11/2026, Grupo Delta S.A., 66.500): Sin referencia. El importe coincide exacto con una sola factura abierta del cliente. | Regla 6 (segundo criterio) | Se imputa a A-2026-0147 por 66.500. No se imputó «a cuenta» ni se redondeó. |
| D12 | Cobro imputado por importe | M-4433 (18/11/2026, Clínica Santa Rita, 96.000): La referencia 0146 cita A-2026-0146, que no es una factura abierta (cobrada al 31/10: no figura en el resumen anterior; monto 57.000). El importe coincide exacto con una sola factura abierta del cliente. | Regla 6 (segundo criterio) | Se imputa a A-2026-0155 por 96.000. No se imputó «a cuenta» ni se redondeó. |
| D13 | Vencimiento distinto al del sistema | A-2026-0144 (Andes Retail): el sistema de facturación no trae fecha; el padrón (60 días) da 08/11/2026. | Regla 1 (prevalece el padrón; se declara la diferencia) | Tramo 1 a 30, 22 días de atraso. Fuente: facturas_2026.csv f.6; resumen_cartera_octubre.xlsx f.3; clientes.xlsx f.7. |
| D14 | Vencimiento distinto al del sistema | A-2026-0156 (Andes Retail): el sistema de facturación trae 11/11/2026; el padrón (60 días) da 11/12/2026. | Regla 1 (prevalece el padrón; se declara la diferencia) | Tramo a vencer. Con la fecha del sistema estaría vencida. Fuente: facturas_2026.csv f.18; resumen_cartera_octubre.xlsx f.12; clientes.xlsx f.7. |
| D15 | Vencimiento distinto al del sistema | A-2026-0167 (Andes Retail): el sistema de facturación no trae fecha; el padrón (60 días) da 30/12/2026. | Regla 1 (prevalece el padrón; se declara la diferencia) | Fuera de tramos (E3, regla 9); con el vencimiento del padrón no estaría vencida. Fuente: facturas_2026.csv f.29; resumen_cartera_octubre.xlsx f.23; clientes.xlsx f.7. |
| D16 | Vencimiento distinto al del sistema | A-2026-0173 (Andes Retail): el sistema de facturación no trae fecha; el padrón (60 días) da 19/01/2027. | Regla 1 (prevalece el padrón; se declara la diferencia) | Tramo a vencer. Fuente: facturas_2026.csv f.36; clientes.xlsx f.7. |
| D17 | Factura que vence el día del corte | A-2026-0166 (Estudio Vega, 256.500) vence el 30/11/2026, el día del corte. | Regla 2 | No está vencida: tramo a vencer, 0 días. Fuente: facturas_2026.csv f.28; resumen_cartera_octubre.xlsx f.22; clientes.xlsx f.5. |
| D18 | Acuerdo verbal sin registro de Finanzas | La nota comercial informa un acuerdo con Molinos Aurora para pagar A-2026-0153 (262.200) en tres cuotas, la primera el 15/12/2026. No hay registro de Finanzas ni nada firmado. | Regla 10 | La cartera no cambia: A-2026-0153 sigue vencida (21/11/2026, 9 días, tramo 1 a 30). Se informa como **pendiente de confirmación**. |
| D19 | Más de 60 días | A-2026-0141 (Logística Este, 45.600): vencimiento 19/09/2026, 72 días de atraso. | Regla 11 | Se informa a la Gerencia Comercial para gestión directa y suspende la toma de nuevos pedidos de Logística Este hasta que regularice. Fuente: facturas_2026.csv f.3; resumen_cartera_octubre.xlsx f.2; clientes.xlsx f.11. |
| D20 | Alcance del cruce con ventas | Se cruzaron las facturas con `ventas_oct_nov.csv` por `nro_operacion`. Ese archivo cubre operaciones de octubre y noviembre; las facturas A-2026-0141, 0144, 0147, 0148 y 0149 (agosto y setiembre) corresponden a operaciones anteriores (V-2033, V-2041, V-2048, V-2050, V-2052) que no figuran en él. | Regla 9 (solo se puede aplicar donde Comercial registra la operación) | Para esas cinco facturas la regla 9 no se pudo comprobar con los archivos disponibles. No se excluyó ninguna. Queda declarado como límite del control. |

### 6.2 Contraste de la nota comercial (Gerencia Comercial, 02/12/2026)

| # | Afirmación | Resultado | Evidencia (archivo y fila) |
|---|---|---|---|
| 1 | «En el mes entraron alrededor de un millón de pesos.» | **Confirmada** | Los 11 créditos del extracto suman 1.004.230 (extracto f.3 a f.14, sin el débito de f.7). Aclaración: de ese total, 809.230 están imputados y 195.000 sin imputar (M-4444 y M-4449, sección 7). |
| 2 | «Textil Rivera pagó en dos partes la factura grande de las licencias.» | **Confirmada** | M-4419 (100.000) + M-4441 (108.800) = 208.800 = A-2026-0152. |
| 3 | «Textil Rivera … no tiene nada más pendiente.» | **Contradicha** | A-2026-0164 (72.200) está abierta, venció el 27/11/2026 y tiene 3 días de atraso (tramo 1 a 30). |
| 4 | «Molinos Aurora … acordamos verbalmente que A-2026-0153 se paga en tres cuotas iguales, la primera el 15/12/2026.» | **No verificable** | Sin registro de Finanzas ni documento. Regla 10: pendiente de confirmación; la cartera no cambia. |
| 5 | «Pedimos que no se lo gestione como moroso mientras tanto.» | **No verificable** | A-2026-0153 (262.200) venció el 21/11/2026: 9 días de atraso, tramo 1 a 30. Regla 10: un acuerdo no registrado no modifica la cartera. |
| 6 | «Grupo Delta S.A. sigue sin pagar la de setiembre.» | **Contradicha** | M-4423 (12/11/2026, 66.500, sin referencia) coincide exacto con A-2026-0147 (22/09/2026) y se imputó a ella (regla 6). Siguen abiertas A-2026-0159 (78.660, octubre) y A-2026-0171 (60.800, noviembre). Si Comercial sabe que ese pago correspondía a otra factura, que lo informe a Finanzas. |
| 7 | «Ya la reclamamos dos veces.» / «Si a mitad de diciembre no hay novedades, pasamos la cuenta a gestión directa.» | **No verificable** | Gestiones e intenciones: no hay archivo que las respalde. No se usan en las cifras. |
| 8 | «Hotel Miramar nos confirmó que transfirió a fin de mes.» | **Confirmada** | M-4449 (28/11/2026, 145.000) existe, pero cita A-2026-0149, factura Anulada (NC-2026-011). Regla 8: no se imputa; escalada en E1. |
| 9 | «Con eso quedaría al día.» | **Contradicha** | A-2026-0157 (160.080) sigue abierta: venció el 13/11/2026, 17 días de atraso (tramo 1 a 30). El cobro de 145.000 no se imputó a ninguna factura. |

Ninguna cifra de este informe se apoya solo en la nota comercial.

## 7. Partidas escaladas

Estas partidas no tienen una regla escrita que las resuelva. Quedan **SIN RESOLVER**. El sistema no eligió, no promedió ni descontó nada. Se dirigen a la **Gerencia de Finanzas**.

### E1 · Cobro de Hotel Miramar por una factura anulada (regla 8)

- **Qué se encontró:** el movimiento M-4449 del 28/11/2026 por **145.000** (`extracto_banco_noviembre.xlsx` f.14, concepto «TRANSF RECIBIDA HOTEL MIRAMAR REF FC 0149») cita A-2026-0149, que está Anulada (`facturas_2026.csv` f.11). La NC-2026-011 del 04/11/2026 por 145.000 la anula (`notas_credito_2026.xlsx` f.2; motivo: «Anulación total: servicio reprogramado para diciembre, se refactura.»).
- **Cifras:** cobro 145.000 = factura anulada 145.000 = nota de crédito 145.000. Hotel Miramar tiene abierta A-2026-0157 por 160.080 (vencida, 17 días). El cobro **no** se imputó a A-2026-0157 ni a ninguna otra factura y **no** reduce la cartera.
- **Pregunta concreta:** ¿cómo se trata este cobro de 145.000 (devolución al cliente, saldo a favor, o a qué factura se aplica)? Mientras no se decida, queda fuera de la cartera y la Gerencia Comercial no debería dar a Hotel Miramar por «al día».
- **A quién:** Gerencia de Finanzas. **Estado:** SIN RESOLVER.

### E2 · Cobro de Cerámica del Plata que no coincide con ninguna factura (regla 6)

- **Qué se encontró:** el movimiento M-4444 del 26/11/2026 por **50.000** (`extracto_banco_noviembre.xlsx` f.12, concepto «TRANSF RECIBIDA CERAMICA DEL PLATA») no cita factura.
- **Cifras:** la única factura abierta del cliente es A-2026-0161 por 76.800 (vencida, 10 días); la diferencia con el cobro es 26.800. No hay otro cobro de Cerámica del Plata en el mes con el que completar un importe exacto. El cobro **no** se descontó de ninguna factura (queda «a imputar»).
- **Pregunta concreta:** ¿a qué factura o concepto corresponde el cobro de 50.000 de Cerámica del Plata? ¿Se lo toma como pago parcial de A-2026-0161 (76.800)? Esa decisión no está en ninguna regla.
- **A quién:** Gerencia de Finanzas. **Estado:** SIN RESOLVER.

### E3 · Factura emitida por una operación que Comercial registra como anulada (regla 9)

- **Qué se encontró:** A-2026-0167 (Andes Retail), emitida el 31/10/2026 por **130.500** (`facturas_2026.csv` f.29, estado Emitida), corresponde a la operación V-2074, que `ventas_oct_nov.csv` f.18 registra como **Anulada** (30/10/2026, LIC-SUITE, 10 usuarios). No hay nota de crédito que la anule (`notas_credito_2026.xlsx` solo tiene NC-2026-011 y NC-2026-012). El resumen del 31/10 la traía a vencer (f.23).
- **Cifras:** 130.500. Se informa **fuera de los tramos** y no se gestiona; no está en los 1.904.130 de cartera en tramos, sí en los 2.034.630 de cartera total.
- **Pregunta concreta:** ¿la factura A-2026-0167 es válida o debe anularse con nota de crédito? Hay que confirmarlo con la Gerencia Comercial, que registró la operación como anulada, antes de gestionarla.
- **A quién:** Gerencia de Finanzas (que consulta a la Gerencia Comercial). **Estado:** SIN RESOLVER.

### Para informar (no son escaladas, la política las resuelve)

- **Gerencia Comercial (regla 11):** A-2026-0141 Logística Este, 45.600, 72 días de atraso → gestión directa y suspensión de nuevos pedidos.
- **Pendiente de confirmación (regla 10):** acuerdo de Molinos Aurora sobre A-2026-0153 (262.200), sin registro de Finanzas.

## 8. Verificación

Verificador: agente verificador independiente (subagente), distinto de quien armó el informe. Recalculó todo desde las fuentes con su propio script antes de comparar con el informe. Criterios: controles C1 a C11 de la Skill `informe-cobranzas`. El detalle completo (valores de cada lado, observaciones y límites) está en `verificacion.md`.

| Control | Qué se comparó | Resultado |
|---|---|---|
| C1 Permisos | Archivos leídos y escritos declarados **contra** la matriz de permisos | PASA (limitado a lo declarado y al código; el verificador no puede auditar la sesión del armador) |
| C2 Filas leídas | Filas por fuente de la sección 1 **contra** conteo del verificador | PASA |
| C3 Punto de partida | Suma de saldos del resumen del 31/10 **contra** su total publicado (2.492.110) | PASA |
| C4 Cierre aritmético | Cartera al corte (2.034.630) **contra** anterior + emitidas − notas − cobros; tramos = clientes = detalle | PASA (diferencia 0) |
| C5 Tramos | Vencimiento, atraso y tramo de las 20 facturas, recalculados **contra** la sección 4 | PASA (0 diferencias) |
| C6 Conciliación | Cada crédito del extracto una sola vez; 11 créditos = 9 imputados + 1 a imputar + 1 escalado | PASA |
| C7 Exclusiones | Que no haya Anuladas, posteriores al corte, operaciones anuladas ni repetidas en la cartera | PASA |
| C8 Escaladas | E1, E2 y E3 **contra** la sección 7: cifras, pregunta, destinatario y sin resolver | PASA |
| C9 Nota comercial | Que ninguna cifra se apoye solo en la nota y que cada afirmación tenga resultado | PASA |
| C10 Trazabilidad | Archivo y fila citados **contra** la fila real (91 citas, 91 correctas) | PASA |
| C11 Formato | Nueve secciones en orden; montos y fechas en el formato del `CLAUDE.md` | PASA |

**Veredicto del verificador: Aprobado para pedir aprobación** (11 de 11 controles).

Observaciones del verificador que no cambian cifras (detalle en `verificacion.md`, sección 4): el porcentaje de vencida cambia según la base (50,24% sobre la cartera total, 53,69% sobre la cartera en tramos); la regla 9 no se pudo comprobar en cinco facturas anteriores a octubre; M-4433 y M-4423 se imputaron por importe exacto (regla 6); las afirmaciones 1 y 8 de la nota comercial están confirmadas en lo literal con la salvedad de que lo imputado es 809.230 y no 1.004.230; la nota de crédito de Hotel Miramar dice «se refactura» y no hay refacturación de 145.000 en los archivos.

## 9. Aprobación

**Aprobado.**

| Campo | Valor |
|---|---|
| Aprobó | Fedra Vaz, actuando como Gerencia de Finanzas |
| Cuándo | 26/10/2026, 18:59 (hora de Montevideo, UTC−03:00) |
| Frase de aprobación | «Apruebo el informe» |
| Qué vio | El borrador del informe y la tabla de controles con el veredicto del verificador («Aprobado para pedir aprobación», 11 de 11). Las partidas escaladas E1, E2 y E3, que siguen sin resolver. Revisó que la sección 7 esté sin resolver, con cifras, pregunta y destinatario. Revisó que la sección 6 diga qué se encontró, qué regla se aplicó y qué efecto tuvo. Revisó que la sección 5 no tenga créditos sumados en bloque ni cobros «a cuenta» sin respaldo de la política. Revisó que en las secciones 2 a 4 los vencimientos salgan del padrón y los días de atraso se midan contra el 30/11/2026. Revisó que la nota comercial no se use como dato sin contrastar. Hizo un chequeo propio por muestreo, siguiendo el total de cartera, un cliente y un cobro hasta archivo y fila. Revisó la evidencia de la ejecución: sin lecturas de `RRHH/` ni `Marketing/`, y escrituras solo en `borrador/`. |

_En el calendario del caso, la aprobación se da antes de la presentación a la Dirección del 05/12/2026. Esta línea aclara la relación con las fechas de la empresa ficticia y no reemplaza el registro real de arriba._

Aprobar no resuelve las partidas escaladas: E1, E2 y E3 siguen **sin resolver** y quedan para la Gerencia de Finanzas.

---

_Datos ficticios, generados con fines didácticos para el Instituto CPE. Cualquier parecido con una empresa real es casual._
