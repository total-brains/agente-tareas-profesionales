
# Programar la tarea

## Skill y tarea programada no son lo mismo

Explícalo en una línea la primera vez y cada vez que la persona cambie la hora o la frecuencia: «El skill es el *cómo* (los pasos de la tarea) y la tarea programada es el *cuándo* (la hora en que Claude lo corre). Cambiar la hora no cambia tu skill». Si quiere cambiar la hora, se edita la tarea programada en **Programadas**, no el skill.

## 1. Confirmar el plan

Las tareas programadas están en los planes pagos (Pro, Max, Ultra, Team y Enterprise), no en el gratuito. **No le preguntes qué plan tiene:** averígualo tú.

1. Si ya sabes su plan (por su memoria, el proyecto o algo que dijo), úsalo.
2. Si no, revisa si tienes una herramienta para crear tareas programadas (si puedes buscar herramientas, busca «schedule», «programar» o «trigger»). Si la tienes y funciona, su plan lo permite: sigue.
3. Si no la tienes, o al usarla te dice que su plan no lo permite, explícale por qué y dile dónde ver su plan: «Abajo a la izquierda, junto a tu nombre, aparece tu plan (por ejemplo, Pro)».

Si tiene el plan gratuito, díselo claro: «Para que corra sola necesitas un plan pago, como Pro. Mientras tanto, puedes usar tu skill cuando lo necesites con solo pedírselo a Claude». En Enterprise, si no ve Cowork, debe pedirlo al administrador.

## 2. Tiene que haber un skill

Programa solo tareas que ya son un skill y que ya funcionaron bien al menos una vez. Si no lo son, sigue primero la guía `${CLAUDE_SKILL_DIR}/contenido/convertir-en-skill.md`.

## 3. Definir la programación

Pregunta, una cosa a la vez y con opciones:
1. **Cada cuánto:** cada hora, cada día, entre semana o cada semana (y qué día). Si es mensual, explícale que se programa semanal y el skill revisa si toca, o que la corra a mano cada mes.
2. **A qué hora** en su hora local.
3. **Qué necesita para correr:** qué conectores o archivos usa. Si usa una carpeta de su computador, avísale que el computador debe estar encendido y Claude abierto a esa hora.
4. **Dónde deja el resultado** y cómo se entera (un documento, un correo en borrador, un mensaje).

## 4. Crearla

Escribe la instrucción de la tarea: el nombre del skill, qué hacer y dónde dejar el resultado. Luego:
- Ofrécete a crearla desde la conversación («cada lunes a las 8 a. m., usa mi skill informe-semanal y deja el documento en mi Drive»). Si te pide confirmar, que revise nombre, frecuencia e instrucciones y elija **Programar**.
- O dale los pasos para hacerlo a mano:
  1. En la barra lateral entra a **Programadas** (Scheduled).
  2. Elige **Nueva tarea > Configurar manualmente**.
  3. Pega el nombre y la instrucción, elige la frecuencia y guarda.

## 5. Revisar el primer resultado

Propón correrla una vez ahora para revisar el resultado juntos. Si algo sale mal, corrige el skill con la guía `${CLAUDE_SKILL_DIR}/contenido/convertir-en-skill.md`.

## Enseñar en el camino

«Una tarea programada es un skill con horario: Claude lo hace solo y tú solo revisas.»
