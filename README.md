# methodos

Criterio de trabajo y escritura para agentes de IA.

methodos es una skill para Codex y Claude Code: un conjunto de instrucciones y referencias. El agente las carga al resolver un encargo. Aquí encuentra criterios para interpretar el pedido, evaluar el respaldo de sus afirmaciones y escribir en español.

La base conecta las decisiones de trabajo con las decisiones de escritura. El agente distingue los datos aportados, las inferencias y la información pendiente cuando esa diferencia afecta una decisión. Durante la revisión, debe conservar el sentido del original, sus condiciones y su grado de certeza. Las reglas editoriales orientan la formulación de la respuesta y permiten detectar defectos concretos.

Puedes usarla para escribir un correo, revisar contenido de producto, examinar un argumento o planificar un entregable. El pedido determina el trabajo. Una revisión de redacción conserva los datos sin certificarlos. Una verificación requiere fuentes o comprobaciones. Una exploración creativa permite inventar dentro del alcance autorizado.

methodos no aporta hechos sobre tu producto ni una voz de marca. Esos recursos dependen del encargo. Sus reglas orientan el comportamiento del agente, pero no garantizan una respuesta correcta. La revisión del resultado sigue siendo necesaria.

Por [Josué Acero](https://github.com/radjar95).

## Qué incluye

La [base completa, versión 5](skills/methodos/references/base-v5.md) organiza los criterios en cuatro grupos. Cada regla conserva su identificador, sus condiciones y sus excepciones.

| Grupo | Contenido |
| :--- | :--- |
| Reglas de ejecución | 29 reglas para respetar el encargo, distinguir evidencia y autorización, resolver dudas y cerrar el trabajo. |
| Criterios de razonamiento | 8 reglas sobre conceptos, conclusiones, comparaciones y conservación del sentido. |
| Decisiones editoriales | 13 reglas sobre tratamiento, puntuación y estructura de las oraciones. |
| Catálogo de antipatrones | 41 identificadores para detectar defectos como sobreafirmaciones, ambigüedades, recursos inventados y explicaciones de relleno. Algunos se dividen en comprobaciones con letras. |

Estas reglas expresan un criterio editorial propio. No son leyes del idioma. Incluyen el uso del tuteo, decisiones de puntuación y límites para las preguntas de aclaración. Cada regla indica cuándo aplica y qué excepciones admite.

## Cómo funciona

1. El agente carga `SKILL.md` al invocar methodos. También puede seleccionarla por afinidad con el encargo.
2. Lee la base completa de reglas. Si su contenido íntegro ya está disponible en la conversación, lo utiliza sin leerlo de nuevo.
3. Aplica los criterios pertinentes durante el trabajo. Si falta información indispensable, pregunta por el dato concreto. Continúa con las acciones independientes de esa duda.
4. Revisa el resultado dentro del alcance solicitado y entrega la respuesta. No añade un informe del método por rutina.

El mismo núcleo sirve para Codex y Claude Code. La skill respeta los permisos y la jerarquía de instrucciones de cada entorno.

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
            └── base-v5.md
```

| Archivo | Función |
| :--- | :--- |
| [README.md](README.md) | Presenta la skill y explica su instalación y uso. |
| [SKILL.md](skills/methodos/SKILL.md) | Define cuándo usar methodos y cómo aplicar la base de reglas. Es el punto de entrada para ambos agentes. |
| [base-v5.md](skills/methodos/references/base-v5.md) | Contiene todas las reglas, sus condiciones y excepciones. Es la única fuente de esos criterios. |
| [openai.yaml](skills/methodos/agents/openai.yaml) | Define el nombre visible, la descripción breve y el mensaje inicial sugerido en Codex. Claude Code usa `SKILL.md` y la referencia compartida. |
| [LICENSE](LICENSE) | Establece la licencia MIT. La carpeta de la skill incluye una copia para conservar la atribución durante la distribución. |

La carpeta instalable es `skills/methodos/`. Incluye instrucciones en Markdown y metadatos. No requiere scripts, conexiones externas ni claves de API propias. Las herramientas necesarias para cada encargo dependen de tu entorno.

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
$methodos Revisa este texto. Conserva los hechos y las condiciones del original.
```

Si no aparece, reinicia Codex y vuelve a buscarla.

### Claude Code

Copia `skills/methodos` dentro de `~/.claude/skills/`. La ruta final debe ser `~/.claude/skills/methodos/SKILL.md`. Para usarla solo en un proyecto, copia la carpeta dentro de `.claude/skills/` en ese proyecto. Estas son las ubicaciones de la [documentación de Claude Code](https://code.claude.com/docs/en/skills#choose-where-skills-load).

En el chat, escribe:

```text
/methodos Revisa este texto. Conserva los hechos y las condiciones del original.
```

Esta instalación corresponde a Claude Code en tu equipo. Las sesiones de Claude en la web tienen [otras formas de cargar skills](https://code.claude.com/docs/en/skills#use-skills-in-cowork-and-cloud-sessions).

## Usar

Después del nombre de la skill, indica el encargo y aporta el texto o los datos necesarios. También puedes pedir una redacción desde cero.

| Encargo | Ejemplo de pedido |
| :--- | :--- |
| Revisar escritura | "Revisa este correo. Conserva sus condiciones y entrega una propuesta." |
| Examinar un argumento | "Revisa si esta conclusión se sostiene con los datos del documento." |
| Redactar | "Escribe el aviso con estos datos. Si falta información indispensable, pregunta por ella." |
| Explorar alternativas | "Propón alternativas para este título sin cambiar su significado." |

Por ejemplo, en una revisión de escritura:

**Texto de entrada**

> El informe será enviado por el equipo el viernes, siempre y cuando los datos estén completos.

**Una revisión posible**

> El equipo enviará el informe el viernes si los datos están completos.

La revisión conserva el responsable, la fecha y la condición. No certifica esos datos. Para comprobarlos, el encargo debe incluir su verificación.

La skill entrega una propuesta por defecto. Si pides alternativas y omites la cantidad, entrega dos. Las instrucciones limitan las preguntas a vacíos indispensables. Una duda pendiente detiene únicamente las acciones dependientes de ella.

## Licencia

[MIT](LICENSE). Puedes usar, modificar y compartir methodos conservando el aviso de licencia y la atribución.
