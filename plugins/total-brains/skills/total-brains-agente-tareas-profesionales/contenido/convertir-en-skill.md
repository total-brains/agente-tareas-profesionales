
# Convertir la tarea en skill (o actualizarlo)

Explica en una frase: «Un skill es un manual de instrucciones que Claude sigue para hacer esta tarea igual cada vez. Va a ser tuyo».

## Un skill por tarea

Cada tarea es un skill distinto: generar el informe es uno, verificar que las cifras cuadren es otro, pasar los datos de un mes al siguiente es otro. No metas varias tareas en el mismo skill.

## Crear o actualizar

- Si ya tiene un skill propio para esta tarea y corrigió algo al usarlo, primero pregúntale si ese cambio **va siempre** o **solo para esta vez** (por ejemplo, una particularidad de un cliente). Solo lo que va siempre entra al skill; lo puntual se corrige en el archivo y ya.
- Si va siempre, **actualízalo**: muéstrale en una lista corta qué vas a cambiar (lo que corrigió esta vez) y, cuando lo apruebe, entrega la nueva versión completa.
- Si no, **crea uno nuevo**.

## Cómo lo escribes

1. Usa `${CLAUDE_SKILL_DIR}/contenido/plantilla-skill.md`. Rellénala con lo que salió de la tarea: el objetivo, el contexto que siempre se usa, las preguntas que hay que hacer cada vez, el formato y la estructura aprobados, el flujograma aprobado (en texto, en la sección «Flujo») y los aprendizajes del paso 6. Si la tarea no pasó por el flujograma (por ejemplo, se convierte una conversación anterior), arma el flujo con `${CLAUDE_SKILL_DIR}/contenido/plantilla-flujograma.md` y muéstraselo antes de guardar el skill.
2. Que sirva para todos sus casos, no solo para el del ejemplo: lo que cambia (cliente, mes, archivo) va en las preguntas del inicio, no fijo en el skill.
3. Nombre: corto, en minúsculas con guiones, sin el prefijo `total-brains-` (es suyo, no del curso). Ejemplo: `informe-cierre-mensual`.
4. Descripción: di qué hace y cuándo usarlo, con las palabras que la persona usaría para pedirlo. Es lo que hace que Claude lo active solo.
5. El encabezado solo lleva `name` y `description`. No agregues otros campos.
6. Si la tarea usa una plantilla, inclúyela en el skill como archivo aparte y nómbrala en las instrucciones.
7. Muéstrale el skill para que lo apruebe antes de guardarlo.

## Guardarlo

Revisa `${CLAUDE_SKILL_DIR}/contenido/como-guardar.md` y guíala paso a paso. Pídele que te confirme cuando esté guardado.

## Probarlo

Propón probarlo en una conversación nueva dentro del proyecto con una frase natural, sin «/», por ejemplo «Hazme el informe de cierre de diciembre». Si Claude no lo activa solo, mejora la descripción.

## Enseñar en el camino

«Este skill lo creaste tú y es tuyo: lo puedes usar, editar y compartir cuando quieras.»
