# Despido y extinción del contrato de trabajo — Comunicaciones y cartas y Contratos y pactos

> Plugin `formularios-despidos-comunicaciones-y-contratos` · **28 formularios** · normativa revisada el 25-11-2026 · requiere Jurisprudenciator

## Para qué sirve

Para la extinción del contrato: carta de despido disciplinario y objetivo, finiquito, dimisión y baja voluntaria, fin de contratos temporales, extinción a instancia del trabajador (art. 50 ET), acuerdos transaccionales y demandas por despido (nulo, improcedente, de representantes).

Esta parte reúne: **Comunicaciones y cartas y Contratos y pactos**.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el documento en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del documento (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el documento con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/formularios-despidos-comunicaciones-y-contratos:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de usarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/formularios-despidos-comunicaciones-y-contratos
/plugin install formularios-despidos-comunicaciones-y-contratos@formularios-despidos-comunicaciones-y-contratos
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/formularios-despidos-comunicaciones-y-contratos`.

## Otras partes de esta colección

Los formularios de «Despido y extinción del contrato de trabajo» están repartidos en varios plugins. Instala los que necesites:

- [formularios-despidos](https://github.com/DerechoVirtual/formularios-despidos): Demandas y solicitudes y Escritos de trámite

## Formularios

Este plugin trae 28 formularios. La lista completa, con el código y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/formularios-despidos-comunicaciones-y-contratos:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
