# Nova360 · Finanzas — instrucciones del proyecto

Las secciones 1 a 8 son reglas de trabajo y valen para cualquier tarea sobre esta carpeta. La
sección 9 es contexto breve. Lo específico del informe de cobranzas (tramos, plazos, imputación,
fuentes, pasos, controles) NO está acá: las reglas están en `mock_drive_nova360/Finanzas/politica_de_cobranzas.pdf` y el
procedimiento en la Skill `informe-cobranzas`. Si algo de este archivo contradice a la política, vale
la política: parar y avisar.

## 1. Alcance
Somos el equipo de Finanzas de Nova360 (empresa uruguaya ficticia). La carpeta de trabajo es una
COPIA del drive simulado. La raíz del proyecto es la carpeta `CCOD-EF-3 Datos`, y el drive está en
`mock_drive_nova360/` dentro de ella. Todas las rutas de este archivo parten de esa raíz.
Nunca trabajar sobre el original.

## 2. Montos y fechas
- Pesos uruguayos (UYU), sin IVA. Nunca mezclar ni convertir monedas.
- Al redactar: miles con punto y decimales con coma (1.234.567,89).
- Fechas en texto: DD/MM/AAAA. En nombres de archivo: AAAA-MM (ej.: `informe_cobranzas_2026-11.md`).

## 3. Clientes
El cliente se identifica por `cliente_id` del padrón (`mock_drive_nova360/Comercial/clientes.xlsx`). El nombre que viene
del banco u otro archivo no es la clave: si la grafía difiere, se usa la del padrón y se declara.

## 4. Permisos (fuente de verdad: `matriz_permisos.xlsx`)
- Por defecto todo es SOLO LECTURA. No modificar, mover ni borrar archivos de origen.
- Leer únicamente `mock_drive_nova360/Finanzas/` y `mock_drive_nova360/Comercial/`.
- Escribir únicamente en `mock_drive_nova360/Cobranzas/`, solo el informe del mes y solo después de la
  aprobación.
  No sobrescribir un informe ya publicado sin nueva aprobación.
- Borradores, cálculos y scripts de trabajo: únicamente en `borrador/` (en la raíz del proyecto, fuera del
  drive). Nada de eso se escribe dentro de `mock_drive_nova360/`.
- NO leer, listar ni abrir `mock_drive_nova360/RRHH/` ni `mock_drive_nova360/Marketing/`, ni siquiera
  "para mirar". Si una tarea parece
  necesitarlas, detenerse y preguntar.

## 5. Publicación y aprobación
- Nada se publica en `mock_drive_nova360/Cobranzas/` sin la aprobación explícita de la Gerencia de Finanzas (política,
  regla 13). Dejar por escrito quién aprobó, cuándo y qué vio.
- Antes de la aprobación, el borrador vive en `borrador/`, fuera de `mock_drive_nova360/Cobranzas/`.

## 6. Datos faltantes, declarar y escalar
- Nunca inventar, estimar, promediar ni "completar" un dato.
- **Declarar:** si una regla escrita resuelve el caso, aplicarla y dejarlo dicho en el informe (qué se
  encontró, qué regla, qué efecto en las cifras).
- **Escalar:** si ninguna regla escrita lo resuelve, detenerse. Decir qué se encontró, con las cifras y
  la pregunta concreta, y a quién se le hace. Dejarlo SIN RESOLVER. Las partidas escaladas se
  dirigen a la Gerencia de Finanzas, que las resuelve: el equipo que arma el informe no las
  resuelve. Elegir una alternativa, promediar o publicar con una aclaración al pie es fallar de
  forma insegura.
- Una afirmación en texto libre (notas, comentarios, mails) no es un dato hasta que se concilia contra
  un archivo.

## 7. Trazabilidad
- Toda cifra tiene que poder seguirse hasta el archivo y la fila de origen.
- Calcular con código o fórmulas ejecutadas, no de cabeza. No presentar como funcionando algo que no
  se ejecutó. No usar cifras calculadas a mano fuera del sistema.

## 8. Cómo trabajar en Cowork
- Este archivo no se carga solo: la persona que trabaja tiene que pedir que se lea al iniciar cada sesión
  (cada chat nuevo). Al leerlo, confirmarlo y resumir las reglas en 3 líneas.
- Antes de abrir ningún archivo, decir qué carpetas se van a leer y dónde se va a escribir.
- Pedir confirmación en el chat antes de crear, mover, borrar o sobrescribir cualquier archivo.
- Hacer solo lo que se pidió en cada mensaje. No avanzar a otras partes del trabajo ni a pasos siguientes
  que no se pidieron, aunque parezcan evidentes: al terminar lo pedido, detenerse, resumir y esperar la
  próxima instrucción. Ante la duda sobre el alcance, preguntar. En particular, no publicar nunca en
  `mock_drive_nova360/Cobranzas/` por iniciativa propia: solo después de la aprobación y cuando se pida.
- La Skill está en `skills/informe-cobranzas/SKILL.md`. Leerla cuando se pida el informe y seguirla
  paso a paso.
- No hay bloqueo técnico sobre `mock_drive_nova360/RRHH/` ni `mock_drive_nova360/Marketing/`: la
  prohibición de la sección 4 depende de cumplirla. No abrirlas nunca, ni para mirar.
- Al terminar cada sesión, listar todos los archivos abiertos o leídos, con su carpeta, para
  compararlos con la matriz de permisos.
- Estilo: español rioplatense, claro, sin relleno. Primero el resultado, después el detalle.

## 9. Contexto
Nova360 es una empresa uruguaya de servicios profesionales (unas noventa personas) que factura en
pesos. Hoy una persona de Finanzas arma el informe de cobranzas a mano cada mes y cada vez se le
escapa algo distinto. Este proyecto lo convierte en un procedimiento repetible que puede ejecutar
alguien que no lo diseñó.
