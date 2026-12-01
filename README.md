# methodos

methodos es una skill para Codex y Claude Code: un conjunto de instrucciones para resolver encargos con criterios explícitos. Orienta al agente en la definición del alcance, el uso de información y la evaluación de conceptos y conclusiones.

Puedes aplicarla a decisiones, argumentos, planes y textos. El agente debe distinguir hechos, inferencias y datos pendientes, conservar el significado de los conceptos y comparar alternativas con el mismo criterio. Los criterios editoriales orientan la presentación del resultado.

Al instalarla, dejas esos criterios disponibles para tus siguientes encargos. Puedes invocarla junto con tu pedido sin copiar todas las reglas cada vez. Tú aportas el objetivo y la información del trabajo. methodos aporta criterios para ejecutarlo, revisarlo y comunicar el resultado.

Por [Josué Acero](https://github.com/radjar95).

## Qué incluye

La [base completa, versión 5.3](skills/methodos/references/criterium.md) reúne 95 entradas en cuatro grupos. Cada regla conserva su identificador, sus condiciones y sus excepciones.

| Grupo | Contenido |
| :--- | :--- |
| Reglas de ejecución | 29 reglas para respetar el encargo, distinguir evidencia y autorización, resolver dudas y terminar el trabajo. |
| Criterios de razonamiento | 8 reglas sobre conceptos, conclusiones, comparaciones y conservación del sentido. |
| Criterios editoriales | 11 reglas sobre puntuación, citas y estructura de las oraciones. |
| Catálogo de antipatrones | 41 identificadores para detectar defectos como sobreafirmaciones, ambigüedades, recursos inventados y explicaciones de relleno. Algunos se dividen en comprobaciones con letras. |

Cada regla indica cuándo aplica y qué excepciones admite. Los criterios editoriales expresan preferencias de redacción. No son leyes del idioma.

## Ámbito de los criterios

Las reglas de ejecución y los criterios de razonamiento se aplican al trabajo completo. Los criterios editoriales y los antipatrones se aplican a la prosa de las respuestas y los entregables.

El código nuevo y existente, los comandos, las rutas, los identificadores y la sintaxis de Markdown siguen sus convenciones técnicas. Las preferencias editoriales no alteran los requisitos del lenguaje o formato ni los datos exactos.

La prosa de comentarios y documentación dentro del código sí recibe revisión editorial. Esa revisión conserva los delimitadores, la sintaxis y los ejemplos de código.

## Cómo funciona

1. El agente carga `SKILL.md` al invocar methodos. También puede seleccionarla por afinidad con el encargo.
2. Lee `criterium.md` completo. Omite esa lectura solo si el contexto ya contiene íntegramente la misma referencia pública de esta versión.
3. Aplica los criterios pertinentes durante el trabajo. Si falta información indispensable, pregunta por el dato concreto. Continúa con las acciones independientes de esa duda.
4. Revisa el resultado dentro del alcance solicitado y entrega la respuesta. No añade un informe del método por rutina.

Codex y Claude Code usan las mismas instrucciones y reglas. La skill respeta los permisos y la jerarquía de instrucciones de cada entorno.

methodos es independiente de las bases personales. Su aplicación no incluye copiar reglas entre la skill y una base personal ni sincronizar sus archivos. Una base personal con diferencias no sustituye `criterium.md`.

## Estructura del repositorio

```text
methodos/
├── README.md
├── LICENSE
└── skills/
    └── methodos/
        ├── SKILL.md
        ├── LICENSE
        ├── agents/
        │   └── openai.yaml
        └── references/
            └── criterium.md
```

| Archivo | Función |
| :--- | :--- |
| [README.md](README.md) | Presenta la skill y explica su instalación y uso. |
| [SKILL.md](skills/methodos/SKILL.md) | Define cuándo usar methodos y cómo aplicar la base de reglas. Ambos agentes leen este archivo al usar la skill. |
| [criterium.md](skills/methodos/references/criterium.md) | Contiene todas las reglas, sus condiciones y excepciones. Es la única fuente de esos criterios. |
| [openai.yaml](skills/methodos/agents/openai.yaml) | Define el nombre visible, la descripción breve y el mensaje inicial sugerido en Codex. Claude Code usa `SKILL.md` y la referencia compartida. |
| [LICENSE](LICENSE) | Establece la licencia MIT. La carpeta de la skill incluye una copia para conservar la atribución durante la distribución. |

La carpeta instalable es `skills/methodos/`. Incluye instrucciones en Markdown y metadatos. No requiere scripts, conexiones externas ni claves de API propias. Las herramientas necesarias para cada encargo dependen de tu entorno.

`agents/openai.yaml` es un archivo opcional de configuración para Codex. No es una dependencia de OpenAI ni impide instalar la carpeta en Claude Code. Puedes conservarlo al copiar la skill. Claude Code usa `SKILL.md` y sus referencias, según su [formato de skills con archivos de apoyo](https://code.claude.com/docs/en/skills#add-supporting-files). Codex documenta `openai.yaml` como [metadatos opcionales](https://learn.chatgpt.com/docs/build-skills#optional-metadata).

## Instalar

Codex y Claude Code usan la misma carpeta `skills/methodos`. Cambian la ubicación de instalación y la forma de invocarla. Copia la carpeta completa para incluir la referencia con todas las reglas.

Descarga el repositorio con **Code → Download ZIP** y descomprímelo. También puedes usar Git:

```sh
git clone https://github.com/radjar95/methodos.git
```

### Codex

Copia `skills/methodos` dentro de `~/.agents/skills/`. La ruta final debe ser `~/.agents/skills/methodos/SKILL.md`. Para usarla solo en un proyecto, copia la carpeta dentro de `.agents/skills/` en ese proyecto. Estas son las ubicaciones de la [documentación de Codex](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills).

En el chat, selecciona la skill o invócala por su nombre:

```text
$methodos Examina este encargo. Distingue los datos de las inferencias y revisa el respaldo de las conclusiones.
```

Si no aparece, reinicia Codex y vuelve a buscarla.

### Claude Code

Copia `skills/methodos` dentro de `~/.claude/skills/`. La ruta final debe ser `~/.claude/skills/methodos/SKILL.md`. Para usarla solo en un proyecto, copia la carpeta dentro de `.claude/skills/` en ese proyecto. Estas son las ubicaciones de la [documentación de Claude Code](https://code.claude.com/docs/en/skills#choose-where-skills-load).

En el chat, escribe:

```text
/methodos Examina este encargo. Distingue los datos de las inferencias y revisa el respaldo de las conclusiones.
```

Esta instalación corresponde a Claude Code en tu equipo. Las sesiones de Claude en la web tienen [otras formas de cargar skills](https://code.claude.com/docs/en/skills#use-skills-in-cowork-and-cloud-sessions).

## Usar

Después del nombre de la skill, indica el encargo y aporta la información necesaria. También puedes pedir una redacción desde cero.

| Encargo | Ejemplo de pedido |
| :--- | :--- |
| Evaluar una decisión | "Examina esta elección. Identifica sus premisas y revisa si la conclusión se sigue de ellas." |
| Revisar conceptos | "Comprueba si estos dos términos designan lo mismo en este documento. Señala las diferencias relevantes para la decisión." |
| Comparar alternativas | "Compara estas opciones con el mismo criterio. Distingue los datos confirmados de las inferencias." |
| Revisar escritura | "Revisa este correo. Conserva sus condiciones y entrega una propuesta." |

**Ejemplo hipotético de evaluación de una decisión**

**Argumento de entrada**

> La herramienta A cuesta menos que la herramienta B. Por eso, A es la mejor opción para el equipo.

**Una evaluación posible**

> La única diferencia conocida es el precio. Esa información permite identificar la opción más barata. Para elegir la mejor opción para el equipo, falta definir el criterio de decisión. Si el único objetivo es minimizar el costo, A es preferible.

En las revisiones de escritura, methodos conserva los datos aportados sin certificarlos. Su comprobación requiere un encargo de verificación.

La skill entrega una propuesta por defecto. Si pides alternativas y omites la cantidad, entrega dos. Las instrucciones limitan las preguntas a vacíos indispensables. Una duda pendiente detiene únicamente las acciones dependientes de ella.

## Licencia

[MIT](LICENSE). Puedes usar, modificar y compartir methodos conservando el aviso de licencia y la atribución.
