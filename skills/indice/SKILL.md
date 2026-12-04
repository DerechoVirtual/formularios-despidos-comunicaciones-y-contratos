---
name: indice
description: "Índice de los 28 formularios de Despido y extinción del contrato de trabajo — Comunicaciones y cartas y Contratos y pactos. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Despido y extinción del contrato de trabajo — Comunicaciones y cartas y Contratos y pactos: índice de formularios

> Plugin `formularios-despidos-comunicaciones-y-contratos` · 28 formularios · normativa revisada el 25-11-2026.

## Qué es

Para la extinción del contrato: carta de despido disciplinario y objetivo, finiquito, dimisión y baja voluntaria, fin de contratos temporales, extinción a instancia del trabajador (art. 50 ET), acuerdos transaccionales y demandas por despido (nulo, improcedente, de representantes).

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-despidos-comunicaciones-y-contratos:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-despidos`: Demandas y solicitudes y Escritos de trámite

### Contratos, pactos y cláusulas (3)

| Código | Formulario | Skill |
|---|---|---|
| LAB-0501 | Acuerdo de empresa y trabajador para extinguir el contrato de mutuo acuerdo | `acuerdo-empresa-trabajador-extinguir-contrato-mutuo-lab-0501` |
| LAB-0511 | Acuerdo que suspende cautelarmente los derechos del socio trabajador hasta que su baja sea ejecutiva | `acuerdo-suspende-cautelarmente-derechos-socio-lab-0511` |
| LAB-0512 | Acuerdo del consejo rector que califica como justificada la baja de un socio trabajador | `acuerdo-consejo-rector-califica-como-justificada-baja-lab-0512` |
### Comunicaciones, requerimientos y cartas (25)

| Código | Formulario | Skill |
|---|---|---|
| LAB-0430 | Aviso de audiencia previa al despido disciplinario | `aviso-audiencia-previa-despido-disciplinario-lab-0430` |
| LAB-0448 | Aviso al trabajador del fin de la excedencia | `aviso-trabajador-fin-excedencia-lab-0448` |
| LAB-0486 | Carta del trabajador que denuncia su contrato temporal para extinguirlo a su vencimiento | `carta-trabajador-denuncia-contrato-temporal-lab-0486` |
| LAB-0489 | Carta de despido disciplinario a un trabajador no afiliado que reconoce la improcedencia | `carta-despido-disciplinario-trabajador-no-afiliado-lab-0489` |
| LAB-0490 | Carta de la empresa que denuncia el contrato temporal para extinguirlo a su vencimiento | `carta-empresa-denuncia-contrato-temporal-extinguirlo-lab-0490` |
| LAB-0491 | Carta de despido disciplinario a un trabajador no afiliado a ningún sindicato | `carta-despido-disciplinario-trabajador-no-afiliado-lab-0491` |
| LAB-0492 | Carta de despido objetivo por ineptitud sobrevenida al perder la titulación necesaria | `carta-despido-objetivo-ineptitud-sobrevenida-perder-lab-0492` |
| LAB-0493 | Carta de despido objetivo por insuficiencia de consignación presupuestaria | `carta-despido-objetivo-insuficiencia-consignacion-lab-0493` |
| LAB-0502 | Carta que extingue el contrato por incapacidad permanente o gran incapacidad del trabajador | `carta-extingue-contrato-incapacidad-permanente-gran-lab-0502` |
| LAB-0503 | Carta que resuelve el contrato por una causa válidamente pactada en él | `carta-resuelve-contrato-causa-validamente-pactada-lab-0503` |
| LAB-0507 | Comunicación del fin del contrato de duración determinada de una persona artista | `comunicacion-fin-contrato-duracion-determinada-persona-lab-0507` |
| LAB-0509 | Requerimiento al extrabajador para que devuelva los equipos y enseres de la empresa | `requerimiento-extrabajador-devuelva-equipos-enseres-lab-0509` |
| LAB-0510 | Comunicación de baja obligatoria del socio trabajador por perder los requisitos de admisión | `comunicacion-baja-obligatoria-socio-trabajador-perder-lab-0510` |
| LAB-0515 | Reclamación previa de la empresa al Estado por los salarios de tramitación abonados | `reclamacion-previa-empresa-estado-salarios-tramitacion-lab-0515` |
| LAB-0516 | Carta de la empresa que comunica al trabajador que opta por readmitirle | `carta-empresa-comunica-trabajador-opta-readmitirle-lab-0516` |
| LAB-0519 | Carta de la empresa que extingue el contrato durante el periodo de prueba | `carta-empresa-extingue-contrato-durante-periodo-prueba-lab-0519` |
| LAB-0520 | Carta del trabajador que extingue el contrato durante el periodo de prueba | `carta-trabajador-extingue-contrato-durante-periodo-lab-0520` |
| LAB-0521 | Carta de extinción del contrato por no alcanzar el rendimiento pactado | `carta-extincion-contrato-no-alcanzar-rendimiento-lab-0521` |
| LAB-0522 | Comunicación al trabajador de la fecha de reincorporación tras optar la empresa por readmitirle | `comunicacion-trabajador-fecha-reincorporacion-tras-lab-0522` |
| LAB-0523 | Carta de la empresa que denuncia el contrato temporal con quince días de preaviso | `carta-empresa-denuncia-contrato-temporal-quince-dias-lab-0523` |
| LAB-0524 | Carta de la empresa que denuncia el contrato temporal sin preaviso, indemnizando los días omitidos | `carta-empresa-denuncia-contrato-temporal-sin-preaviso-lab-0524` |
| LAB-0525 | Comunicación de la extinción del contrato por cumplirse la condición resolutoria | `comunicacion-extincion-contrato-cumplirse-condicion-lab-0525` |
| LAB-0526 | Comunicación a la empresa del cese del trabajador por jubilación, incapacidad o fallecimiento | `comunicacion-empresa-cese-trabajador-jubilacion-lab-0526` |
| LAB-0527 | Aviso al empresario de que se pedirá la resolución judicial del contrato por sus incumplimientos | `aviso-empresario-pedira-resolucion-judicial-contrato-lab-0527` |
| LAB-0529 | Carta de despido disciplinario a un representante legal de los trabajadores | `carta-despido-disciplinario-representante-legal-lab-0529` |
