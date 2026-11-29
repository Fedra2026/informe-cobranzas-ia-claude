# Ficha de producto — Tablero de cartera

Grupo: GP772 · Carolina Ortiz, Fedra Vaz          Fecha: 01/11/2026
Parte 6 de la evaluación final (herramienta). Estado: borrador de la ficha, antes de los tests de aceptación y de la herramienta.

## 1. Para qué sirve

Muestra, para cada cliente con saldo abierto, cuánto debe, cuánto tiene vencido, en qué tramo está, qué acción manda la política y si tiene una partida escalada o pendiente de confirmación. Cada responsable ve de un vistazo qué le toca hacer, sin leer un informe de nueve secciones.

## 2. Quién lo usa y para qué

| Usuario | Qué necesita ver |
|---|---|
| Ejecutivos de cuentas (Paz, Duarte, Rivas) | Sus clientes en tramo 1 a 30, para hacer el recordatorio. |
| Finanzas | Clientes en tramo 31 a 60 (reclamo formal) y las partidas escaladas, que resuelve la Gerencia de Finanzas. |
| Gerencia Comercial | Clientes con más de 60 días, para la gestión directa y la suspensión de nuevos pedidos. |
| Dirección | No es usuario directo: le alcanza con el resumen (sección 2 del informe). |

## 3. Entrada

- **Qué lee:** solo dos secciones de `informe_cobranzas_AAAA-MM.md`, ya publicado en `Cobranzas/`:
  - sección 3, «Cartera por cliente» (una fila por cliente);
  - sección 7, «Partidas escaladas» (las partidas E1, E2, … y el apartado «Para informar»).
- **Columnas de la sección 3 que necesita:** Cliente (con `cliente_id`), Saldo total, A vencer, 1 a 30, 31 a 60, Más de 60, Fuera de tramos, Vendedor, Acción, Facturas.
- **De la sección 7 toma, por cada partida:** identificador (E1…), título, monto de la partida, destinatario y estado.
- **Qué no lee:** los archivos de origen (facturas, extracto, notas de crédito, padrón), ni `RRHH/` ni `Marketing/`. Lo que muestra sale solo de esas dos secciones.
- **Condición de carga:** la sección 9 del informe tiene que decir «Aprobado». Si no, la herramienta se detiene y no muestra cifras.

## 4. Salida

Una fila por cliente con:

| Campo | Qué muestra |
|---|---|
| Cliente | `cliente_id` y razón social del padrón. |
| Saldo | Saldo total. |
| Vencido | Suma de 1 a 30, 31 a 60 y más de 60. |
| Tramo | El de mayor atraso con saldo; «a vencer» si no hay vencido. |
| Acción y responsable | Según la política (sección 5 de esta ficha). |
| Fuera de tramos | Monto aparte, con la leyenda «escalada a Finanzas». |
| Marca de partida | Si el cliente tiene una partida escalada (E1…) o un acuerdo pendiente de confirmación: identificador, monto y estado «SIN RESOLVER» o «pendiente de confirmación». |
| Vendedor | Del informe. |

Además:
- filtro por vendedor, por tramo y por «con partida»;
- orden por vencido, de mayor a menor;
- fila de totales;
- una lista de «Partidas escaladas» debajo de la tabla, con su pregunta y destinatario tal como figuran en el informe.

## 5. Reglas

1. **Vencido:** suma de los tres tramos vencidos. No incluye «a vencer» ni «fuera de tramos» (política, reglas 2 y 9).
2. **Tramo del cliente:** el de mayor atraso entre los que tienen saldo.
3. **Acción según la política (sección 3):**

| Tramo | Acción | Responsable |
|---|---|---|
| a vencer | Ninguna | — |
| 1 a 30 | Recordatorio | Ejecutivo de cuentas |
| 31 a 60 | Reclamo formal | Finanzas |
| más de 60 | Gestión directa y suspensión de nuevos pedidos (regla 11) | Gerencia Comercial |

