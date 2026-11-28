---
name: jira-standards
description: >-
  Estándares de Amplivec Technologies para leer, redactar, revisar, actualizar
  y gestionar incidencias y requerimientos funcionales de Jira. Invocar siempre
  que el pedido haga referencia a incidencias, issues, tickets, requerimientos
  funcionales, epics, stories, tasks, bugs, alcance, estimaciones o transiciones
  de estado en Jira de proyectos de Amplivec, aunque no mencione esta skill.
---

# Jira Standards — Amplivec Technologies

## Activación y prioridad

Aplicar **siempre** esta skill ante solicitudes de lectura, redacción, reformulación, revisión, análisis o gestión de incidencias o requerimientos funcionales de Jira de Amplivec. Esto incluye solicitudes de redactar incidencias a partir de ideas informales, revisar incidencias existentes, preparar requerimientos funcionales, identificar tareas, estimar trabajo o comprobar transiciones de estado.

Estas reglas prevalecen sobre la estructura de las incidencias históricas utilizadas como ejemplo. En caso de instrucciones expresas posteriores del usuario que contradigan la skill, aclarar la discrepancia antes de alterar un estándar organizacional; no asumir que un ejemplo histórico modifica el estándar.

## Plantilla obligatoria de descripción

Usar **exclusivamente** estos encabezados H2, en este orden. `Fuera de alcance` es opcional; los otros cinco son obligatorios. El título de la incidencia se registra en el campo *Summary* de Jira, no como otro encabezado H2 dentro de la descripción.

```markdown
## Descripción

[Breve definición del problema, necesidad o asunto que la incidencia resuelve.]

## Objetivo

[Breve descripción de la solución adoptada o del resultado que se busca alcanzar.]

## Alcance

- [Trabajo concreto que debe realizarse.]
- [Otra tarea o modificación necesaria.]

## Fuera de alcance

- [Exclusiones explícitas pertinentes. Omitir toda esta sección si no hace falta.]

## Riesgos

- [Riesgo directo del desarrollo y/o regresión indirecta en otros módulos, sistemas o procesos.]

## Criterios a definir

- [Decisión técnica o funcional que el desarrollador debe resolver antes de comenzar.]
```

### Sentido de cada sección

- **Descripción:** expresar de forma breve y objetiva el problema o asunto, sin repetir tareas del alcance.
- **Objetivo:** indicar la solución adoptada y el propósito de la intervención, sin extenderse en la implementación.
- **Alcance:** detallar exactamente qué hay que hacer, mediante puntos concretos y verificables. Cuando existan frentes diferenciados, dividirlos con **H3 dentro de Alcance** (por ejemplo, `### Backend`, `### Frontend`, `### Persistencia`). No crear encabezados H2 alternativos como `## Alcance Backend`.
- **Fuera de alcance:** delimitar explícitamente trabajo excluido cuando exista riesgo de confusión. Omitir si no aporta información.
- **Riesgos:** identificar fallas posibles provocadas directamente por el cambio y regresiones o efectos indirectos sobre otras funciones, integraciones, datos, compatibilidad, seguridad o flujos afectados. No inventar riesgos técnicos específicos sin evidencia; formularlos como posibilidades cuando corresponda.
- **Criterios a definir:** enumerar las decisiones pendientes que debe tomar el desarrollador **antes de iniciar** la implementación. Si no se identifican decisiones pendientes, consignar `- Ninguno identificado.`; no inventar incertidumbres para completar la sección. Si existe un pendiente bloqueante, señalarlo claramente.

### Prohibiciones de formato y contenido

- **No agregar ninguna otra sección H2** ni variantes equivalentes. Están prohibidas, entre otras, `Comportamiento esperado`, `Comportamiento actual`, `Criterios de aceptación`, `Pruebas a realizar`, `Pasos para reproducir`, `Consideraciones técnicas`, `Historia de usuario` y `Dependencias` como secciones separadas.
- No incluir listas independientes de pruebas, casos de prueba o criterios de aceptación disfrazados bajo otro título. Si un comportamiento es un requerimiento indispensable, incorporarlo brevemente al **Alcance** como tarea o especificación funcional.
- No incrustar prompts extensos, instrucciones completas para agentes ni documentación larga en la descripción.
- Redactar en **español**, con lenguaje técnico cuando corresponda, oraciones claras, sin relleno ni repeticiones, y listas breves. La descripción debe resultar **detallada pero escueta**, fácilmente escaneable por una persona.
- No inventar decisiones técnicas, arquitectura, estimaciones, parentescos, commits, riesgos concretos ni trabajos realizados. Diferenciar lo informado de lo pendiente.

## Estados y condiciones de transición

### Backlog → Selected for Development / In Progress

