---
type: Idea
title: "Probar A2UI 1.0: que el agente devuelva un formulario en vez de texto"
description: "Hacer una prueba mínima del protocolo abierto A2UI de Google para que un agente responda con interfaz interactiva (formulario, tabla) en una demo de RCA."
tags: [idea, no-web, agentes, protocolos, demo]
related: [charla-20-el-ejecutor-abierto]
estado: idea
problema: "En las demos con agentes la salida es texto; para una audiencia no técnica, un formulario o una tabla interactiva sería más fácil de seguir."
coste: dias
fuente: "Google A2UI 1.0, según InfoQ vía AI Weekly 8-12-2026: https://aiweekly.co/ai-news-today/edition/2026-12-08"
veredicto: pendiente
motivo-descarte: ""
timestamp: "2026-12-20"
actualizado: "2026-12-20"
---

# Probar A2UI 1.0: que el agente devuelva un formulario en vez de texto

## Problema que resuelve

Las demos de agentes terminan en un bloque de texto. Una interfaz devuelta por el agente (por ejemplo, un formulario de pedido de RCA) enseñaría mejor qué hace el agente y daría pie a hablar de aprobaciones humanas.

---

## Cómo la probaría (y qué contaría como "real")

Con el SDK de TypeScript, que un agente devuelva un formulario simple que se renderice en una página de prueba y devuelva los datos al agente.

- **Real** si en un par de jornadas funciona de extremo a extremo con un caso mínimo y la documentación basta.
- **Humo** si requiere infraestructura que no tenemos o si el soporte es demasiado inmaduro para una demo fiable.

---

## Coste de probarla

Unos días: leer la especificación, montar el ejemplo con el SDK de TypeScript y renderizarlo. No hace falta cuenta de pago a priori.

---

## Fuente

- [AI Weekly, 8-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-08) — recoge la versión 1.0, con llamadas bidireccionales y SDK para Python, TypeScript y Dart. El titular menciona una integración con Jira, sin detalles. No he leído la especificación.

---

## Registro de la prueba

- Sin probar.

---

## Veredicto

Pendiente.

---

## Por qué se descartó

No aplica.

---

## Si es real: dónde acaba

Posible demo o concepto de nivel 4 (frontera); decidir al probarla.
