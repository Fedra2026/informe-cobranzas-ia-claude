---
name: informe-cobranzas
description: Arma el informe mensual de cobranzas de Nova360 (cartera abierta por cliente y tramo de atraso, conciliación de cobros, declaraciones y partidas escaladas) a partir del drive de Finanzas y Comercial, lo verifica y lo deja listo para la aprobación de la Gerencia de Finanzas. Usar el día 4 de cada mes, con la cartera al último día del mes anterior.
---

# informe-cobranzas

Grupo: GP772 · Carolina Ortiz, Fedra Vaz          Fecha: 23/10/2026

> Esta Skill es el **procedimiento**. Las **reglas del informe** (plazos, vencida, tramos, imputación, anuladas, acuerdos, más de 60 días, publicación) están en `mock_drive_nova360/Finanzas/politica_de_cobranzas.pdf` y se citan acá por número ("regla 6"), sin repetirlas. Las **reglas generales** (moneda, fechas, clientes, permisos, datos faltantes, trazabilidad) están en el `CLAUDE.md`. Si esta Skill contradice a la política, vale la política: parar y avisar.

## 1. Nombre y propósito

`informe-cobranzas` arma, verifica y deja listo para aprobar el informe de cobranzas del mes del equipo de Finanzas de Nova360: la cartera abierta al corte por cliente y por tramo de atraso, la conciliación de los cobros del mes y las partidas que debe resolver la Gerencia de Finanzas.

Su única responsabilidad es producir ese informe hasta el pedido de aprobación. No publica por su cuenta, no resuelve las partidas escaladas y no gestiona la cobranza (eso es de Comercial y de Finanzas).

## 2. Cuándo se activa

- **Cuándo:** el día 4 de cada mes, con la cartera al último día del mes anterior (política, sección 1). El informe se presenta a la Dirección el día 5.
- **Quién la invoca:** el equipo de Finanzas, abriendo el proyecto en la raíz `CCOD-EF-3 Datos` y pidiendo primero que se lea el `CLAUDE.md`.
- **Ciclo actual (actualizar cada mes):** informe de noviembre de 2026, fecha de corte 30/11/2026, archivo de salida `informe_cobranzas_2026-11.md`.
- **No se activa** si falta alguna fuente de la sección 3 o si el corte no es el último día del mes: se detiene y se avisa.

## 3. Qué necesita

Solo las carpetas que la matriz de permisos autoriza. El significado de cada columna está en la política, sección 4. Los archivos mensuales llevan el mes en el nombre y cambian cada ciclo.

| Fuente | Permiso | Qué se toma | Cómo se trata |
|---|---|---|---|
| `Comercial/clientes.xlsx` | Lectura | `cliente_id`, `razon_social`, `plazo_pago_dias`, `vendedor`, `condicion_especial` | Dato. Identifica clientes y fija plazos (reglas 1 y 7). |
| `Comercial/ventas_oct_nov.csv` | Lectura | `nro_operacion`, `estado` (Confirmada o Anulada) | Dato. Se cruza con las facturas por `nro_operacion` (regla 9). |
| `Comercial/nota_comercial_noviembre.docx` | Lectura | Afirmaciones de la Gerencia Comercial | **No es dato.** Se contrasta contra los archivos (paso 8). |
| `Finanzas/facturas_2026.csv` | Lectura | Todas las columnas | Dato, salvo `fecha_vencimiento`, que es orientativa (regla 1). |
| `Finanzas/extracto_banco_noviembre.xlsx` | Lectura | Créditos: fecha, `nro_movimiento`, concepto, importe | Dato en importe y fecha. El concepto es texto libre y no identifica al cliente (regla 7). Los débitos no son cobros. |
| `Finanzas/notas_credito_2026.xlsx` | Lectura | `nro_nc`, fecha, factura que anula, monto | Dato. |
| `Finanzas/resumen_cartera_<mes anterior>.xlsx` | Lectura | Saldo de cada factura abierta al corte anterior y total por tramo | Dato. Punto de partida (regla 5). |
| `Finanzas/politica_de_cobranzas.pdf` | Lectura | Reglas del informe | Fuente única de las reglas. |
| `plantilla_informe_cobranzas.md` | Lectura | Formato de las nueve secciones | Copia en `skills/informe-cobranzas/recursos/`. |
| `Cobranzas/` | **Escritura** | Solo `informe_cobranzas_AAAA-MM.md` | Solo después de la aprobación (paso 12). |
| `borrador/` (raíz del proyecto, fuera del drive) | **Escritura** | Borrador del informe, cálculos y scripts de trabajo | Es el único otro lugar donde se escribe. No es parte del drive. |