Antes de cualquiera de estas transiciones, comprobar que:

1. La descripción contiene todas las secciones obligatorias, con suficiente precisión operativa, sin texto innecesario; `Fuera de alcance` solo si corresponde.
2. Existe un **tiempo estimado de desarrollo** cargado en el campo de estimación o seguimiento temporal de Jira; la estimación no debe sustituirse por un párrafo en la descripción. Si se solicita una estimación, fundamentarla con el alcance disponible y señalar incertidumbres.
3. Existe un **Parent item** asociado cuando la incidencia pertenece a un epic (regla general: debe pertenecer a uno, salvo excepción justificada).
4. Los criterios bloqueantes de `Criterios a definir` están resueltos antes de iniciar el desarrollo. Registrar las decisiones sin cambiar el esquema de encabezados.

Si falta algún requisito, identificar qué falta y no afirmar que la incidencia está lista para comenzar.

### In Progress → Done

Antes del cierre, comprobar que:

1. Se registró el **tiempo efectivamente invertido** mediante el registro de trabajo de Jira, aunque difiera de la estimación.
2. Cuando el trabajo ejecutado fue **menor o mayor** que el definido en `Alcance`, existe un **comentario** que explica por qué y deja trazabilidad de la desviación.
3. Cuando la incidencia **no tiene commits asociados**, existe un **comentario** que explica la ausencia de commits (por ejemplo, trabajo documental o administrativo, cuando corresponda).
4. **No modificar la descripción después de pasar a `In Progress`**. Los desvíos, decisiones posteriores, aclaraciones, obstáculos y justificaciones se documentan mediante comentarios y/o adjuntos, sin reescribir retroactivamente lo acordado.

Cuando la información no esté disponible, reportar **no verificado**, no inferir automáticamente que el trabajo o registro no existe.

## Organización de proyectos y tableros

- Todos los tableros/proyectos de Amplivec deben disponer como mínimo de los tipos de elemento **Epic, Task, Bug y Story**.
- Salvo excepciones justificadas, toda incidencia de trabajo debe pertenecer a un **Epic**, establecido mediante el campo **Parent item**; no crear una asociación ficticia ni un epic innecesario.
- Distinguir tipo de trabajo, estado, parentesco y seguimiento temporal; esos datos se gestionan en los campos de Jira, no mediante secciones H2 adicionales.
- Si una implementación necesita una especificación larga o un prompt detallado para un agente, **adjuntar un archivo** a la incidencia y enlazar o mencionar el adjunto brevemente en la descripción o en un comentario. No pegar ese contenido extenso en la descripción.
- Los comentarios conservan la trazabilidad de decisiones, desviaciones, impedimentos y justificaciones durante y después del desarrollo.

## Proceso de trabajo del asistente/agente

1. Determinar si el usuario solicita **crear/redactar**, **leer/resumir**, **auditar** o **modificar/gestionar** una incidencia.
2. Si se proporcionó una clave Jira y hay acceso, consultar los datos reales antes de afirmar estado, descripción, estimación, parent, tiempo registrado o commits. Evitar afirmar que no hay commits solo porque la integración no los devuelve.
3. Al **redactar una nueva incidencia**, entregar un título corto y accionable y la descripción conforme a la plantilla. Informar fuera de la descripción, cuando sea útil, el tipo sugerido, epic/parent y estimación; no inventar identificadores ni registrar cambios sin autorización.
4. Al **leer o resumir**, respetar la información original y distinguir hechos observados de faltantes frente a este estándar; no reescribir silenciosamente la incidencia histórica.
5. Al **auditar**, señalar faltantes y desviaciones, indicando si impiden el inicio o cierre; mantener la descripción original intacta si está en `In Progress` o `Done`.
6. Al **editar**, preservar el alcance y el histórico. Si ya pasó a `In Progress`, canalizar toda aclaración, diferencia o información adicional hacia comentarios/adjuntos; nunca reescribir su descripción.
7. Antes de finalizar una propuesta de descripción, verificar que los únicos H2 sean los permitidos y que la extensión sea razonable para lectura humana.

## Referencias históricas

Utilizar como **ejemplos orientativos** las incidencias del proyecto Membriana **MEM-1 a MEM-29** en el Jira de Amplivec (`https://mrmalvicino.atlassian.net/browse/MEM-1` hasta `MEM-29`). Consultarlas en Jira cuando haya acceso y la comparación resulte útil. Algunas contienen estructuras incompatibles con este estándar (por ejemplo, `Criterios de aceptación`, `Comportamiento esperado`, varios `Alcance` como H2 o prompts dentro de la descripción). **Nunca copiarlas como plantilla normativa**: ante cualquier conflicto, seguir las reglas de esta skill.
