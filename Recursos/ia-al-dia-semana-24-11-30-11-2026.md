---
type: Recurso
title: "IA al día — Semana del 24 al 30 de noviembre de 2026"
description: "Novedades de IA del 24 al 30 de noviembre de 2026: estudio de Anthropic sobre IA y empleo en 58 empresas, buscadores web que entregan contenido malicioso a agentes de código, salvaguardas empresariales de Anthropic, agentes Gemini 4 de DeepMind en algoritmos cuánticos, el modelo abierto Ling-3.2-air y límites de uso unificados en ChatGPT."
tags: [recurso, ia-al-dia, novedades, digest-semanal, semana-24-11-2026]
related: [charla-26-retrospectiva, charla-15-seguridad, charla-17-elegir-ia, charla-20-el-ejecutor-abierto]
timestamp: "2026-12-20"
---

# IA al día — Semana del 24 al 30 de noviembre de 2026

> Datos a fecha del 20-12-2026. Selección propia a partir de agregadores y, cuando ha sido posible, de la fuente original. Lo que es declaración de una empresa o información sin confirmar se marca como tal. Esta semana se impartió la [[charla-26-retrospectiva]] (25 de noviembre).

---

## 1. Estudio de Anthropic: pocas empresas han despedido por la IA, muchas contratan más despacio

**Qué ha pasado.** El equipo de economía de Anthropic entrevistó a 58 empresas estadounidenses clientes de Claude. Solo dos habían eliminado un puesto concreto por culpa de la IA; dos tercios dijeron que la IA había frenado sus contrataciones. El estudio recoge 66 entrevistas presenciales en derecho, finanzas, sanidad e ingeniería. Es un estudio publicado por la propia Anthropic, con muestra pequeña y respuestas autodeclaradas, de clientes que ya usan su producto.

**Por qué te importa.** Responde con datos (aunque limitados) a la pregunta más frecuente de una audiencia mixta: «¿me quita el trabajo?». La respuesta matizada es que hoy el efecto aparece más en las contrataciones que en los despidos, y que este estudio no basta para generalizar.

Fuente: Anthropic, vía [AI Weekly, 24-11-2026](https://aiweekly.co/ai-news-today/edition/2026-11-24).

---

## 2. Los buscadores web que usan los agentes de código devuelven contenido malicioso

**Qué ha pasado.** Según un banco de pruebas de AIR Research Lab (recogido por The Hacker News), las ocho APIs de búsqueda web que probó devolvieron contenido ya conocido como malicioso a agentes de código. Un equipo recuperó un kit para Solana cuyo único comando de instalación en PowerShell desplegaba una herramienta de acceso remoto en Windows. Son resultados de ese laboratorio, sin replicación independiente.

**Por qué te importa.** Es la inyección de instrucciones de [[charla-15-seguridad]] llegando por la puerta de la búsqueda: lo que el agente lee en la web puede llevarlo a ejecutar algo. Refuerza la regla de que un agente que ejecuta comandos no debería fiarse de lo que encuentra.

Fuente: The Hacker News, vía [AI Weekly, 24-11-2026](https://aiweekly.co/ai-news-today/edition/2026-11-24).

---

## 3. Anthropic lanza en beta salvaguardas para empresas

**Qué ha pasado.** Anthropic abrió en beta pública «Enterprise Frontier Safeguards», un sistema que analiza el tráfico de Claude de un cliente para detectar uso coordinado indebido. Según el medio que lo recoge, las peticiones y respuestas permanecen cifradas en la nube del propio cliente (AWS o Google) y no son visibles para el personal de Anthropic ni para el proveedor de nube. Las garantías de privacidad son declaraciones de la empresa.

**Por qué te importa.** Ilustra el compromiso entre vigilar el mal uso y proteger la privacidad del cliente; útil para quien tenga que contestar sobre qué ve el proveedor.

Fuente: The Next Web, vía [AI Weekly, 24-11-2026](https://aiweekly.co/ai-news-today/edition/2026-11-24).

---

## 4. Agentes de Gemini 4 encuentran algoritmos cuánticos más baratos

**Qué ha pasado.** Google DeepMind y Google Quantum AI afirman que equipos de agentes Gemini 4 hallaron algoritmos cuánticos más eficientes en fusión, química y diseño de fármacos: un cálculo de fusión por láser salió 11,8 veces más barato y una rutina matemática muy usada, más de 290 veces. Dicen que los resultados se verificaron en Lean porque los circuitos son demasiado grandes para simularlos. Resultados de la empresa.

**Por qué te importa.** Otro caso de «resultado fuerte, verificación declarada», para comparar con el proof de la semana anterior. Sirve para recordar el matiz: verificado por herramienta no es lo mismo que revisado por especialistas independientes.

Fuente: The Next Web, vía [AI Weekly, 24-11-2026](https://aiweekly.co/ai-news-today/edition/2026-11-24).

---

## 5. Ling-3.2-air: un modelo abierto de 124.000 millones de parámetros con licencia MIT

**Qué ha pasado.** inclusionAI (Ant Group) publicó Ling-3.2-air, un modelo de mezcla de expertos de 124.000 millones de parámetros (5.500 millones activos por token) con licencia MIT. Declara mejoras fuertes sobre su predecesor en dos pruebas de agentes (AutomationBench-AA de 15,7 % a 61 % y Terminal-Bench 4.0 de 0 % a 27 %); son cifras de los desarrolladores, no confirmadas por terceros.

**Por qué te importa.** Para [[charla-20-el-ejecutor-abierto]]: siguen apareciendo modelos de pesos abiertos con licencia permisiva. Ojo con que la licencia abierta no resuelve por sí sola las cuestiones de seguridad ni de datos.

Fuente: Hugging Face, vía [AI Weekly, 24-11-2026](https://aiweekly.co/ai-news-today/edition/2026-11-24).

---

## 6. ChatGPT unifica los contadores de uso de chat y trabajo

**Qué ha pasado.** OpenAI fusiona los contadores de uso de «chat» y «trabajo» en uno solo, empezando por los suscriptores Pro. Dice que la mayoría no verá cambios en los reinicios del límite, pero que una pequeña fracción de los usuarios más intensivos podría alcanzarlo antes.

**Por qué te importa.** Un detalle práctico para [[charla-17-elegir-ia]]: los límites de uso son parte de la elección de herramienta y pueden cambiar sin aviso.

Fuente: TechCrunch, vía [AI Weekly, 26-11-2026](https://aiweekly.co/ai-news-today/edition/2026-11-26).

---

## El hilo de la semana

Resultados llamativos con verificación todavía por completar (Lean, estudios propios, bancos de pruebas), y un recordatorio de que lo que el agente lee y los límites que el proveedor pone también forman parte del riesgo.

*Nota sobre las fuentes: son sobre todo agregadores (AI Weekly, The Neuron) que remiten a medios originales; las cifras concretas y las atribuciones conviene contrastarlas con la fuente primaria antes de usarlas en una charla. Las cifras de empresa son declaraciones de la propia empresa.*
