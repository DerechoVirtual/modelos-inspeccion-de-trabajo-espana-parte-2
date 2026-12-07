---
name: indice
description: "Índice de los 19 formularios (parte 2 de 3) de inspección de trabajo y sanciones (actas de infracción, alegaciones, recurso de alzada, requerimientos, LISOS, RD 928/1998). Úsala cuando el usuario pida un escrito de esta materia y no esté claro qué formulario usar: elige la skill del formulario adecuado. Requiere Jurisprudenciator."
---

# Inspección de Trabajo y sanciones: índice de formularios (parte 2 de 3)

## Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Convenio colectivo aplicable** (salario, jornada, categorías, faltas y sanciones) → `buscar_convenio` → `leer_convenio`; si sigue vigente o está denunciado, `vigencia_convenio`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

## Cómo elegir

Busca por tipo de documento y título. Cada formulario es una skill de este plugin (`/modelos-inspeccion-de-trabajo-espana-parte-2:<skill>`). Si dudas entre dos, elige el más reciente o el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md`.

**Este plugin es la parte 2 de 3** de «Alegaciones y recursos ante la Inspección de Trabajo · España». Aquí están: Recursos (parte), Escritos y solicitudes (parte). Si el formulario que se necesita no aparece en este índice, está en otra parte: `modelos-inspeccion-de-trabajo-espana` (Demandas, papeletas y reclamaciones previas, Recursos (parte)); `modelos-inspeccion-de-trabajo-espana-parte-3` (Escritos y solicitudes (parte), Documentos, certificados y modelos oficiales). En ese caso, dilo al usuario y pídele que active o instale esa parte; no improvises el escrito sin su formulario.

## Cómo usar el formulario elegido

Invoca su skill. Si esa skill no aparece en tu lista de skills disponibles (puede pasar cuando hay muchas skills instaladas), lee directamente su fichero `SKILL.md`: está en `skills/<skill>/SKILL.md` dentro de este plugin, en la carpeta hermana de la de esta skill `indice` (`../<skill>/SKILL.md`). Síguelo igual que si la hubieras invocado, con el «Texto del formulario» que lleva al final y el `marco.md` de esta skill `indice`.

## Recursos (8)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 287 | Alzada contra sanción a trabajadores | 2017 | `alzada-contra-sancion-trabajadores-287` |
| 291 | Alzada contra sanción en materia de empleo y fomento del empleo | 2017 | `alzada-contra-sancion-materia-empleo-fomento-empleo-291` |
| 293 | Alzada contra sanción de la Inspección por prevención de riesgos | 2017 | `alzada-contra-sancion-inspeccion-prevencion-riesgos-293` |
| 295 | Alzada contra sanción por actividad transnacional de empresas de trabajo temporal | 2017 | `alzada-contra-sancion-actividad-transnacional-empresas-295` |
| 297 | Alzada contra sanción por incumplir las normas sobre desplazamiento de trabajadores a España | 2017 | `alzada-contra-sancion-incumplir-normas-sobre-297` |
| 298 | Alzada contra sanción por información y consulta en sociedades anónimas y cooperativas europeas | 2017 | `alzada-contra-sancion-informacion-consulta-sociedades-298` |
| 301 | Alzada contra sanción por información y consulta en empresas y grupos de dimensión comunitaria | 2017 | `alzada-contra-sancion-informacion-consulta-empresas-301` |
| 305 | Alzada contra sanción en materia de relaciones laborales individuales y colectivas | 2017 | `alzada-contra-sancion-materia-relaciones-laborales-305` |

## Escritos y solicitudes (11)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 30 | Pedir ampliación del plazo del requerimiento de la Inspección de Trabajo | 2024 | `pedir-ampliacion-plazo-requerimiento-inspeccion-trabajo-30` |
| 152 | Reconocer la responsabilidad y pagar voluntariamente la sanción de la Inspección | 2021 | `reconocer-responsabilidad-pagar-voluntariamente-sancion-152` |
| 221 | Autorización para representar ante la Inspección de Trabajo | 2019 | `autorizacion-representar-ante-inspeccion-trabajo-221` |
| 261 | Caducidad de las actuaciones de comprobación de la Inspección: alegaciones | 2017 | `caducidad-actuaciones-comprobacion-inspeccion-261` |
| 262 | Prescripción de infracciones: alegaciones | 2017 | `prescripcion-infracciones-alegaciones-262` |
| 266 | Concurrencia de sanciones: alegaciones | 2017 | `concurrencia-sanciones-alegaciones-266` |
| 272 | Alegaciones al acta de infracción de movimientos migratorios | 2017 | `alegaciones-acta-infraccion-movimientos-migratorios-272` |
| 273 | Alegaciones al acta de infracción de empresas colaboradoras en la gestión de la Seguridad Social | 2017 | `alegaciones-acta-infraccion-empresas-colaboradoras-273` |
| 274 | Alegaciones al acta de infracción muy grave por autorización de trabajo de extranjeros | 2017 | `alegaciones-acta-infraccion-muy-grave-autorizacion-274` |
| 275 | Alegaciones al acta de infracción en materia de cooperativas | 2017 | `alegaciones-acta-infraccion-materia-cooperativas-275` |
| 276 | Alegaciones al acta de infracción por obstrucción a la labor inspectora | 2017 | `alegaciones-acta-infraccion-obstruccion-labor-inspectora-276` |
