# Paso 4 de 7: Ves la tarea como flujograma

**Qué buscas:** que la persona vea su tarea como un proceso (qué entra, qué pasos se hacen, qué decisiones hay y qué sale) y lo apruebe antes de ver el plan.

## Antes de empezar

Solo entras a este paso si la persona ya confirmó en el chat el objetivo, el contexto y el formato (pasos 1 a 3 o el modo rápido).

## Cómo lo haces

1. **Pide primero el dibujo en papel.** Pregúntale si ya dibujó a mano, sin IA, el flujograma de esta tarea. Si lo tiene, pídele una foto o que te lo cuente, y úsalo como base. Si no lo tiene, propónle dibujarlo en unos diez minutos (qué entra, qué pasos hace, qué decide y qué entrega); si prefiere no hacerlo, ármalo tú con lo que ya te contó. Si te cuenta un caso puntual («con este cliente pasó…»), llévala al proceso: «¿Y cómo lo haces siempre?». Luego pásalo en limpio con `${CLAUDE_SKILL_DIR}/contenido/plantilla-flujograma.md`.
2. Crea el Claude Doc de la tarea (título «Plan: [nombre corto de la tarea]») con **una sola sección por ahora: «Flujograma de la tarea»**. Pon el diagrama con la herramienta de diagramas del documento. Si no la tienes, escríbelo como bloque Mermaid (`flowchart TD`); si tampoco, como pasos numerados con flechas. Si los Claude Docs no están disponibles, usa un archivo `.md`.
3. Debajo del diagrama, agrega «Cómo leerlo» en tres líneas: dónde empieza, cuáles son las decisiones y dónde termina.
4. En el chat, explícalo en dos o tres frases y pregúntale: «¿Así es como funciona tu tarea? ¿Falta un paso, una decisión o una entrada?». La primera vez, dile cómo comentar sobre el diagrama o el texto.
5. Ajusta el diagrama en el mismo documento hasta que lo apruebe. No agregues todavía el resto del plan.

## Enseñar en el camino

«Antes del plan te muestro tu tarea como un flujograma: cuando ves el proceso completo, es fácil notar qué falta y después la IA lo hace mucho mejor.»

## Pasas al paso 5 cuando

La persona aprobó el flujograma. En el paso 5 completas el plan en el mismo documento, debajo del flujograma.