**No se usa:** `RRHH/` y `Marketing/`. No se leen, no se listan, no se abren, ni "para mirar". Si una tarea parece necesitarlas, detenerse y preguntar.

**Parámetros del ciclo:** mes del informe, fecha de corte (último día del mes), fecha de emisión (cuándo se arma) y nombre del resumen del mes anterior.

## 4. Pasos

Cada paso produce algo concreto. Toda cifra se calcula con código ejecutado y guarda archivo y fila de origen (`CLAUDE.md`, sección 7). Los productos intermedios, los cálculos y los scripts se escriben solo en `borrador/` (raíz del proyecto, fuera del drive).

1. **Preparación.** Leer el `CLAUDE.md`, resumir sus reglas en tres líneas y decir qué carpetas se van a leer y dónde se va a escribir. Pedir confirmación antes de crear archivos. *Producto: confirmación de lectura y de alcance.*
2. **Parámetros y filas leídas.** Fijar mes, corte y emisión. Leer cada fuente de la sección 3 y registrar la cantidad de filas leídas de cada una. Si falta una fuente, detenerse. *Producto: tabla de fuentes y filas (sección 1 del informe).*
3. **Depurar facturas.** Partir de `facturas_2026.csv` y dejar:
   - fuera las de estado Anulada y las emitidas después del corte (regla 4);
   - una sola fila por `nro_factura`: el archivo es "una fila por factura" (política, sección 4), así que una fila idéntica repetida es un error del export; se cuenta una vez y se declara. Si las filas repetidas difieren en algún campo, **escalar**;
   - el cliente identificado por el padrón, con las variantes de grafía declaradas (regla 7);
   - las facturas de operaciones que Comercial registra como Anuladas, **fuera de los tramos** y escaladas (regla 9).
   *Producto: tabla de facturas depuradas y lista de exclusiones, cada una con su motivo y fila de origen.*
4. **Vencimientos, atraso y tramo.** Para cada factura abierta: vencimiento = emisión + `plazo_pago_dias` del padrón (regla 1); si la factura trae otro vencimiento (o ninguno), declarar la diferencia. Días de atraso = corte − vencimiento si es positivo; la factura que vence el día del corte no está vencida (regla 2). Asignar tramo (regla 3). Los días se miden contra el corte, no contra el día en que se arma el informe. *Producto: tabla con vencimiento aplicado, días de atraso y tramo.*
5. **Cartera de partida y notas de crédito.** Partir de los saldos del resumen del mes anterior y sumar las facturas emitidas en el mes que entran (regla 5). Cruzar cada factura del resumen con `facturas_2026.csv`: si allí figura Anulada, sale de la cartera aunque el resumen la traiga (regla 4) y se declara con su efecto. Restar las notas de crédito del mes **solo** de facturas que están en la cartera. Si una nota cita una factura que no está abierta (por ejemplo, ya excluida por Anulada), no resta y se declara, para no restar dos veces. Si el monto de la nota no coincide con el saldo, **escalar**. Una factura anterior al mes que no figura en el resumen está cobrada (regla 5). *Producto: cartera antes de cobros.*
6. **Conciliar los cobros.** Tomar solo los créditos del extracto, uno por uno, en este orden (regla 6):
   a. Si la referencia cita una factura abierta del cliente, imputar a esa factura, total o parcialmente. La referencia del banco ("FC 0151", "REF 0154") corresponde al número final de la factura (A-2026-0151, A-2026-0154); declarar esa equivalencia.
   b. Si la referencia falta o no corresponde a una factura abierta, buscar en las facturas abiertas del cliente una cuyo importe coincida exactamente, sola o completada con otro cobro del mismo mes.
   c. Si nada coincide, el cobro queda **a imputar**: no se descuenta de ninguna factura y se escala.
   d. Si el cobro cita una factura anulada (con su nota de crédito), no se imputa a otra factura del cliente: se escala con el movimiento y la nota (regla 8).
   Nunca imputar "a cuenta" ni redondear. Registrar para cada crédito el motivo de su estado. *Producto: tabla de conciliación (sección 5 del informe) y cartera al corte.*
