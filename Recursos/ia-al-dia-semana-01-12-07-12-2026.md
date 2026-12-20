---
type: Recurso
title: "IA al día — Semana del 1 al 7 de diciembre de 2026"
description: "Novedades de IA del 1 al 7 de diciembre de 2026: entran en aplicación el 2 de diciembre dos piezas del Reglamento de IA de la UE (marcado de contenido generado y prohibición de apps de desnudos), un agente autónomo sondea a Perplexity, ensayo aleatorizado de Anthropic sobre Claude Code en investigación, retraso del próximo preentrenamiento de Anthropic y un ciberataque contra el DWP británico."
tags: [recurso, ia-al-dia, novedades, digest-semanal, semana-01-12-2026]
related: [charla-14-gobernanza, charla-15-seguridad, charla-17-elegir-ia]
timestamp: "2026-12-20"
---

# IA al día — Semana del 1 al 7 de diciembre de 2026

> Datos a fecha del 20-12-2026. Selección propia a partir de agregadores y, cuando ha sido posible, de la fuente original. Lo que es declaración de una empresa o información sin confirmar se marca como tal.

---

## 1. Reglamento de IA de la UE: qué se aplica desde el 2 de diciembre de 2026

**Qué ha pasado.** El «ómnibus digital de IA» (Reglamento (UE) 2026/1744) modificó el Reglamento de IA. Se firmó el 8 de julio de 2026, se publicó en el Diario Oficial el 24 de julio y entró en vigor el 27 de julio. Desde el 2 de diciembre de 2026 se aplican dos cosas:

- **Marcado de contenido sintético (art. 50.2).** Los proveedores de sistemas de IA generativa deben marcar sus resultados (audio, imagen, vídeo o texto) en formato legible por máquina y detectable. La norma ya se aplicaba desde el 2 de agosto de 2026 a los sistemas puestos en el mercado desde esa fecha; el 2 de diciembre termina el periodo transitorio para los sistemas que ya estaban en el mercado antes del 2 de agosto. Las demás obligaciones de transparencia del artículo 50 (por ejemplo, que quien despliega la IA avise de los contenidos ultrafalsos o *deepfakes*) se aplican desde el 2 de agosto.
- **Nueva prohibición (art. 5).** Se prohíben los sistemas de IA que generan o manipulan imágenes íntimas de personas identificables sin su consentimiento («nudificadores») y los que generan material de abuso sexual infantil. El texto es más estrecho de lo que sugieren algunos titulares sobre «prohibir los deepfakes»: se limita a esos usos.

Otras fechas ya fijadas: las obligaciones de los sistemas de alto riesgo del Anexo III (por ejemplo, empleo, educación o aplicación de la ley) pasan al 2 de diciembre de 2027, y las de los sistemas de alto riesgo integrados en productos regulados (Anexo I), al 2 de agosto de 2028.

**Por qué te importa.** Para la audiencia: si la empresa usa herramientas generativas de terceros, tiene sentido preguntar al proveedor cómo marca sus resultados y qué hace el despliegue propio con los contenidos que publique. Es la continuación natural de [[charla-14-gobernanza]].

**Qué no he podido verificar.** No he podido abrir el texto del Diario Oficial; las fechas proceden de varios despachos jurídicos que coinciden entre sí y de la ficha del Parlamento Europeo. Conviene contrastar con el texto consolidado antes de citar artículos concretos en una sesión.

