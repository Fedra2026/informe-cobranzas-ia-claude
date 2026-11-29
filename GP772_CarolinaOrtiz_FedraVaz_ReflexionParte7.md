# Reflexión — El informe de cobranzas de Nova360

**Grupo:** Grupo772_Equipo_Carolina Ortiz_FedraVaz · Parte 7 · Datos ficticios (Instituto CPE)

## Conclusión

El sistema que construimos sirve como **procedimiento y control**: reglas escritas, declarar lo que resuelve la política, escalar lo que no, trazabilidad a archivo y fila, permisos mínimos y aprobación humana antes de publicar. No alcanza todavía como **infraestructura** para una empresa real. El valor está en el diseño de control; lo que falta es que esos controles los fuerce el sistema y no dependan de que el agente los cumpla.

## Límites y riesgos

1. **Permisos por cumplimiento, no por bloqueo.** En Cowork no hay bloqueo técnico sobre `RRHH/` ni `Marketing/`: la prohibición depende de que el agente no los abra, y se comprueba después, revisando la transcripción. Es un control detectivo, no preventivo.
2. **El cálculo no es determinista.** El agente escribe los scripts en cada corrida (van a `borrador/`). La lógica no está versionada, revisada ni testeada: con los mismos archivos, dos corridas podrían implementar una regla de forma distinta.
3. **El verificador no es independiente.** Es el mismo modelo haciendo una segunda pasada con una lista de controles, así que los errores pueden repetirse. Además, quien actúa como Gerencia de Finanzas es un integrante del grupo: no hay segregación de funciones real.
4. **Arranque frágil.** El CLAUDE.md no se carga solo en Cowork: hay que pedir que se lea en cada chat nuevo. Si alguien lo olvida, el sistema corre sin reglas y no avisa.
5. **Datos chicos y estáticos.** Se probó sobre una copia en carpeta, con 12 clientes y un solo mes. No se probó con volumen, pagos parciales, multimoneda, IVA ni notas de crédito parciales, y con más volumen la cantidad de partidas escaladas puede saturar a la Gerencia.
6. **Confidencialidad y dependencia del proveedor.** Los datos de clientes y de finanzas pasan por un servicio en la nube: habría que evaluar contrato, retención y la Ley 18.331 de protección de datos personales. Además, un cambio de versión del modelo puede cambiar el comportamiento sin que nadie toque la Skill.

## Qué haría falta para usarlo de verdad

1. **Fuente de verdad conectada:** un ERP o sistema de facturación con cuentas a cobrar, aging nativo, conciliación bancaria y plazo por cliente en el maestro, en lugar de exports manuales en una carpeta.
2. **Cálculo en código versionado:** un pipeline programado (SQL o Python) con tests automáticos, que se revise una vez y se ejecute siempre igual. Los resultados quedan guardados y no se modifican.
3. **Permisos reales:** una cuenta de servicio de solo lectura con acceso únicamente a las vistas necesarias y registro de accesos, de modo que `RRHH` directamente no sea accesible.
4. **Consulta de saldos con control de acceso:** un tablero de BI con roles (cada vendedor ve sus clientes), con la fecha de corte a la vista y el saldo al cierre separado del saldo en línea.
5. **Aprobación en un workflow:** con usuario, fecha y versión aprobada, y con distinta persona preparando y aprobando.
6. **Claude como capa de apoyo, no como motor:** para proponer matches de cobros sin referencia (una persona confirma), preparar las partidas escaladas con cifras y pregunta, redactar el resumen y explicar variaciones, y hacer una revisión cruzada. Siempre con una persona validando antes de que algo afecte una cifra.

## Cierre

La regla para repartir el trabajo: lo que tiene una única respuesta correcta que debe repetirse siempre (tramos, saldos, totales) va en código determinista; lo que requiere leer, interpretar o priorizar, con validación humana, es donde Claude aporta. Eso es lo que el sistema de la evaluación ya hace bien como diseño y lo que habría que llevar a una infraestructura que lo fuerce.
