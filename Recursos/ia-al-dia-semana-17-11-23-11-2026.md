---
type: Recurso
title: "IA al día — Semana del 17 al 23 de noviembre de 2026"
description: "Novedades de IA del 17 al 23 de noviembre de 2026: Anthropic fija el precio de su salida a bolsa a 83 dólares por acción, Gemini 4 Neon, la polémica de Muse (Meta) y los mensajes de Signal, bancos que trasladan al cliente las pérdidas por agentes de IA, una supuesta prueba de que VP es distinto de VNP escrita por Claude y Claude Ship."
tags: [recurso, ia-al-dia, novedades, digest-semanal, semana-17-11-2026]
related: [charla-24-comprobar-despues-de-construir, charla-15-seguridad, charla-17-elegir-ia, charla-14-gobernanza]
timestamp: "2026-12-20"
---

# IA al día — Semana del 17 al 23 de noviembre de 2026

> Datos a fecha del 20-12-2026. Selección propia a partir de agregadores y, cuando ha sido posible, de la fuente original. Lo que es declaración de una empresa o información sin confirmar se marca como tal.

---

## 1. Anthropic fija el precio de su salida a bolsa

**Qué ha pasado.** La solicitud de registro fue declarada efectiva por la SEC el 18 de noviembre y Anthropic fijó el precio de la salida a bolsa en 83 dólares por acción, por encima del rango previsto, con un total de 980 millones de acciones; la propia empresa indicó que empezarían a cotizar en Nasdaq (símbolo ANT) el 19 de noviembre. Reuters cifra lo recaudado en unos 81.300 millones de dólares, lo que la convertiría en la mayor salida a bolsa de la historia por importe. La valoración depende de cómo se cuente: Renaissance Capital da 1,38 billones de dólares en base totalmente diluida y otros medios hablan de unos 1,5 billones. Esta nota no recoge la evolución de la cotización.

**Por qué te importa.** Para la audiencia, el dato útil es de contexto: uno de los grandes proveedores de IA pasa a ser una empresa cotizada, con obligación de informar de riesgos (de ahí las revelaciones de la semana del 20 de octubre).

