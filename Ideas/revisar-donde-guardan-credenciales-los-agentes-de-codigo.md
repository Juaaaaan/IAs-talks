---
type: Idea
title: "Revisar dónde guardan credenciales los agentes de código y quién puede leerlas"
description: "Inventariar, en un equipo de prueba propio, dónde guardan sus credenciales Claude Code, Codex y Gemini CLI y con qué permisos, y convertirlo en una lista de comprobación."
tags: [idea, no-web, seguridad, agentes-de-codigo, checklist]
related: [charla-15-seguridad, charla-20-el-ejecutor-abierto]
estado: idea
problema: "Los agentes de código guardan credenciales en el equipo del desarrollador y no sabemos qué las expone ni cómo revisarlo; una lista de comprobación serviría al equipo."
coste: tarde
fuente: "Informe sobre explotación del fallo CVE-2026-140097 de Vite (Lupovis, vía The Hacker News y AI Weekly 15-12-2026): https://aiweekly.co/ai-news-today/edition/2026-12-15"
veredicto: pendiente
motivo-descarte: ""
timestamp: "2026-12-20"
actualizado: "2026-12-20"
---

# Revisar dónde guardan credenciales los agentes de código y quién puede leerlas

## Problema que resuelve

Según un informe reciente, atacantes buscan credenciales de agentes de código en las máquinas de desarrolladores tras explotar una herramienta de desarrollo. No sabemos, para nuestro equipo, dónde viven esas credenciales, con qué permisos de fichero ni qué ocurre si se roban.

---

## Cómo la probaría (y qué contaría como "real")

En un equipo de prueba propio, localizar los ficheros y almacenes de credenciales de cada agente, comprobar sus permisos y cuánto duran los tokens, y escribir una lista corta de comprobación y de pasos si hay que revocar.

- **Real** si en una tarde sale una lista aplicable que el equipo pueda usar sin ayuda.
- **Humo** si cada herramienta lo hace tan distinto que la lista no se puede generalizar, o si la información que hay es insuficiente.

Solo en un equipo propio, sin simular ataques sobre sistemas ajenos.

---

## Coste de probarla

Una tarde, con acceso a los agentes ya instalados.

---

## Fuente

- [AI Weekly, 15-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-15) — resume el informe. La explotación la describe Lupovis; no está confirmada de forma independiente y no he leído el aviso del propio fallo.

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

Recurso de seguridad práctico; posible material para el tramo «Publicar» o «Mantener» del ciclo.
