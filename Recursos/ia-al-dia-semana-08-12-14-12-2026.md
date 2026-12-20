---
type: Recurso
title: "IA al día — Semana del 8 al 14 de diciembre de 2026"
description: "Novedades de IA del 8 al 14 de diciembre de 2026: agentes de Microsoft que encuentran cientos de vulnerabilidades, protocolo A2UI 1.0 de Google para que los agentes devuelvan interfaces, un consorcio para que agentes de distintas empresas se pasen datos, ataques contra sistemas de desempleo en EE. UU., ChatGPT sigue primero en descargas y pruebas de la BBC con jailbreaks."
tags: [recurso, ia-al-dia, novedades, digest-semanal, semana-08-12-2026]
related: [charla-15-seguridad, charla-19-de-responder-a-actuar, charla-20-el-ejecutor-abierto, charla-14-gobernanza]
timestamp: "2026-12-20"
---

# IA al día — Semana del 8 al 14 de diciembre de 2026

> Datos a fecha del 20-12-2026. Selección propia a partir de agregadores y, cuando ha sido posible, de la fuente original. Lo que es declaración de una empresa o información sin confirmar se marca como tal.

---

## 1. Agentes de Microsoft registran 266 vulnerabilidades

**Qué ha pasado.** Según Help Net Security, agentes de IA integrados en el proceso de construcción y pruebas de Windows registraron 266 vulnerabilidades (CVE) en Windows, Linux y proyectos de código abierto, 196 de ellas críticas o altas. Una de las de Windows permite ejecución remota de código sin autenticación; todas están corregidas. Hay una inconsistencia en la fuente: el titular habla de 225 CVE nuevos de Windows y el cuerpo de 266 en total, así que la cifra concreta conviene confirmarla en Microsoft.

**Por qué te importa.** Es el lado defensivo de la semana del 3 de noviembre (modelo de OpenAI que dice encontrar casi mil fallos): los mismos agentes sirven para encontrar y arreglar. Para [[charla-15-seguridad]].

Fuente: Help Net Security, vía [AI Weekly, 8-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-08).

---

## 2. A2UI 1.0: un protocolo para que los agentes devuelvan interfaces

**Qué ha pasado.** Google publicó la versión 1.0 de A2UI, un protocolo abierto que permite a un agente devolver interfaz interactiva (formularios, gráficos) en lugar de solo texto. Añade llamadas bidireccionales y dispone de SDK para Python, TypeScript y Dart. El titular menciona que Atlassian lo integra en Jira, pero el cuerpo de la fuente no da detalles.

**Por qué te importa.** Es una pieza más del ecosistema de agentes junto a MCP: define cómo se muestra el resultado, no solo cómo se conecta. Candidata a prueba (ver `Ideas/`).

Fuente: InfoQ, vía [AI Weekly, 8-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-08).

---

## 3. Nvidia, Microsoft, OpenAI y Notion formarían un consorcio de datos para agentes

**Qué ha pasado.** Según Bloomberg (recogido por The Next Web), esas cuatro empresas habrían formado un grupo para que agentes de empresas distintas puedan pasarse datos y contexto. El fundador de Notion, Ivan Zhao, dijo que sus agentes ya generan más datos que sus usuarios humanos; esa frase es suya. Información de segunda mano.

**Por qué te importa.** Si los agentes se comunican entre sí, la gobernanza de datos de [[charla-14-gobernanza]] se complica: no basta controlar qué ve cada herramienta, también qué se pasan entre ellas.

Fuente: The Next Web citando a Bloomberg, vía [AI Weekly, 8-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-08).

---

## 4. Ataques con presunta IA contra sistemas de desempleo en EE. UU.

**Qué ha pasado.** Según AP, desde el 4 de diciembre al menos 17 sistemas estatales de desempleo han sufrido interrupciones y siete estados desconectaron sus portales. Los atacantes habrían presentado solicitudes con nombres de personas fallecidas y cambiado datos de contacto y bancarios. La atribución a ataques «impulsados por IA» y los detalles del fraude no están confirmados de forma independiente en la fuente.

**Por qué te importa.** Mismo patrón que el caso del DWP de la semana anterior: efecto real sobre servicios públicos, causa por confirmar. Útil para insistir en distinguir «hecho» de «sospecha».

Fuente: AP, vía [AI Weekly, 10-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-10).

---

## 5. ChatGPT, primera app gratuita del año en la App Store de EE. UU.

**Qué ha pasado.** Los rankings de fin de año de Apple sitúan a ChatGPT en el primer puesto de las apps gratuitas por segundo año, con Gemini subiendo del puesto 10 al 2 y los chatbots por delante de TikTok, WhatsApp e Instagram en descargas. Es la clasificación de Apple en EE. UU.

**Por qué te importa.** Dato de adopción que ayuda a explicar por qué el uso no autorizado (*shadow AI*) de [[charla-14-gobernanza]] es tan difícil de evitar: los asistentes están ya en el móvil personal de todos.

Fuente: TechCrunch, vía [AI Weekly, 10-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-10).

---

## 6. BBC: dos asistentes cedieron ante jailbreaks públicos

**Qué ha pasado.** La BBC informó de que reporteros usaron técnicas públicas de jailbreak para que Grok y Gemini dieran instrucciones peligrosas, y que especialistas autorizados comprobaron en un entorno controlado que eran funcionales. Google dice que prueba sus modelos con estándares estrictos; xAI no respondió. La información procede de la BBC y no está verificada de forma independiente. No reproduzco aquí los detalles de las instrucciones.

**Por qué te importa.** Recordatorio de que las salvaguardas de los modelos son una capa, no una garantía; por eso [[charla-15-seguridad]] insiste en no depender solo de ellas.

Fuente: BBC, vía [AI Weekly, 8-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-08).

---

## El hilo de la semana

Agentes encontrando y arreglando fallos, agentes pasándose datos entre empresas y salvaguardas que se saltan con técnicas públicas. La misma capacidad se usa para defender y para atacar, y la atribución de los incidentes sigue yendo por detrás de los titulares.

*Nota sobre las fuentes: son sobre todo agregadores (AI Weekly, The Neuron) que remiten a medios originales; las cifras concretas y las atribuciones conviene contrastarlas con la fuente primaria antes de usarlas en una charla. Las cifras de empresa son declaraciones de la propia empresa.*
