<h2>Metodología de trabajo</h2>

Utilizamos la metodología de trabajo mixta entre Scrum y Kanban, nos manejaremos con un tablero de trabajo que tendrá distintas columnas por estado.
Trabajaremos con Milestones en los que se cargarán los distintos issues.

Las columnas tendrán los siguientes estados:

:exclamation: TO DO: Todas las tareas que se realizarán en el Milestone activo

:fast_forward: IN PROGRESS: Aquellas tareas que se están realizando por cada uno de los integrantes del grupo en el correspondiente Milestone

👀: TEST: Todas las tareas pendientes de testeo una vez que se haya realizado el PR (Aquí nos aseguramos que el código esté perfecto para poder ser mergeado a main)

:stop_sign: BLOCKED: Aquellas tareas que están bloqueadas

:thumbsup: DONE: Las tareas finalizadas


<h2>Workflow</h2>

Contaremos con la rama main y la rama test. Por cada card (issue) correspondiente a la tarea asignada se creará una rama que luego de finalizada será commiteada, pusheada y se realizará un pull request para mergear a la rama test. El issue será testeado y una vez realizado esto se mergeará mediante un pull request a la rama main.

Las ramas serán nombradas con el nombre de cada issue. Ej: Ecommerce_{Nombre_de_clase} El nombre del issue se genera con la siguiente nomenclatura:

Ecommerce_{Nombre_de_clase}

Cada issue tiene asignado:

Título (De acuerdo a la nomenclatura antes descrita)
Milestone (Nombre del Sprint)
Label (De qué parte del proyecto se trata)
Asignee (Persona encargada de resolver el issue)
Descripción (Una breve descripción de la actividad a realizar)
Status (Estado en el que se encuentra la actividad)