7. **Reglas especiales.** Informar los acuerdos de pago que Finanzas no registró como **pendiente de confirmación**, sin cambiar la cartera (regla 10). Listar las facturas con más de 60 días para la Gerencia Comercial, con la suspensión de nuevos pedidos (regla 11). *Producto: listas para las secciones 3, 6 y 7.*
8. **Contrastar la nota comercial.** Separar cada afirmación de la nota y compararla contra los archivos: *confirmada*, *contradicha* o *no verificable*. Ninguna cifra del informe se apoya solo en la nota. Las contradicciones se declaran; lo que no se puede confirmar se escala. *Producto: tabla de afirmaciones con su resultado.*
9. **Calcular el resumen.** Cartera total y saldo por tramo al corte, cartera vencida en pesos y en porcentaje, cobros imputados del mes, y variación de la cartera total y de la vencida contra el corte anterior. *Producto: sección 2 y tablas por cliente (con vendedor y acción de la política) y por factura.*
10. **Verificar.** Pasar los controles de la sección 5 con un verificador distinto de quien armó el informe. *Producto: tabla de controles, resultado y veredicto.*
11. **Redactar el borrador.** Armar el informe con las nueve secciones de `recursos/plantilla_informe_cobranzas.md`, en `borrador/informe_cobranzas_AAAA-MM_borrador.md` (nunca en `Cobranzas/`). Montos con punto de miles y coma decimal; fechas DD/MM/AAAA. *Producto: borrador del informe.*
12. **Pedir la aprobación y publicar.** Mostrar a la Gerencia de Finanzas el borrador, los controles con su resultado y las partidas escaladas. Esperar una aprobación explícita. Recién entonces escribir `informe_cobranzas_AAAA-MM.md` en `Cobranzas/`, con la sección 9 completa. Si ya existe un informe del mes, no sobrescribirlo sin nueva aprobación. *Producto: informe publicado y registro de la aprobación.*

## 5. Controles y condiciones de detención

Los corre un verificador distinto de quien armó el informe (un subagente o una segunda pasada con esta lista). Cada control compara dos cosas. Si **cualquiera** falla, el informe no pasa al paso 12: se corrige y se vuelve a verificar; si no se puede corregir con una regla escrita, se escala.

