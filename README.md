# methodos

Criterio de trabajo y escritura para agentes de IA.

Una skill para Codex y Claude Code. Reúne mis reglas para redactar, revisar textos y resolver encargos. Define cómo tratar el alcance, las premisas y la evidencia. También establece decisiones editoriales concretas para escribir en español.

Por [Josué Acero](https://github.com/radjar95). [Portafolio](https://josueacero.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/josu%C3%A9-a-3a8568240/)

## Qué incluye

La [base completa, versión 5](skills/methodos/references/base-v5.md) organiza los criterios en cuatro grupos. Cada regla conserva su identificador, sus condiciones y sus excepciones.

| Grupo | Contenido |
| :--- | :--- |
| Reglas de ejecución | 29 reglas para respetar el encargo, distinguir evidencia y autorización, resolver dudas y cerrar el trabajo. |
| Criterio intelectual | 8 reglas sobre conceptos, conclusiones, comparaciones y conservación del sentido. |
| Decisiones editoriales | 13 reglas sobre tratamiento, puntuación y estructura de las oraciones. |
| Catálogo de antipatrones | 41 identificadores para detectar defectos como sobreafirmaciones, ambigüedades, recursos inventados y explicaciones de relleno. Algunos se dividen en comprobaciones con letras. |

Estas reglas expresan un criterio editorial propio. No son leyes del idioma. La skill distingue una revisión de escritura, una verificación de hechos y una exploración creativa. Cada encargo conserva su alcance.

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

La skill entrega una propuesta por defecto. Si pides alternativas sin indicar una cantidad, entrega dos. Las instrucciones limitan las preguntas a vacíos indispensables. Una duda pendiente detiene únicamente las acciones dependientes de ella.

## Archivos

| Archivo | Función |
| :--- | :--- |
| [SKILL.md](skills/methodos/SKILL.md) | Indica cuándo y cómo aplicar los criterios. |
| [base-v5.md](skills/methodos/references/base-v5.md) | Contiene todas las reglas de la base editorial. |
| [openai.yaml](skills/methodos/agents/openai.yaml) | Define el nombre y la descripción de la skill en Codex. |

methodos contiene instrucciones en Markdown. No requiere scripts, conexiones externas ni claves de API. Las herramientas necesarias para cada encargo dependen de tu entorno.

## Licencia

[MIT](LICENSE). Puedes usar, modificar y compartir methodos conservando el aviso de licencia y la atribución.
