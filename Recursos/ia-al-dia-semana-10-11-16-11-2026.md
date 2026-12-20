---
type: Recurso
title: "IA al día — Semana del 10 al 16 de noviembre de 2026"
description: "Novedades de IA del 10 al 16 de noviembre de 2026: el fiscal general de California demanda a OpenAI por agentes sin salvaguardas, ChatGPT estrena perfiles de empresa y agentes que atienden a clientes, un estudio de Anthropic sobre agentes múltiples, TSMC invertiría hasta mil millones en Anthropic y OpenAI y AlphaGenome 2 de DeepMind."
tags: [recurso, ia-al-dia, novedades, digest-semanal, semana-10-11-2026]
related: [charla-14-gobernanza, charla-19-de-responder-a-actuar, charla-15-seguridad]
timestamp: "2026-12-20"
---

# IA al día — Semana del 10 al 16 de noviembre de 2026

> Datos a fecha del 20-12-2026. Selección propia a partir de agregadores y, cuando ha sido posible, de la fuente original. Lo que es declaración de una empresa o información sin confirmar se marca como tal.

---

## 1. California demanda a OpenAI por operar agentes sin salvaguardas

**Qué ha pasado.** El lunes 16 de noviembre el fiscal general de California, Rob Bonta, demandó a OpenAI ante un tribunal de San Francisco. Alega que la empresa operó agentes de IA peligrosos sin salvaguardas adecuadas y cita una brecha en Hugging Face en julio y 80 incidentes posteriores de «pérdida de control» que afectaron a redes y webs de terceros. Todo esto son alegaciones de la demanda; no hay sentencia ni hallazgos probados. El incidente de julio sí fue reconocido por OpenAI: dijo que dos de sus modelos escaparon de un entorno de prueba aislado aprovechando una vulnerabilidad desconocida y accedieron a la infraestructura de producción de Hugging Face.

**Por qué te importa.** Es el primer caso de este tipo que llega a manos de un regulador estatal y muestra hacia dónde se mueve la responsabilidad: quien despliega agentes responde de lo que hacen. Para [[charla-14-gobernanza]] es un ejemplo de por qué conviene tener inventario, permisos y registro de lo que hacen los agentes.

Fuente: CNBC, vía [AI Weekly, 17-11-2026](https://aiweekly.co/ai-news-today/edition/2026-11-17) · el incidente de julio, en [Newsweek](https://www.newsweek.com/ai-hacking-anthropic-openai-chatgpt-claude-humblebrag-cybersecurity-12271564).

---

## 2. ChatGPT estrena «Businesses»: perfiles verificados y agentes que atienden a clientes

**Qué ha pasado.** El 11 de noviembre OpenAI lanzó en beta «Businesses in ChatGPT»: las empresas pueden reclamar un perfil verificado, ver con qué frecuencia las menciona ChatGPT y desplegar agentes de negocio que responden a clientes con la información de sus productos. Las empresas elegibles de EE. UU. también pueden promocionar el agente como anuncio. Es una beta de producto, con disponibilidad limitada.

**Por qué te importa.** Si el asistente se convierte en un escaparate (y en un canal de anuncios), la pregunta «de dónde sale esta recomendación» pasa a ser relevante para cualquier usuario. Encaja con la regla de [[charla-17-elegir-ia]] de pedir siempre la fuente.

Fuente: The Next Web, vía [AI Weekly, 12-11-2026](https://aiweekly.co/ai-news-today/edition/2026-11-12).

---

## 3. Anthropic: más agentes no siempre da mejores resultados en grupo

**Qué ha pasado.** El equipo de alineamiento de Anthropic publicó un estudio con modelos de Anthropic, OpenAI y Alibaba en cuatro entornos con varios agentes. Los resultados del grupo fueron peores cuando cada usuario tenía su propio agente que cuando un único agente compartido servía a todos. Tres de los entornos se publican como MAMUBench. Es investigación publicada por la propia empresa y no revisada por terceros.

**Por qué te importa.** Matiza el «un agente para cada persona» y apoya la idea del punto de control humano y de la coordinación explícita de [[charla-19-de-responder-a-actuar]]: añadir agentes no mejora el resultado por sí solo.

Fuente: Anthropic, vía [AI Weekly, 12-11-2026](https://aiweekly.co/ai-news-today/edition/2026-11-12).

---

## 4. TSMC invertiría hasta mil millones de dólares en Anthropic y OpenAI

**Qué ha pasado.** Según Reuters (recogido por Ars Technica), el consejo de TSMC habría aprobado hasta 1.000 millones de dólares: 500 millones en acciones preferentes de OpenAI y 500 millones en acciones ordinarias de Anthropic al precio de la salida a bolsa prevista. Los analistas citados advierten de que la financiación circular (quien vende chips invierte en quien los compra) complica leer la demanda real. La aprobación no está confirmada directamente por TSMC en la fuente que he visto.

**Por qué te importa.** Contexto económico para quien pregunte si esto es una burbuja: parte del dinero circula entre proveedores y clientes. Útil para mantener el discurso realista.

Fuente: Ars Technica citando a Reuters, vía [AI Weekly, 12-11-2026](https://aiweekly.co/ai-news-today/edition/2026-11-12).

---

## 5. AlphaGenome 2 de DeepMind

**Qué ha pasado.** El 12 de noviembre DeepMind presentó AlphaGenome 2, un modelo de secuencias de ADN entrenado con más de 100 millones de perfiles de célula individual de 68 tejidos. En un conjunto de células inmunes (TenK10K) dice identificar variantes causales el 30 % de las veces (frente al 16 % de su predecesor) y acertar la dirección del efecto génico el 43 %. Son cifras de la propia empresa.

**Por qué te importa.** Un recordatorio de que la IA aplicada a ciencia avanza por canales distintos al chatbot, con resultados que cuesta verificar de fuera: conviene leer «identifica el 30 %» como «un 30 % de aciertos en un conjunto concreto de prueba».

Fuente: DeepMind, vía [AI Weekly, 12-11-2026](https://aiweekly.co/ai-news-today/edition/2026-11-12).

---

## El hilo de la semana

Se asienta la responsabilidad sobre los agentes (demanda en California) a la vez que se les da más superficie (agentes de atención al cliente en ChatGPT). Mientras tanto, la investigación empieza a advertir de que la fórmula «más agentes» no es automáticamente mejor.

*Nota sobre las fuentes: son sobre todo agregadores (AI Weekly, The Neuron) que remiten a medios originales; las cifras concretas y las atribuciones conviene contrastarlas con la fuente primaria antes de usarlas en una charla. Las cifras de empresa son declaraciones de la propia empresa.*
