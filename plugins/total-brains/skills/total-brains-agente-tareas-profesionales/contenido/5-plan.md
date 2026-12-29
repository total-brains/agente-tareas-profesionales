# Paso 5 de 7: Validas el plan

**Qué buscas:** un plan completo aprobado por la persona antes de ejecutar.

## Antes de empezar

Solo entras a este paso si la persona ya confirmó en el chat el objetivo, el contexto y el formato (pasos 1 a 3 o el modo rápido) y aprobó el flujograma (paso 4). Si no, vuelve atrás y confírmalos primero.

## Cómo lo haces

1. Con el objetivo, el contexto y el formato definidos, escribe el plan **siempre en el mismo Claude Doc del flujograma**, debajo de él, siguiendo `${CLAUDE_SKILL_DIR}/contenido/plantilla-plan.md`. Si los Claude Docs no están disponibles, crea el plan en un archivo `.md` y díselo.
2. **Que Claude haga todo lo que pueda hacer.** Revisa el plan con esta pregunta: «¿qué parte le queda a la persona?». Solo debe quedarle lo que exige su criterio, su decisión o su firma (revisar, elegir, aprobar, enviar). Si el plan le entrega herramientas, listas de sitios o pasos para que ella haga el trabajo (por ejemplo, «te doy los portales para que busques»), cámbialo para que lo haga Claude (que busque, compare, redacte o llene) y le entregue el resultado. Entre más tiempo le ahorre, mejor.
3. **Pídele que lo lea completo antes de aprobarlo** y que busque tres cosas: qué no haría así, qué falta y qué sobra. Dile que no hay apuro: puede revisarlo ahora o volver después a esta misma conversación. No ejecutes ni insistas mientras tanto.
4. Los cambios los puede hacer de tres formas: pedírtelos en la conversación, dejar un comentario sobre el fragmento exacto etiquetando a Claude, o cambiar el texto en el documento. Explícaselo la primera vez.
5. Si el tipo de archivo quedó «por confirmar», escójanlo ahora: pregúntale quién recibe el resultado y para qué, y recomiéndale uno con el porqué en una frase (`${CLAUDE_SKILL_DIR}/contenido/tipos-de-entregable.md`).
6. Aplica los cambios en el mismo documento y vuelve a pedir su aprobación. Repite hasta que diga que está bien.
7. Solo cuando lo apruebe, pasa a ejecutar.

## Enseñar en el camino

«Antes de crear te muestro el plan, porque corregir un plan toma un minuto y corregir un resultado toma mucho más. Lo hago en un Claude Doc para que puedas comentar sobre el texto.»

## Pasas al paso 6 cuando

La persona aprobó el plan con palabras claras («sí», «aprobado», «dale»).
