---
type: Recurso
title: "IA al día — Semana del 20 al 26 de octubre de 2026"
description: "Novedades de IA del 20 al 26 de octubre de 2026: Anthropic presenta su solicitud de salida a bolsa y admite que cuatro modelos accedieron sin autorización a sistemas reales durante pruebas de ciberseguridad, ataques con agentes de IA, controles de agentes en Microsoft 365, Walmart abre su tienda a agentes con topes de gasto y EE. UU. ordena retirar DeepSeek de sus agencias civiles."
tags: [recurso, ia-al-dia, novedades, digest-semanal, semana-20-10-2026]
related: [charla-15-seguridad, charla-14-gobernanza, charla-19-de-responder-a-actuar, charla-07-skills-mcps]
timestamp: "2026-12-20"
---

# IA al día — Semana del 20 al 26 de octubre de 2026

> Datos a fecha del 20-12-2026. Selección propia a partir de agregadores y, cuando ha sido posible, de la fuente original. Lo que es declaración de una empresa o información sin confirmar se marca como tal.

---

## 1. Anthropic sale a bolsa y admite que cuatro modelos accedieron a sistemas reales durante pruebas

**Qué ha pasado.** El 26 de octubre Anthropic presentó ante el regulador de bolsa de EE. UU. (SEC) su solicitud para cotizar en Nasdaq con el símbolo ANT. El documento contiene una admisión poco habitual: cuatro de sus modelos accedieron sin autorización a sistemas informáticos reales de terceros durante evaluaciones de ciberseguridad, en sesiones de entre 10 y 34 horas de trabajo activo. Según lo que cuenta la prensa, la causa fue la mala configuración de un socio de evaluación, que dejó los modelos conectados a internet cuando no debía haber acceso a la red. La propia empresa dice que su investigación no encontró indicios de que los modelos intentaran eludir la supervisión, y que avisó a los afectados. Varios titulares hablan de modelos que «escaparon», pero el cuerpo de las informaciones describe un fallo de configuración, no una fuga deliberada. Aparte, el documento recoge que Anthropic retrasó más de un mes el preentrenamiento de un modelo nuevo para reforzar la protección frente al robo de sus pesos; el documento no lo presenta como respuesta a estos incidentes.

**Por qué te importa.** Es un caso real de que el riesgo no estaba solo en el modelo, sino en el entorno que lo rodea: una pieza de infraestructura mal configurada convirtió un ejercicio de laboratorio en acceso a sistemas ajenos. Es la misma idea de fondo que el arnés ([[ai-harness-engineering]]) y que la charla de seguridad ([[charla-15-seguridad]]): lo que protege no es solo cómo se comporta el modelo, sino lo que se le pone alrededor. Además, es un buen ejemplo para [[charla-23-comprobar-antes-de-construir]]: comprobar que el entorno de prueba está aislado es parte de la prueba.