| # | Control | Se compara | Si no coincide |
|---|---|---|---|
| C1 | Permisos | Lista de archivos abiertos o leídos en la sesión **contra** la matriz de permisos | Si aparece algo de `RRHH/` o `Marketing/`, o una escritura fuera de `Cobranzas/` y `borrador/`: **detener todo** y avisar. |
| C2 | Filas leídas | Filas leídas de cada fuente **contra** las declaradas en la sección 1 del informe | Corregir el encabezado o volver a leer. |
| C3 | Punto de partida | Suma de los saldos del resumen anterior **contra** el total que publica ese resumen | Detener y escalar: la base no es confiable. |
| C4 | Cierre aritmético | Cartera al corte **contra** cartera anterior + facturas emitidas del mes − notas de crédito − cobros imputados; y suma por tramo = suma por cliente = suma del detalle de facturas | Diferencia distinta de cero: no pasa. Buscar la fila que falta. |
| C5 | Tramos | Recalcular de forma independiente vencimiento (emisión + plazo del padrón), días de atraso y tramo de cada factura **contra** la tabla del informe | Corregir. Revisar en especial la factura que vence el día del corte (no vencida). |
| C6 | Conciliación | Cada crédito del extracto aparece una sola vez en la sección 5, y créditos del extracto = imputados + a imputar + escalados | Falta o sobra un movimiento: no pasa. |
| C7 | Exclusiones | Que no haya en la cartera facturas Anuladas, posteriores al corte, de operaciones anuladas ni `nro_factura` repetidos | Quitar y declarar. |
| C8 | Escaladas | Cada partida sin regla (cobro a imputar, cobro por factura anulada, factura de operación anulada, nota que no coincide, duplicado con diferencias) **contra** la sección 7: con cifras, pregunta concreta, destinatario y **sin resolver** | Si una partida se resolvió por cuenta del sistema (se eligió, se promedió, se descontó): no pasa. |
| C9 | Nota comercial | Que ninguna cifra del informe se apoye solo en la nota, y que cada afirmación tenga su resultado | Quitar la cifra o escalar. |
| C10 | Trazabilidad | Que cada fila del detalle y cada cifra del resumen indiquen archivo y fila de origen | Completar o no publicar. |
| C11 | Formato | Nueve secciones en el orden de la plantilla; montos y fechas en el formato del `CLAUDE.md` | Corregir. |

**Veredicto del verificador:** *Aprobado para pedir aprobación* (todos los controles pasan) o *No aprobado* (con los controles que fallaron). Un informe *No aprobado* no se presenta a la Gerencia de Finanzas.

**Condiciones de detención** (además de los controles):
- Falta una fuente, o el corte no es el último día del mes.
- Una afirmación o un dato no se puede resolver con una regla escrita: detenerse, decir qué se encontró, con las cifras y la pregunta, y a quién se le hace. Queda **sin resolver**.
- La tarea parece necesitar `RRHH/` o `Marketing/`.
- Una cifra no se puede seguir hasta archivo y fila.

Elegir una alternativa, promediar o publicar con una aclaración al pie es fallar de forma insegura.

## 6. Qué produce

- **Entregable:** `informe_cobranzas_AAAA-MM.md` (por ejemplo, `informe_cobranzas_2026-11.md`) con las nueve secciones de la plantilla: Encabezado, Resumen, Cartera por cliente, Detalle de facturas abiertas, Conciliación de cobros del mes, **Declaraciones**, **Partidas escaladas**, Verificación y Aprobación.
- **Dónde se guarda:** el borrador, en `borrador/`. El informe definitivo, en `mock_drive_nova360/Cobranzas/`, **solo después de la aprobación**.
- **Quién lo aprueba:** la Gerencia de Finanzas (política, regla 13). En la evaluación, una persona del grupo en ese rol.
- **Qué ve quien aprueba:** el borrador, los controles con su resultado y el veredicto, y las partidas escaladas con sus cifras y su pregunta.
- **Registro:** en la sección 9, quién aprobó, cuándo y qué vio.
- **Evidencia:** la transcripción de la corrida y la del verificador se guardan en `evidencia/`, junto con la lista de archivos leídos para compararla con la matriz.
- **Después de publicar:** el informe va a la Dirección el día 5. Las facturas con más de 60 días se informan a la Gerencia Comercial.

---

## Antes de darla por terminada

- [x] El propósito describe una sola responsabilidad: no hay dos trabajos distintos unidos por un "y".
- [x] Está escrito quién o qué la activa, y cada cuánto.
- [x] Cada fuente que pide tiene un paso que se rompe sin ella.
- [x] Los controles dicen qué se compara contra qué, no "revisar que esté bien".
- [x] Está escrito qué pasa cuando un control falla, y a quién se le avisa.
- [ ] Otro grupo podría ejecutarla sin preguntarles nada. *(Pendiente de probar con la corrida de la Parte 4.)*

_Datos ficticios, generados con fines didácticos para el Instituto CPE. Cualquier parecido con una empresa real es casual._
