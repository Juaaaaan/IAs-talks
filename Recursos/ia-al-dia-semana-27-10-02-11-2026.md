---
type: Recurso
title: "IA al día — Semana del 27 de octubre al 2 de noviembre de 2026"
description: "Novedades de IA del 27 de octubre al 2 de noviembre de 2026: los agentes ya originan más del 40 % de las pull requests de GitHub según su informe Octoverse, Gemini 4 Carbon de Google con acceso limitado, un fallo de aislamiento entre clientes en Workers AI de Cloudflare, Android Studio admite agentes de terceros y Siri recuerda conversaciones en iOS 27.2."
tags: [recurso, ia-al-dia, novedades, digest-semanal, semana-27-10-2026]
related: [charla-24-comprobar-despues-de-construir, charla-15-seguridad, charla-20-el-ejecutor-abierto, charla-14-gobernanza]
timestamp: "2026-12-20"
---

# IA al día — Semana del 27 de octubre al 2 de noviembre de 2026

> Datos a fecha del 20-12-2026. Selección propia a partir de agregadores y, cuando ha sido posible, de la fuente original. Lo que es declaración de una empresa o información sin confirmar se marca como tal.

---

## 1. Los agentes ya originan más del 40 % de las pull requests, según GitHub

**Qué ha pasado.** En su informe Octoverse, GitHub afirma que los agentes de IA originaron más del 40 % de las pull requests (propuestas de cambio de código) de septiembre, frente al 17 % de marzo. Es una cifra de GitHub, sobre su propia plataforma, y no distingue cuántas de esas propuestas se aceptaron.

**Por qué te importa.** Si se produce más código, el cuello de botella pasa a ser comprobar que los cambios son aceptables. Es exactamente el planteamiento de la [[charla-24-comprobar-despues-de-construir]] (que se impartió esta misma semana, el 28 de octubre): la revisión proporcional al riesgo y el recibo con evidencia.

Fuente: GitHub Octoverse, tal como lo recoge [The Neuron, 29-10-2026](https://theneuron.ai/digest/everything-that-happened-in-ai-today-thursday-october-29-2026/).

---

## 2. Gemini 4 Carbon: Google lanza un modelo centrado en ciberseguridad con acceso limitado

**Qué ha pasado.** El 29 de octubre Google presentó Gemini 4 Carbon, orientado a tareas de ciberseguridad y con acceso restringido a través de un programa de acceso controlado. Los resultados de pruebas que acompañan al lanzamiento son de Google y no están verificados de forma independiente.

**Por qué te importa.** Es la segunda empresa que reserva su modelo más potente para organizaciones verificadas, algo que la audiencia ya ha visto con otros modelos de frontera. Para [[charla-17-elegir-ia]]: «el mejor modelo» puede no estar disponible para ti, y eso es una decisión del proveedor, no un fallo técnico.

Fuente: [The Neuron, 29-10-2026](https://theneuron.ai/digest/everything-that-happened-in-ai-today-thursday-october-29-2026/).

---

## 3. Cloudflare reconoce que su servicio Workers AI devolvió datos de otros usuarios

**Qué ha pasado.** Cloudflare publicó que un fallo de aislamiento entre clientes en su infraestructura de ejecución de modelos hizo que 155 respuestas de Workers AI con el modelo GLM-5.3 contuvieran datos de otros usuarios, entre el 27 de agosto y el 9 de septiembre. Afectó a peticiones de más de 681.280 tokens. Lo comunicó un investigador (Knostic) el 8 de septiembre y Cloudflare dice que no encontró indicios de explotación deliberada. Todo el relato procede de la propia Cloudflare.

**Por qué te importa.** Los modelos alojados en la nube comparten infraestructura; un error del proveedor puede mezclar datos de clientes distintos. Argumento concreto para decidir qué datos se pueden enviar a qué servicio ([[charla-14-gobernanza]], [[charla-15-seguridad]]).

Fuente: Cloudflare, vía [AI Weekly, 27-10-2026](https://aiweekly.co/ai-news-today/edition/2026-10-27).

---

## 4. Android Studio permite traer tu propio agente

**Qué ha pasado.** El 28 de octubre Android Studio anunció soporte para que el desarrollador use el agente de su elección dentro del entorno de desarrollo («Bring Your Own Agent»).

**Por qué te importa.** Es otra señal de que el entorno de trabajo y el agente se separan, la tesis de [[charla-20-el-ejecutor-abierto]]: la herramienta que escribe código ya no tiene por qué ser la del IDE.

Fuente: [The Neuron, 29-10-2026](https://theneuron.ai/digest/everything-that-happened-in-ai-today-thursday-october-29-2026/).

---

## 5. Siri recuerda conversaciones pasadas en iOS 27.2

**Qué ha pasado.** Apple lanzó iOS 27.2 el 26 de octubre con memoria de conversaciones anteriores en Siri, más idiomas (entre ellos español) y sugerencias de IA para Calendario y Recordatorios en Mensajes, según MacRumors.

**Por qué te importa.** Es una función de memoria en el móvil de la audiencia: conviene saber qué recuerda el asistente y cómo se borra, el mismo cuidado que con las memorias de los chatbots.

Fuente: MacRumors, vía [AI Weekly, 27-10-2026](https://aiweekly.co/ai-news-today/edition/2026-10-27).

---

## El hilo de la semana

Más IA produciendo trabajo (código, respuestas, recuerdos) implica más necesidad de comprobar y de saber dónde viven los datos. La semana de la charla de revisión trajo dos datos que lo apoyan: el volumen de código escrito por agentes y un fallo real de aislamiento en un servicio de modelos.

*Nota sobre las fuentes: son sobre todo agregadores (AI Weekly, The Neuron) que remiten a medios originales; las cifras concretas y las atribuciones conviene contrastarlas con la fuente primaria antes de usarlas en una charla. Las cifras de empresa son declaraciones de la propia empresa.*
