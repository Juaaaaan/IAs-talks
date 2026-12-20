---
type: Idea
title: "Probar Claude Ship contra nuestro reviewer con RDD en PRs de RCA"
description: "Comparar los agentes de Claude Ship (Code Review, PR Steward, Claude Approvals) con el reviewer agent con RDD de la charla 24 sobre las mismas pull requests de RCA."
tags: [idea, no-web, ai-code-review, rdd, revision]
related: [charla-24-comprobar-despues-de-construir, ai-code-review, rdd]
estado: idea
problema: "El reviewer con RDD de la charla 24 funciona pero es artesanal; si una herramienta lo da hecho (revisión, correcciones y decisión de fusión) podría ahorrar trabajo a equipos que quieran aplicarlo."
coste: tarde
fuente: "Claude Ship, beta (23-11-2026), según 9to5Mac vía AI Weekly 24-11-2026: https://aiweekly.co/ai-news-today/edition/2026-11-24"
veredicto: pendiente
motivo-descarte: ""
timestamp: "2026-12-20"
actualizado: "2026-12-20"
---

# Probar Claude Ship contra nuestro reviewer con RDD en PRs de RCA

## Problema que resuelve

La charla 24 enseñó a revisar con evidencia proporcional al riesgo (candidato congelado, receipt, lentes 4R), pero el reviewer que usamos está montado a mano. Quien quiera aplicar la idea en su equipo necesita algo más listo para usar. Frecuencia: cada pull request.

---

## Cómo la probaría (y qué contaría como "real")

Abrir dos PR de RCA como las de la charla (una trivial, una con riesgo) y pasar cada una por Claude Ship en una sesión aparte. Comparar con los receipts que ya tenemos.

- **Real** si distingue por sí solo la PR de bajo riesgo de la de alto, deja evidencia legible (qué comprobó y qué no) y respeta que decida un humano en lo que corresponda.
- **Humo** si aprueba o rechaza sin dejar rastro comprobable, o si decide la fusión sin criterio de riesgo.

---

## Coste de probarla

Una tarde, si la beta está disponible en nuestro plan. Primer paso: comprobar la disponibilidad; no sé si lo está. Hace falta un repositorio de prueba con las dos PR.

---

## Fuente

- [AI Weekly, 24-11-2026](https://aiweekly.co/ai-news-today/edition/2026-11-24) — resume el lanzamiento (agente de revisión, de gestión de PR y de aprobación). Capacidades según Anthropic; beta. No he leído el anuncio original.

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

Recurso o demo complementaria a [[charla-24-comprobar-despues-de-construir]].
