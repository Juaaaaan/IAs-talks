---
type: Recurso
title: "IA al día — Semana del 15 al 21 de diciembre de 2026 (parcial, hasta el 20)"
description: "Novedades de IA del 15 al 20 de diciembre de 2026 (semana en curso): vulnerabilidad de Vite que busca credenciales de Claude Code, Codex y Gemini CLI, Meta y su plan de escanear millones de libros, Apple retira funciones de escucha del reloj, vídeos virales de vigilancia con GPT-6.3 Astra que no se reproducen, críticas a los benchmarks y los modelos abiertos NemoChonks de Mistral."
tags: [recurso, ia-al-dia, novedades, digest-semanal, semana-15-12-2026]
related: [charla-15-seguridad, charla-20-el-ejecutor-abierto, charla-17-elegir-ia, charla-14-gobernanza]
timestamp: "2026-12-20"
---

# IA al día — Semana del 15 al 21 de diciembre de 2026 (parcial, hasta el 20)

> Datos a fecha del 20-12-2026. **Semana incompleta:** recoge hasta el domingo 20; conviene revisarla el lunes 21 por si hay novedades. Selección propia a partir de agregadores y, cuando ha sido posible, de la fuente original. Lo que es declaración de una empresa o información sin confirmar se marca como tal.

---

## 1. Una vulnerabilidad de Vite se usa para robar credenciales de agentes de código

**Qué ha pasado.** Según The Hacker News (que cita a Lupovis), atacantes estarían explotando un fallo ya corregido del servidor de desarrollo de Vite (CVE-2026-140097, gravedad 9,1 sobre 10) para implantar un programa que busca credenciales de Claude Code, OpenAI Codex, Google Antigravity y Gemini CLI en la máquina del desarrollador. Los detalles de la explotación son de Lupovis; hay que tomarlos como información sin confirmar.

**Por qué te importa.** Los agentes de código guardan credenciales en el equipo del desarrollador, y un fallo en una herramienta de desarrollo corriente las expone. Conecta con [[charla-15-seguridad]] y con [[charla-20-el-ejecutor-abierto]]: dónde se guardan las claves del agente y quién puede leerlas es una pregunta práctica (ver `Ideas/`). Recomendación general: aplicar las actualizaciones de las herramientas de desarrollo.

Fuente: The Hacker News, vía [AI Weekly, 15-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-15).

---

## 2. Meta planeó escanear hasta 20 millones de libros para entrenar a Muse

**Qué ha pasado.** Según 404 Media, documentos judiciales hechos públicos muestran que Meta planeó comprar hasta 20 millones de libros, cortarles el lomo y escanearlos para entrenar a Muse, con un «supersitio» en Texas y una operación para escanear 3 millones de libros. Son planes recogidos en documentos judiciales y una presentación interna, no hechos confirmados como ejecutados.

**Por qué te importa.** Contexto para la discusión sobre derechos de autor y datos de entrenamiento: de dónde salen los datos con que se entrenan los modelos sigue siendo una cuestión abierta y llegando a los tribunales. Relacionado con las demandas de editores contra Anthropic y otras empresas vistas en semanas anteriores.

Fuente: 404 Media, vía [AI Weekly, 15-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-15).

---

## 3. Apple retira funciones de escucha continua del Apple Watch

**Qué ha pasado.** Apple retiró «Siri Recap» y «Live Rewind» de la actualización watchOS 27.3 el 14 de diciembre, tras una investigación de 404 Media según la cual el reloj capturó conversaciones de terceros en una cafetería. La fiscalía de New Hampshire abrió una revisión. Las funciones siguen en las betas. La captura de conversaciones procede de la investigación periodística; la revisión de la fiscalía es una indagación abierta, no una conclusión.

**Por qué te importa.** Un ejemplo de cómo funciones «siempre atentas» chocan con la privacidad de quien no ha dado su consentimiento. Relacionable con [[charla-14-gobernanza]].

Fuente: 404 Media, vía [AI Weekly, 15-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-15) · primera revisión: [AI Weekly, 8-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-08).

---

## 4. Los vídeos virales de «vigilancia» con GPT-6.3 Astra se reproducen mal

**Qué ha pasado.** The Verge probó vídeos virales que decían que el modelo puede leer labios, reconstruir documentos triturados o adivinar contraseñas a partir de un vídeo. La mayoría no se reprodujo. Sí funcionó leer la escritura a partir del movimiento del bolígrafo sin ver la página.

**Por qué te importa.** Un buen ejemplo de [[charla-17-elegir-ia]] y de la regla de verificar antes de creer lo que circula: lo viral no es evidencia. Se puede usar tal cual para ilustrar «pedir la fuente».

Fuente: The Verge, vía [AI Weekly, 18-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-18).

---

## 5. Crítica a los benchmarks más citados

**Qué ha pasado.** Hamel Husain publicó un artículo de opinión en el que sostiene que varios benchmarks públicos muy citados contienen tareas imposibles, errores de calificación y ponderaciones arbitrarias. Cita una auditoría de 20 benchmarks atribuida a Eugene Yan que concluye que algunos de los más citados son malos; esa auditoría solo la conozco de segunda mano.

**Por qué te importa.** Refuerza la idea de elegir por tu propia tarea y no por rankings ([[charla-17-elegir-ia]]). Candidata a prueba (ver `Ideas/`).

Fuente: blog de Hamel Husain, vía [AI Weekly, 18-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-18).

---

## 6. Mistral publica NemoChonks, dos modelos abiertos

**Qué ha pasado.** El 18 de diciembre Mistral publicó dos modelos de pesos abiertos de mezcla de expertos, entrenados con Nvidia: Nano (95.000 millones de parámetros en total y 7.000 millones activos, para una sola GPU) y Flash (422.000 millones en total y 24.000 millones activos). Ambos admiten imágenes y 1 millón de tokens de contexto. Datos del anuncio.

**Por qué te importa.** Otro modelo abierto europeo para considerar en [[charla-20-el-ejecutor-abierto]], sobre todo por la opción de ejecutarlo en infraestructura propia.

Fuente: Hugging Face, vía [AI Weekly, 18-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-18).

---

## 7. Claude: dictado en el escritorio y traducción en vivo (betas)

**Qué ha pasado.** El 17 de diciembre Anthropic lanzó en beta Quick Write (dictado a cualquier aplicación mientras se mantiene un atajo, en Mac, Windows y Linux), amplió el dictado de 23 a 60 idiomas y empezó a desplegar una beta de traducción en vivo en iPhone y Android para los planes Pro, Max y Ultra.

**Por qué te importa.** Funciones de uso diario para una audiencia no técnica; son betas y la disponibilidad depende del plan.

Fuente: Anthropic, vía [AI Weekly, 18-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-18).

---

## El hilo de la semana

Los agentes de código ya son un objetivo (sus credenciales), los datos de entrenamiento están en los tribunales y lo que circula como «capacidad asombrosa» a menudo no se reproduce. Tres razones para seguir pidiendo la fuente y probando con las tareas propias.

*Nota sobre las fuentes: son sobre todo agregadores (AI Weekly, The Neuron) que remiten a medios originales; las cifras concretas y las atribuciones conviene contrastarlas con la fuente primaria antes de usarlas en una charla. Las cifras de empresa son declaraciones de la propia empresa.*
