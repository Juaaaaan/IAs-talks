---
type: Idea
title: "Probar varios agentes sobre un único modelo local pequeño"
description: "Reproducir con un modelo abierto local el patrón del prototipo Gembassy (cinco agentes sobre un solo modelo Gemma) para una demo de ejecutor abierto sin enviar datos fuera."
tags: [idea, no-web, modelos-abiertos, local, agentes]
related: [charla-20-el-ejecutor-abierto, charla-15-seguridad]
estado: idea
problema: "Hay equipos que no pueden enviar datos a un servicio externo; una demo con modelo local mostraría una alternativa realista y sin coste por uso."
coste: tarde
fuente: "Prototipo Gembassy de Ben Miles (GitHub), según AI Weekly 10-12-2026: https://aiweekly.co/ai-news-today/edition/2026-12-10"
veredicto: pendiente
motivo-descarte: ""
timestamp: "2026-12-20"
actualizado: "2026-12-20"
---

# Probar varios agentes sobre un único modelo local pequeño

## Problema que resuelve

Para quien trabaja con datos que no pueden salir de la empresa, el ejecutor abierto de la charla 20 necesita un modelo que corra en local. Falta una demostración de que varios agentes pueden compartir un modelo pequeño con latencia razonable.

---

## Cómo la probaría (y qué contaría como "real")

Montar dos o tres agentes sencillos (por ejemplo, clasificar y resumir pedidos de RCA) sobre un modelo abierto pequeño ejecutado en local y medir tiempo de respuesta y memoria.

- **Real** si responde con una latencia aceptable para una demo y la calidad basta para la tarea elegida.
- **Humo** si necesita un equipo que no tenemos o si la calidad no sirve ni para tareas simples.

---

## Coste de probarla

Una tarde. Hace falta saber con qué equipo se probaría; no lo he confirmado. Las cifras del prototipo (respuestas en torno a un segundo y 3,5–3,9 GB de memoria con un Apple M5 Pro) son autodeclaradas y no extrapolan a otras máquinas.

---

## Fuente

- [AI Weekly, 10-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-10) — recoge el prototipo, publicado en GitHub como proyecto personal. No he revisado el repositorio.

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

Demo de apoyo a [[charla-20-el-ejecutor-abierto]] o recurso sobre ejecución local.