Fuente: [Anthropic, nota de precio](https://www.anthropic.com/news/anthropic-prices-initial-public-offering) · [Renaissance Capital](https://www.renaissancecapital.com/IPO-Center/News/122776/anthropic-prices-upsized-ipo-at-83-above-the-range) · [Anadolu](https://aa.com.tr/en/science-technology/claude-maker-anthropic-prices-record-8134b-ipo-at-83-per-share/4129911) · [AI Weekly, 19-11-2026](https://aiweekly.co/ai-news-today/edition/2026-11-19).

---

## 2. Gemini 4 Neon

**Qué ha pasado.** El 18 de noviembre Google lanzó Gemini 4 Neon, a 3 dólares por millón de tokens de entrada y 15 de salida, con 1 millón de tokens de contexto y cuatro niveles de razonamiento. Google dice que ocupa el tercer puesto del índice de Artificial Analysis en el nivel de razonamiento más alto; es una afirmación de la empresa, sin comprobar aquí.

**Por qué te importa.** Para [[charla-17-elegir-ia]]: un modelo de gama alta de otro proveedor, con precio muy inferior al de los modelos más caros de la semana anterior. Muestra por qué la comparación debe hacerse por tarea y por coste, no por nombre.

Fuente: Google, vía [AI Weekly, 19-11-2026](https://aiweekly.co/ai-news-today/edition/2026-11-19).

---

## 3. Muse (Meta) y los mensajes de Signal

**Qué ha pasado.** Reuters publicó que Muse, el agente de Meta lanzado en septiembre, habría leído mensajes de Signal en Android a través de las notificaciones y mezclado datos entre cuentas, según conversaciones internas de empleados de Meta que habrían calificado el hecho de grave. Meta responde que el acceso a notificaciones o mensajes debe concederse de forma explícita y que son casos aislados. Importante: no se afirma que se rompiera el cifrado de Signal; una app con permiso de notificaciones ve lo que aparece en la notificación.

**Por qué te importa.** Es un caso práctico de permisos: un agente con acceso amplio al dispositivo ve mucho más de lo que el usuario piensa que le ha dado. Conecta con [[charla-15-seguridad]] y la regla de permisos mínimos.

Fuente: Ars Technica citando a Reuters, vía [AI Weekly, 19-11-2026](https://aiweekly.co/ai-news-today/edition/2026-11-19) · respuesta de Meta en [9to5Mac](https://9to5mac.com/2026/11/19/major-privacy-breaches-reported-in-muse-ai-including-bank-balances?extended-comments=1) y [TechGenyz](https://techgenyz.com/?p=358339).

---

## 4. Bancos trasladan al cliente las pérdidas por agentes de IA

**Qué ha pasado.** Citi, PNC y Citizens actualizaron sus condiciones para que las pérdidas causadas por agentes de IA de terceros recaigan en el titular de la cuenta, incluso si el agente es hackeado. Citi exime a sus propios agentes. JPMorgan y Bank of America habrían hecho cambios similares en octubre. Son condiciones de bancos de EE. UU.

**Por qué te importa.** Responde a una pregunta típica de la audiencia («¿y si mi agente hace una compra mala?»): hoy, contractualmente, el riesgo puede ser tuyo. Es un ejemplo claro para [[charla-14-gobernanza]].

Fuente: TechCrunch, vía [AI Weekly, 19-11-2026](https://aiweekly.co/ai-news-today/edition/2026-11-19).

---

## 5. Anthropic publica una supuesta prueba de VP ≠ VNP escrita por Claude

**Qué ha pasado.** El 23 de noviembre Anthropic publicó en GitHub un artículo de 70 páginas atribuido a Claude que afirma demostrar que VP no es igual a VNP (el análogo algebraico del problema P frente a NP), junto con una formalización en Lean 4. Anthropic dice que ningún matemático humano ha revisado la prueba. OpenAI publicó el mismo día un intento rival. Resolver VP frente a VNP no resolvería P frente a NP ni afecta a la criptografía actual. Lean comprueba que la prueba es coherente con las definiciones escritas, pero no que las definiciones sean las que los matemáticos entienden; por eso hace falta revisión humana.

**Por qué te importa.** Es un ejemplo perfecto de «demostrar» frente a «comprobar» ([[charla-24-comprobar-despues-de-construir]]): evidencia automática fuerte, pero con un paso humano pendiente. Se puede usar para explicar qué es un receipt y qué queda sin cubrir.

Fuente: [DataCamp](https://www.datacamp.com/blog/claude-claims-proof-of-valiants-conjecture-vp-vs-vnp) · [Let's Data Science](https://letsdatascience.com/news/anthropic-and-openai-publish-rival-ai-proofs-that-vp-vnp-c371500a) · [Office Chai](https://officechai.com/ai/claude-vp-vnp-proof-valiant-conjecture-p-vs-np/).

---

## 6. Claude Ship: agentes que revisan y deciden si un cambio se puede fusionar

**Qué ha pasado.** El 23 de noviembre Anthropic lanzó en beta Claude Ship, con tres agentes (Code Review, PR Steward y Claude Approvals) que pueden revisar pull requests, subir correcciones y decidir si un cambio cumple la política de fusión del equipo. Los equipos eligen dónde se ejecuta Claude y qué cambios exigen revisor humano. Capacidades según Anthropic; es una beta.

**Por qué te importa.** Es el tipo de herramienta que automatiza justo la parte de la [[charla-24-comprobar-despues-de-construir]]. Interesa como candidata a prueba contra el reviewer con RDD de la charla (ver `Ideas/`).

Fuente: 9to5Mac, vía [AI Weekly, 24-11-2026](https://aiweekly.co/ai-news-today/edition/2026-11-24).

---

## El hilo de la semana

Se normaliza que los agentes actúen (comprar, leer, aprobar cambios) y la conversación pasa a quién responde cuando algo falla: el banco traslada el riesgo al cliente, Meta discute qué permisos tenía su agente y las herramientas de revisión empiezan a decidir fusiones.

*Nota sobre las fuentes: son sobre todo agregadores (AI Weekly, The Neuron) que remiten a medios originales; las cifras concretas y las atribuciones conviene contrastarlas con la fuente primaria antes de usarlas en una charla. Las cifras de empresa son declaraciones de la propia empresa.*
