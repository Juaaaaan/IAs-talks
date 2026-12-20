---
type: Idea
title: "Montar una evaluación propia de modelos con tareas reales de RCA"
description: "Crear un conjunto pequeño de tareas de RCA con criterio de acierto escrito para comparar modelos por nuestro trabajo en vez de por rankings públicos."
tags: [idea, no-web, evaluacion, elegir-modelo]
related: [charla-17-elegir-ia, charla-23-comprobar-antes-de-construir]
estado: idea
problema: "Elegimos modelo por rankings públicos que, según críticas recientes, pueden estar mal construidos; no sabemos cuál rinde mejor en nuestras tareas."
coste: dias
fuente: "Artículo de opinión de Hamel Husain sobre benchmarks, según AI Weekly 18-12-2026: https://aiweekly.co/ai-news-today/edition/2026-12-18"
veredicto: pendiente
motivo-descarte: ""
timestamp: "2026-12-20"
actualizado: "2026-12-20"
---

# Montar una evaluación propia de modelos con tareas reales de RCA

## Problema que resuelve

La charla 17 enseña a elegir herramienta, modelo y modo según la tarea, pero no damos una forma concreta de medirlo. Un conjunto pequeño de tareas propias con criterio de acierto previo permitiría decidir con datos.

---

## Cómo la probaría (y qué contaría como "real")

Escribir de 8 a 10 tareas de RCA (por ejemplo, un cambio de código, una validación, una redacción) con un criterio de aprobado escrito de antemano; pasarlas por dos o tres modelos y comparar acierto y coste.

- **Real** si el resultado cambia una decisión (por ejemplo, un modelo más barato basta para cierto tipo de tarea).
- **Humo** si el ruido entre ejecuciones es mayor que la diferencia entre modelos.

---

## Coste de probarla

Unos días: redactar las tareas y los criterios, ejecutarlas varias veces y anotar costes. Requiere acceso a los modelos que se comparen.

---

## Fuente

- [AI Weekly, 18-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-18) — resume la crítica. Es una opinión; la auditoría de 20 benchmarks que cita la conozco solo de segunda mano.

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

Demo o recurso para [[charla-17-elegir-ia]].