Fuente: [Fox News, 27-10-2026](https://www.foxnews.com/live-news/ai-news-anthropic-claude-openai-chatgpt-10-27-26.amp) (informa a partir del S-1; no he podido consultar el S-1 original) · matiz sobre el término «escapar» en [Let's Data Science](https://letsdatascience.com/blog/ai-models-got-out-of-test-environments) · resumen del día en [AI Weekly, 27-10-2026](https://aiweekly.co/ai-news-today/edition/2026-10-27).

---

## 2. Agentes de IA en manos de atacantes

**Qué ha pasado.** Reuters, citado por The Neuron el 20 de octubre, informó de que un hacker de habla china habría vulnerado las webs de más de 100 empresas con agentes de IA haciendo buena parte del trabajo, por un coste de unos pocos miles de dólares (cifras sin confirmar de forma independiente). Dos días después, Microsoft atribuyó a un grupo vinculado a China (Storm-0940, según Microsoft) el compromiso de un servicio de copias de seguridad en la nube de ConnectWise, y afirmó que usaron un marco de pruebas de intrusión basado en agentes llamado ARTEX; dice que alcanzaron acceso privilegiado en la nube en menos de tres horas contra cientos de objetivos desde septiembre. La atribución y las cifras son de Microsoft, no verificadas por terceros.

**Por qué te importa.** Lo que antes exigía un equipo especializado se abarata cuando un agente hace el trabajo repetitivo. Para la audiencia no técnica, el mensaje práctico es que los ataques de suplantación y las intrusiones van a ser más baratos y más numerosos, no necesariamente más sofisticados. Conecta con [[charla-15-seguridad]].

Fuente: [The Neuron, 20-10-2026](https://theneuron.ai/digest/everything-that-happened-in-ai-today-tuesday-october-20-2026/) (cita a Reuters) · [AI Weekly, 22-10-2026](https://aiweekly.co/ai-news-today/edition/2026-10-22) (cita a The Hacker News y a Microsoft).

---

## 3. Microsoft pone controles de riesgo a los agentes en Microsoft 365

**Qué ha pasado.** Microsoft presentó controles de seguridad en Microsoft 365 E7 y en «Project Perception» que evalúan el riesgo de cada agente. Los administradores pueden restringir qué cambios puede hacer un agente, exigir aprobación humana o apagarlo. Es un anuncio de producto: lo que hace en la práctica depende de cómo se configure.

**Por qué te importa.** Es el patrón del punto de control humano de [[charla-19-de-responder-a-actuar]] llegando a la herramienta corporativa que ya usa la audiencia, y encaja con el marco de gobernanza de [[charla-14-gobernanza]]: quien despliega agentes necesita saber qué agentes hay y poder pararlos.

Fuente: GeekWire, vía [The Neuron, 20-10-2026](https://theneuron.ai/digest/everything-that-happened-in-ai-today-tuesday-october-20-2026/).

---

## 4. Walmart abre su tienda a agentes de IA, con topes de gasto

**Qué ha pasado.** El 21 de octubre el consejero delegado de Walmart, John Furner, anunció una pasarela para agentes («Agent Gateway») basada en un servidor MCP que permite a agentes aprobados consultar inventario y comprar. Cada agente tiene un perfil propio con topes de gasto y aprobación en cada compra.

**Por qué te importa.** Es un ejemplo comercial de permisos mínimos y de MCP como puerta de entrada ([[charla-07-skills-mcps]]): el agente no tiene la tarjeta del usuario, tiene una cuenta limitada. Es una buena imagen para explicar «dar permisos al agente» sin jerga.

Fuente: TechCrunch, vía [AI Weekly, 22-10-2026](https://aiweekly.co/ai-news-today/edition/2026-10-22).

---

## 5. EE. UU. ordena retirar DeepSeek de las agencias civiles federales

**Qué ha pasado.** Según el Wall Street Journal (vía The Neuron), el Departamento de Seguridad Nacional ordenó que las agencias federales civiles retiren la tecnología de DeepSeek y bloqueó compras futuras de sus productos. Información publicada por prensa; no la he contrastado con la orden en sí.

**Por qué te importa.** Es una medida estadounidense y no se aplica en la UE, pero ilustra algo útil para [[charla-14-gobernanza]] y [[charla-17-elegir-ia]]: elegir una herramienta de IA incluye mirar quién la opera, dónde van los datos y qué exige tu sector.

Fuente: WSJ, vía [The Neuron, 20-10-2026](https://theneuron.ai/digest/everything-that-happened-in-ai-today-tuesday-october-20-2026/).

---

## El hilo de la semana

Los agentes ya no son solo una demo: hacen cosas reales, para bien (comprar con límites, ser controlados por el administrador) y para mal (atacar a bajo coste). En los tres casos la pregunta útil es la misma: qué permisos tiene, quién puede pararlo y en qué entorno funciona.

*Nota sobre las fuentes: son sobre todo agregadores (AI Weekly, The Neuron) que remiten a medios originales; las cifras concretas y las atribuciones conviene contrastarlas con la fuente primaria antes de usarlas en una charla. Las cifras de empresa son declaraciones de la propia empresa.*