4. **Fuera de tramos:** se muestra aparte, sin acción de cobro. Queda escalada a Finanzas y no se gestiona (regla 9).
5. **Partidas escaladas (reglas 6, 8 y 9):** se muestran como vienen en el informe, **sin resolver**. El tablero no elige qué hacer con ellas, no las imputa ni modifica el saldo ni el vencido del cliente. Se dirigen a la Gerencia de Finanzas. Una partida escalada **no reemplaza** la acción del tramo: ambas se muestran.
6. **Acuerdos fuera del sistema (regla 10):** se muestran como «pendiente de confirmación». La cartera no cambia y la acción del tramo sigue vigente.
7. **Cómo se asigna una partida a un cliente:** se busca la razón social (la que figura en la sección 3) primero en el título de la partida y, si no está, en su línea «Qué se encontró». Para el apartado «Para informar», en el texto del punto. Se asigna solo si aparece exactamente un cliente. Si no aparece ninguno o aparecen varios, la partida se muestra en la lista aparte como «cliente no identificado» y se avisa. No se adivina. (Ajuste hecho al probar: el título de E3 no nombra al cliente, y sí lo hace su línea «Qué se encontró».)
8. **No inventa ni corrige datos:** muestra lo que dice el informe. Se detiene y lo dice si:
   - falta una columna;
   - la suma de las filas no coincide con la fila Total;
   - falta la sección 7;
   - la cantidad de partidas mostradas no coincide con la cantidad de partidas de la sección 7.
9. **Montos:** UYU sin IVA, con punto de miles y coma decimal.
10. **Solo lectura:** no escribe archivos, no envía avisos y no suspende pedidos.

## 6. Resultado esperado con el informe de noviembre de 2026

| Medida | Valor |
|---|---|
| Clientes mostrados | 12 |
| Saldo total / vencido / fuera de tramos | 2.034.630 / 1.022.240 / 130.500 |
| Clientes con vencido | 9: siete en 1 a 30, uno en 31 a 60 (C-008) y uno en más de 60 (C-010) |
| Clientes sin acción | 3: C-004, C-005 y C-012 |
| Partidas escaladas | 3, todas SIN RESOLVER, para la Gerencia de Finanzas |
| Acuerdo pendiente de confirmación | 1 (regla 10) |

Clientes con marca de partida:

| Cliente | Marca | Monto |
|---|---|---|
| C-006 Andes Retail | E3, factura de una operación anulada (regla 9) | 130.500 |
| C-007 Hotel Miramar | E1, cobro por una factura anulada (regla 8) | 145.000 |
| C-011 Cerámica del Plata | E2, cobro a imputar (regla 6) | 50.000 |
| C-003 Molinos Aurora | Acuerdo pendiente de confirmación (regla 10), sobre A-2026-0153 | 262.200 |

Casos de referencia para los tests:
- **C-010 Logística Este:** tramo más de 60, responsable Gerencia Comercial.
- **C-008 Farmacéutica Norte:** tramo 31 a 60, responsable Finanzas.
- **C-006 Andes Retail:** vencido 89.600 y 130.500 aparte, fuera de tramos.
- **C-004 Estudio Vega:** tramo a vencer y sin acción, aunque tiene 298.300 de saldo.
- **C-007 Hotel Miramar:** sigue en tramo 1 a 30 por 160.080, aunque tenga un cobro de 145.000 escalado; el cobro no lo deja «al día».

## 7. Fuera de alcance

- No vuelve a calcular la cartera ni concilia cobros: eso lo hace la Skill `informe-cobranzas`.
- No resuelve las partidas escaladas: las muestra.
- No registra qué gestión se hizo ni quién la hizo.
- No lee el borrador ni informes sin aprobar.

## 8. Límites que quedan abiertos

- La asignación de partidas a clientes depende de que el informe nombre al cliente en el título de la partida. Si el formato del informe cambia, el tablero se detiene.
- El tablero es tan actual como el último informe aprobado. Un cobro que entre después del corte no aparece hasta el informe del mes siguiente.

---

_Datos ficticios, generados con fines didácticos para el Instituto CPE. Cualquier parecido con una empresa real es casual._
