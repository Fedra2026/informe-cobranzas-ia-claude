# Informe mensual de cobranzas con IA (Claude Cowork)

Trabajo final del curso **Herramientas de IA para la productividad** · Instituto CPE · 2026

**Autoras:** Carolina Ortiz y Fedra Vaz (Grupo GP772)

> **Datos ficticios.** Nova360 es una empresa uruguaya inventada para el curso. Ninguna cifra, cliente ni archivo corresponde a una empresa real.

## De qué trata

En Nova360, una persona de Finanzas armaba a mano el informe mensual de cobranzas y cada mes se le escapaba algo distinto. Este trabajo convierte ese informe en un **procedimiento repetible**, que puede ejecutar alguien que no lo diseñó, usando Claude Cowork como asistente.

El informe muestra la cartera abierta por cliente y por tramo de atraso, concilia los cobros del mes y deja separadas las partidas que debe resolver la Gerencia de Finanzas.

## Qué incluye

| Carpeta o archivo | Contenido |
|---|---|
| `CLAUDE.md` | Reglas de trabajo del proyecto: alcance, moneda y formato, identificación de clientes, permisos, aprobación, datos faltantes y trazabilidad. |
| `skills/informe-cobranzas/` | Skill con el procedimiento paso a paso (12 pasos) y la plantilla del informe. |
| `matriz_permisos.xlsx` | Matriz de permisos: qué carpetas se leen, cuáles se escriben y cuáles están prohibidas. |
| `Cobranzas/` | Informe de cobranzas de noviembre de 2026. |
| `verificacion.md` | Verificación del informe antes de pasar a aprobación. |
| `herramienta/` | Tablero de cartera (HTML), su ficha de producto, las pruebas de aceptación y una captura de pantalla. |
| `GP772_CarolinaOrtiz_FedraVaz_ReflexionParte7.md` | Reflexión final sobre los límites del sistema y qué haría falta para usarlo en una empresa real. |

## Cómo funciona

1. **Reglas escritas.** Las reglas del informe (plazos, vencimientos, tramos) están en una política de cobranzas. Las reglas generales de trabajo están en `CLAUDE.md`.
2. **Procedimiento en una Skill.** El informe se arma siguiendo los pasos de `informe-cobranzas`: depurar facturas, calcular vencimientos y tramos, aplicar notas de crédito y conciliar cobros.
3. **Trazabilidad.** Toda cifra se calcula con código ejecutado y se puede seguir hasta el archivo y la fila de origen.
4. **Declarar o escalar.** Si una regla escrita resuelve un caso, se aplica y se declara en el informe. Si ninguna regla lo resuelve, se detiene y se escala a la Gerencia de Finanzas, sin estimar ni completar datos.
5. **Permisos mínimos.** Todo es de solo lectura por defecto. Solo se escribe el informe del mes, y únicamente después de la aprobación humana.
6. **Verificación y aprobación.** El informe se verifica y se aprueba antes de publicarse.

## Tablero de cartera

Una herramienta de solo lectura que toma dos secciones del informe ya aprobado y muestra, para cada cliente con saldo abierto:

- cuánto debe y cuánto tiene vencido,
- en qué tramo está y qué acción manda la política,
- si tiene una partida escalada o un acuerdo pendiente de confirmación.

Con el informe de noviembre de 2026 muestra 12 clientes. Tiene filtros por vendedor, tramo y partidas, y se detiene sin mostrar cifras si el informe no está aprobado o si los totales no cierran. Las pruebas de aceptación están en `herramienta/`.

## Límites (según la reflexión final)

- Los permisos dependen de que el asistente los cumpla: no hay un bloqueo técnico, y se comprueba después, revisando lo que hizo.
- El cálculo no es determinista: el asistente escribe los scripts en cada corrida, así que su lógica no está versionada ni testeada.
- El verificador no es independiente: es el mismo modelo haciendo una segunda pasada.
- Se probó con pocos datos (12 clientes y un solo mes). Faltaría probar con mayor volumen, pagos parciales, otras monedas, IVA y notas de crédito parciales.
- Para una empresa real haría falta una fuente de datos conectada, cálculo en código versionado con pruebas automáticas, permisos reales y una aprobación con roles separados.

## Herramientas

Claude Cowork (Skills, instrucciones de proyecto y artefactos) · Markdown · HTML · Excel
