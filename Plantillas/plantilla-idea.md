---
type: Idea
title: "Título corto — qué se quiere probar"
description: "Qué es la idea y para qué serviría, en una frase"
tags: [idea, no-web]
related: []
estado: idea
problema: "Qué problema concreto resuelve y para quién"
coste: tarde
fuente: "URL, charla o persona de donde sale"
veredicto: pendiente
motivo-descarte: ""
timestamp: "YYYY-MM-DD"
actualizado: "YYYY-MM-DD"
---

<!--
VALORES DE LOS CAMPOS
- estado:   idea | probando | descartada | hecha
- coste:    tarde (≤ una tarde) | dias | semanas
- veredicto: pendiente | real | humo
- motivo-descarte: obligatorio si estado = descartada; vacío en el resto
- tags: `no-web` mantiene la nota fuera de la Biblioteca de la web. Quitarla solo al
  promover la idea a Concepto/Charla y solo si debe ser pública.
- related: array simple de slugs, sin corchetes: related: [a, b]

CAPTURA RÁPIDA (bandeja): bastan título, problema y fuente. El resto se rellena al probarla.

CAMBIO DE ESTADO (3 pasos): 1) mover el fichero a su carpeta (Ideas/, Ideas/Probando/,
Ideas/Descartadas/), 2) actualizar `estado` y `actualizado`, 3) actualizar la fila de
[[indice-ideas]]. Una idea `hecha` se queda en Probando/ con veredicto real.
-->

# Título corto — qué se quiere probar

## Problema que resuelve

Qué duele hoy, a quién y con qué frecuencia.

---

## Cómo la probaría (y qué contaría como "real")

Prueba mínima y criterio de éxito escrito ANTES de probar. Ejemplo: "si en una tarde
consigo X con datos reales, es real; si necesita Y para funcionar, es humo".

---

## Coste de probarla

Una tarde o más: qué hace falta (cuentas, licencias, datos, personas) y cuánto tiempo.

---

## Fuente

- [Título](url) — dónde se vio, fecha y por qué es fiable (o no)

---

## Registro de la prueba

- YYYY-MM-DD — qué se hizo y qué pasó

---

## Veredicto

**real** o **humo**, con la evidencia que lo sostiene. Mientras no se pruebe: pendiente.

---

## Por qué se descartó

Solo si `estado: descartada`. Motivo concreto (no sirve, ya existe algo mejor, coste
desproporcionado, riesgo, no encaja con la audiencia…) y qué haría falta para reabrirla.

---

## Si es real: dónde acaba

Concepto, demo, recurso o charla en que se convierte, con enlace: [[nota-destino]].