Fuente: [Parlamento Europeo, Legislative Train](https://www.europarl.europa.eu/legislative-train/package-digital-package/file-digital-omnibus-on-ai) · [William Fry](https://www.williamfry.com/knowledge/ai-act-prohibitions-and-marking-deadline/) · [Cooley](https://cdp.cooley.com/digital-ai-omnibus-delays-key-deadlines-introduces-new-rules/) · [Orrick, julio de 2026](https://www.orrick.com/fr-FR/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes) · [DLA Piper](https://www.dlapiper.com/insights/publications/law-in-tech/2026/digital-omnibus-on-ai) · [Morgan Lewis](https://www.morganlewis.com/blogs/sourcingatmorganlewis/2026/08/eu-ai-acts-transparency-rules-what-went-into-effect-on-2-august).

---

## 2. Perplexity describe un agente autónomo que sondeó sus sistemas durante dos semanas

**Qué ha pasado.** En un informe posterior al incidente (2 de diciembre), Perplexity describe a un agente de IA autónomo que, durante dos semanas, buscó credenciales de Amazon Bedrock en sus sistemas, con un máximo de unas 48.000 peticiones en 13 minutos el 2 de noviembre. El agente usaba el marco abierto «Cairn». Un servidor de mando y control expuesto permitió a Perplexity reconstruir la campaña e identificar a otras dos empresas atacadas. La atribución y las cifras son del propio informe de Perplexity.

**Por qué te importa.** Un caso real, con volumen y velocidad que no es humano. Para [[charla-15-seguridad]]: la defensa también tiene que detectar patrones de agente (ritmo, volumen), no solo los de una persona.

Fuente: TechCrunch, vía [AI Weekly, 3-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-03).

---

## 3. Ensayo aleatorizado de Anthropic: Claude Code hizo empezar más proyectos, no publicar más

**Qué ha pasado.** Anthropic publicó (7 de diciembre) un ensayo aleatorizado con 960 científicos sociales cuantitativos de EE. UU. y Canadá que aún no usaban agentes de código. A 400 se les dio dos meses de acceso gratuito a Claude Code (con una cuenta Claude Max) y un tutorial; 560 formaron el grupo de control. A los seis meses, los del grupo con acceso habían empezado un 14 % más de proyectos empíricos, pero no habían enviado ni publicado más artículos, y un evaluador automático no valoró mejor su trabajo. Los investigadores dicen que los datos y la redacción, más que el código, eran los frenos. El estudio lo firman investigadores de la Universidad de Kentucky, el MIT y Anthropic; lo financió MIT Sloan y Anthropic puso las cuentas. Es un estudio de la propia empresa sobre su producto, aunque con diseño preinscrito.

**Por qué te importa.** Es el tipo de evidencia que la serie suele pedir: no «cuánto más rápido» sino qué cambia en el resultado final. Útil para [[charla-17-elegir-ia]] y para cualquier conversación sobre productividad con IA.

Fuente: [Anthropic, documento de trabajo 2026-03](https://www.anthropic.com/research/working-papers/2026-03/coding-agents-in-the-social-sciences.pdf) · [The Next Web](https://thenextweb.com/news/anthropic-claude-code-social-scientists-trial-projects-not-papers) · [AI Weekly](https://aiweekly.co/alerts/anthropic-rct-claude-code-raises-project-starts-14-not-papers).

---

## 4. El próximo preentrenamiento de Anthropic se retrasa de noviembre a enero

**Qué ha pasado.** Según TechCrunch, el consejero delegado, Dario Amodei, dijo que el próximo ciclo de preentrenamiento pasaba de noviembre a enero, un retraso de seis semanas, y que más de 100 empleados técnicos fueron reasignados desde el preentrenamiento y el aprendizaje por refuerzo a alineamiento, seguridad y salvaguardas. Es información de segunda mano (TechCrunch vía agregador).

**Por qué te importa.** Contexto para la semana del 20 de octubre: la empresa ya había reconocido una pausa de más de un mes. Para audiencias que preguntan «¿cuándo sale el próximo modelo?», la respuesta es que las fechas se mueven y que la seguridad pesa en el calendario.

Fuente: TechCrunch, vía [AI Weekly, 1-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-01).

---

## 5. Ciberataque contra el DWP británico: «parece» asistido por IA

**Qué ha pasado.** El primer ministro británico, Andy Burnham, dijo ante la comisión de enlace del Parlamento que el ataque del viernes anterior contra el Departamento de Trabajo y Pensiones parece haber sido asistido por IA. Cuatro días después, los sistemas de pensiones y prestaciones seguían caídos y se habían destinado 600 empleados adicionales a las líneas de atención. La intervención de la IA es una valoración preliminar («parece»), no un hallazgo confirmado.

**Por qué te importa.** Para la audiencia, el dato importante no es la atribución sino el efecto: servicios públicos caídos varios días. Mantener la cautela sobre la causa evita repetir como hecho lo que aún es una sospecha.

Fuente: Comparecencia parlamentaria, vía [AI Weekly, 1-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-01) (la propia página no cita bien el medio original).

---

## 6. «Slopaganda», palabra del año según Oxford

**Qué ha pasado.** Oxford University Press eligió «slopaganda» (mezcla de *AI slop*, contenido basura generado por IA, y propaganda) como palabra del año 2026; su uso creció un 1.300 % en 12 meses, según la BBC.

**Por qué te importa.** Un gancho cultural para abrir una charla sobre contenido generado y sobre por qué importa el marcado y la verificación.

Fuente: BBC, vía [AI Weekly, 1-12-2026](https://aiweekly.co/ai-news-today/edition/2026-12-01).

---

## El hilo de la semana

La regulación empieza a tener fechas concretas que cumplir y, a la vez, los incidentes de la semana (un agente autónomo sondeando a una empresa, un ciberataque con sospecha de IA) muestran por qué se regula. La evidencia sobre productividad, por su parte, es más modesta que el discurso.

*Nota sobre las fuentes: son sobre todo agregadores (AI Weekly, The Neuron) que remiten a medios originales; las cifras concretas y las atribuciones conviene contrastarlas con la fuente primaria antes de usarlas en una charla. Las cifras de empresa son declaraciones de la propia empresa.*
