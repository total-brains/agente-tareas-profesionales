# Cómo armar el flujograma de una tarea

Usa siempre estos cinco tipos de elemento, con nombres cortos (2 a 5 palabras) y en el idioma de la persona, no en términos técnicos:

| Elemento | Forma | Qué pones |
|---|---|---|
| Inicio y fin | Óvalo | Qué dispara la tarea («Llega el Excel del mes», «Cada viernes») y qué la termina («Informe entregado») |
| Entrada | Documento o datos | El contexto que entra: archivos, plantillas, conectores, datos que da la persona |
| Acción | Rectángulo | Lo que se hace, con verbo: «Leer las citas de mañana», «Calcular variaciones» |
| Decisión | Rombo, con dos salidas (sí / no) | Las preguntas que cambian el camino: «¿El número está completo?», «¿Apruebas el borrador?» |
| Salida | Documento | El entregable y dónde queda |

## Reglas

- Entre 6 y 14 elementos. Si salen más, agrupa acciones parecidas en una.
- Siempre al menos una decisión. Casi toda tarea tiene una revisión de la persona: «¿Apruebas? no → ajusto → vuelve».
- Las decisiones salen de lo que dijo la persona en el contexto (reglas, excepciones, normas). Si no hay ninguna, pregúntale qué casos raros aparecen.
- Si la tarea se repite, termina con: «¿Se repite? sí → skill → (programar)».
- Si la tarea es parte de un flujo más grande (paso 1), muestra el paso anterior y el siguiente en gris, fuera de la tarea.

## Ejemplo (informe de cierre mensual)

```mermaid
flowchart TD
  A([Llega el Excel del mes]) --> B[/Excel + plantilla + informe anterior/]
  B --> C[Revisar que estén todas las hojas]
  C --> D{¿Falta alguna hoja?}
  D -- sí --> E[Pedírsela a la persona] --> C
  D -- no --> F[Calcular variaciones vs. mes anterior]
  F --> G[Redactar las notas según la plantilla]
  G --> H{¿Apruebas el borrador?}
  H -- no --> I[Ajustar] --> H
  H -- sí --> J[/Informe en Word/]
  J --> K{¿Se repite cada mes?}
  K -- sí --> L([Skill + tarea programada])
  K -- no --> M([Fin])
```
