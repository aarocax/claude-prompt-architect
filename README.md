# Claude Prompt Architect

**Ingeniería de prompts especializada en Claude de Anthropic, desde ChatGPT.**

- **Versión documentada:** [1.1.0](https://github.com/aarocax/claude-prompt-architect/releases/tag/v1.1.0)
- **Repositorio:** [aarocax/claude-prompt-architect](https://github.com/aarocax/claude-prompt-architect)
- **Distribución:** plugin privado de ChatGPT, sujeto a los permisos del espacio de trabajo.
- **Idioma:** español por defecto; se pueden producir prompts en español, inglés u otros idiomas solicitados.

## Índice

- [Qué es y para qué sirve](#qué-es-y-para-qué-sirve)
- [Requisitos](#requisitos)
- [Instalación en ChatGPT](#instalación-en-chatgpt)
- [Primer uso](#primer-uso)
- [Modalidades de trabajo](#modalidades-de-trabajo)
- [Uso con Claude.ai, Claude API y Claude Code](#uso-con-claudeai-claude-api-y-claude-code)
- [Formato de respuesta y evaluación](#formato-de-respuesta-y-evaluación)
- [Actualizaciones y sincronización con GitHub](#actualizaciones-y-sincronización-con-github)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Solución de problemas](#solución-de-problemas)
- [Limitaciones y privacidad](#limitaciones-y-privacidad)
- [Documentación de referencia](#documentación-de-referencia)

## Qué es y para qué sirve

Claude Prompt Architect es un plugin para ChatGPT que incorpora una habilidad (*skill*) de ingeniería de prompts. Actúa como ingeniero sénior especializado en Claude y transforma necesidades, instrucciones y documentos en prompts precisos, reutilizables, verificables y adaptados al entorno de destino.

Ofrece seis modalidades: **CREAR**, **OPTIMIZAR**, **AUDITAR**, **COMPARAR**, **CONTEXTO** y **PROMPT DE REQUISITOS**. Las cuatro primeras sirven para tareas de cualquier ámbito; las dos últimas facilitan el trabajo con proyectos y requisitos de software.

Se basa en recomendaciones oficiales de Anthropic, seleccionando técnicas como instrucciones claras, delimitación entre datos e instrucciones, etiquetas XML cuando aportan valor, ejemplos *few-shot*, formatos de salida y criterios de aceptación. No añade complejidad por defecto.

> **Importante:** el plugin se ejecuta en ChatGPT; Claude es el destino de los prompts que genera. No incluye una conexión directa con Anthropic, no ejecuta automáticamente los prompts en Claude y no necesita un servidor MCP ni claves de API para funcionar.

## Requisitos

Para **utilizar** el plugin:

- Una cuenta de ChatGPT con acceso a plugins y al espacio de trabajo o distribución autorizada que contiene Claude Prompt Architect.
- Permiso para instalar o utilizar el plugin según la configuración de ese espacio.
- Acceso a Claude por separado, únicamente si se desea ejecutar allí el prompt generado. Para diseñar prompts no es obligatorio disponer de una cuenta de Claude.

Para **instalar una copia nueva desde el repositorio** o administrar las actualizaciones:

- Una cuenta de GitHub con acceso de lectura al repositorio privado.
- Opcionalmente, Git instalado para clonar el código y preparar un paquete ZIP.
- Permisos de administración o edición en ChatGPT según la operación y la modalidad de instalación elegida.

El plugin no requiere instalar Node.js, Python ni ningún servicio externo. La disponibilidad de las opciones de ChatGPT depende del plan, del rol, del espacio de trabajo y de la interfaz utilizada. Las instrucciones siguientes se centran en **ChatGPT web**; no es necesario instalar la aplicación de escritorio.

## Instalación en ChatGPT

### A. Instalar o seleccionar el plugin ya existente (recomendado)

Sigue este procedimiento si el plugin ya fue creado en ChatGPT o alguien autorizado lo ha compartido contigo. **No importes otro ZIP ni crees un nuevo plugin en este caso.**

1. Accede a [ChatGPT](https://chatgpt.com/) e inicia sesión.
2. Selecciona el espacio de trabajo en el que el plugin está disponible.
3. Abre **Plugins** desde la barra lateral (según la interfaz, puede aparecer dentro de **Customize / Personalizar**), o visita el [directorio de plugins](https://chatgpt.com/plugins).
4. Busca `Claude Prompt Architect`. Revisa las secciones de tu espacio, **Personal** o **Installed / Instalados**, según estén disponibles.
5. Abre la ficha del plugin y verifica el nombre, la descripción y, si se muestra, la versión.
6. Si aún no está instalado, pulsa **Install plugin / Instalar** o el botón `+`. Si ya aparece instalado, no repitas el proceso. Asegúrate de que está habilitado.
7. Inicia una conversación nueva y selecciónalo siguiendo las instrucciones de [primer uso](#primer-uso).

El enlace de la instancia original de este proyecto es [Claude Prompt Architect en ChatGPT](https://chatgpt.com/plugins/Plugin_7dee18fe0b188191b5c4a3b571281a9f). Solo funcionará para usuarios con acceso a ella. Tener acceso al código en GitHub no concede automáticamente acceso al plugin de ChatGPT.

Si hay dos resultados con el mismo nombre, comprueba el identificador de la URL, la versión y el origen antes de instalar. No elimines ni reemplaces la instancia original como método de instalación.

### B. Instalar por primera vez desde GitHub mediante ZIP

Utiliza esta alternativa si todavía no existe una instancia autorizada en el destino. Se trata de una instalación nueva, no de una actualización de la instancia original.

1. Abre las [releases del repositorio](https://github.com/aarocax/claude-prompt-architect/releases) y elige una versión estable. Si no hay un paquete específico del plugin adjunto a la release, genera el ZIP desde la etiqueta Git, como se indica a continuación.
2. Desde una terminal con acceso al repositorio, clona el proyecto (omite el clonado si ya tienes una copia local):

    ```bash
    git clone https://github.com/aarocax/claude-prompt-architect.git
    cd claude-prompt-architect
    git fetch --tags
    ```

3. Genera un archivo con los componentes del plugin de la versión elegida, sin incluir `.git`, el README ni la configuración de marketplace:

    ```bash
    git archive --format=zip \
      --output=../claude-prompt-architect-1.1.0.zip \
      v1.1.0 plugin.json .codex-plugin skills
    ```

    Verifica que `plugin.json`, `.codex-plugin/plugin.json` y `skills/` están en la raíz del ZIP. En Ubuntu puedes revisar el contenido con `unzip -l ../claude-prompt-architect-1.1.0.zip`.

4. En un espacio administrado, abre la [consola de administración](https://admin.openai.com/), selecciona el espacio y entra en **Plugins → Add → Upload plugin**, si tu cuenta tiene permiso y la opción está disponible. Selecciona el ZIP. Si la interfaz permite importar plugins personales, busca **Plugins → Add ZIP file** para crear una copia personal.
5. Revisa la versión, las habilidades incluidas y la política de acceso. Habilita la instalación solo para las personas autorizadas.
6. Instala el plugin desde su ficha, abre una conversación nueva y ejecuta una prueba de CREAR.

Si la opción de cargar ZIP no aparece, solicita ayuda al administrador. Otra vía admitida para crear plugins es **Plugin Creator**; no pidas crear una instancia nueva si lo que necesitas es actualizar una existente.

Una copia importada tiene su propia identidad y no hereda los permisos ni las actualizaciones de la instancia de origen. Si se pretende mantener una instalación administrada sincronizada automáticamente, utiliza el procedimiento de [GitHub](#actualizaciones-y-sincronización-con-github).

## Primer uso

1. Abre una conversación nueva en ChatGPT.
2. Escribe `@` en el cuadro de mensaje, busca **Claude Prompt Architect** y selecciona el plugin de la lista. Según la interfaz, también puedes elegirlo desde `+` o el selector de plugins. No basta con escribir el nombre si no se ha seleccionado una mención disponible; ChatGPT también puede elegir un plugin instalado a partir de la petición, pero mencionarlo explícitamente reduce la ambigüedad.
3. A continuación, describe la necesidad o pega el prompt que quieres revisar. Indica el modo si ya lo conoces.
4. Revisa las preguntas, supuestos, marcadores y resultado que devuelva el plugin.
5. Copia el prompt final en Claude y completa las variables pendientes, si procede.

Ejemplo de primera petición (selecciona primero la mención del plugin):

```text
CREAR. Diseña un prompt para Claude.ai que transforme notas de reuniones
comerciales en un resumen con decisiones, tareas, responsables y fechas.
Si falta un responsable o una fecha, indícalo como pendiente.
Entrega el prompt en español y propone una prueba de validación breve.
```

Resultado esperado: un prompt listo para copiar, una descripción breve de sus decisiones de diseño y una prueba con criterios observables. Si no conoces el modelo exacto de Claude, puedes omitirlo: el plugin debe declarar esa incertidumbre en lugar de inventar una versión o parámetros específicos.

No se necesita un comando especial de activación ni un formulario: los modos son instrucciones en lenguaje natural. El plugin también puede inferir el modo de una solicitud normal.

## Modalidades de trabajo

| Modalidad | Entrada principal | Resultado esperado |
| --- | --- | --- |
| **CREAR** | Idea, necesidad o tarea | Prompt completo y reutilizable |
| **OPTIMIZAR** | Prompt existente | Versión mejorada que conserva su intención y restricciones |
| **AUDITAR** | Prompt a revisar | Hallazgos priorizados, evidencias, impacto y correcciones |
| **COMPARAR** | Objetivo y restricciones | Al menos dos alternativas completas, condiciones de uso y pruebas equivalentes |
| **CONTEXTO** | Información de un proyecto | Bloque `CONTEXTO_PROYECTO` coherente y pendiente de aprobación explícita cuando corresponda |
| **PROMPT DE REQUISITOS** | Contexto y requisitos de software | Prompt de auditoría de requisitos, con trazabilidad y criterios verificables |

### 1. CREAR — generar un prompt desde cero

Úsalo cuando tienes una necesidad pero todavía no has redactado instrucciones para Claude.

```text
CREAR para Claude.ai.
Necesito un prompt que clasifique solicitudes de soporte en incidencia,
consulta y petición de mejora, asignando prioridad y justificación breve.
No debe inventar información: si faltan datos, marca el caso como pendiente.
La salida debe ser una tabla con ID, categoría, prioridad y justificación.
```

Obtendrás una instrucción autocontenida con su contrato de entrada y salida. Si hace falta, el plugin formulará preguntas concretas o declarará supuestos.

### 2. OPTIMIZAR — mejorar un prompt existente

Úsalo si ya tienes un prompt y deseas aumentar su claridad, precisión y consistencia sin cambiar la finalidad.

```text
OPTIMIZAR para Claude Code, en modo de solo lectura.
Objetivo: revisar la arquitectura de un repositorio y proponer mejoras.
Prompt actual:
«Revisa mi proyecto, detecta errores en la arquitectura y dime cómo mejorarlo».
Conserva el objetivo, no permitas modificar archivos ni ejecutar despliegues.
Define un formato de informe y exige evidencias con rutas verificables.
```

El plugin debe entregar una versión íntegra, conservar las restricciones y distinguir los cambios de estructura de los que afecten a los requisitos.

### 3. AUDITAR — detectar problemas

Úsalo si quieres averiguar por qué un prompt es ambiguo, contradictorio o poco robusto antes de reescribirlo.

```text
AUDITAR este prompt para Claude.ai:
«Resume todo el informe en una sola frase. Incluye todos los detalles,
las cifras, los argumentos y las excepciones. No omitas nada».
Identifica contradicciones, impacto, gravedad y propuestas de corrección.
Solo quiero el diagnóstico, no reescribas todavía el prompt.
```

Resultado esperado: hallazgos vinculados a los fragmentos afectados, con impacto y corrección propuesta. Una auditoría puede incluir una versión corregida si se solicita; no debe inventar problemas.

### 4. COMPARAR — elegir una estrategia de prompting

Úsalo cuando tienes varias maneras de formular una tarea o quieres comparar enfoques por dificultad, consistencia o coste.

```text
COMPARAR dos enfoques para Claude API que extraigan campos de facturas:
A) instrucciones directas y formato de salida explícito;
B) instrucciones más ejemplos few-shot.
Ambos deben conservar los mismos requisitos: campos ausentes como null,
sin extrapolar valores y con los mismos casos de prueba.
Entrega las dos variantes, sus ventajas y limitaciones, y una prueba A/B.
```

Obtendrás alternativas completas, condiciones en las que conviene cada enfoque y un método de evaluación común. No se debe declarar un ganador empírico sin resultados de ejecución.

### 5. CONTEXTO — construir y validar el contexto de un proyecto

Úsalo cuando necesitas entender y fijar el marco de un proyecto antes de diseñar otros prompts. El flujo realiza una entrevista gradual de hasta tres preguntas por turno cuando sean necesarias.

```text
CONTEXTO.
Estoy diseñando una aplicación de gestión de incidencias para una empresa.
Los empleados crean incidencias; un supervisor las asigna a técnicos.
Quiero construir un contexto de proyecto reutilizable antes de auditar
los requisitos. Pregunta de forma progresiva y no inventes decisiones.
```

El bloque resultante puede incluir objetivo, actores, alcance, exclusiones, reglas, permisos, integraciones, restricciones y decisiones abiertas. Los datos se distinguen con los estados **CONFIRMADO**, **PENDIENTE DE VALIDAR**, **NO DEFINIDO** y **NO APLICA**.

Revisa el borrador y confirma o corrige expresamente el contexto. Una declaración confirmada por el usuario no implica verificación independiente. Guarda el bloque `CONTEXTO_PROYECTO` para reutilizarlo, especialmente en otra conversación: no se presupone memoria entre chats.

### 6. PROMPT DE REQUISITOS — diseñar un prompt de análisis de requisitos

Úsalo para preparar instrucciones para que Claude contraste requisitos de software entre sí y con el contexto del proyecto. Puedes utilizar CONTEXTO antes, pero no es obligatorio si ya dispones de un contexto suficiente o quieres una plantilla con marcadores.

```text
PROMPT DE REQUISITOS para Claude.ai.
Contexto aprobado: solo los administradores pueden eliminar registros.
REQ-001: los usuarios estándar pueden eliminar sus propios registros.
REQ-002: la aplicación registra las eliminaciones en una bitácora.
Prepara un prompt que detecte inconsistencias, cite IDs y fragmentos,
separe gravedad de certeza y proponga correcciones y criterios de aceptación.
No realices tú la auditoría; entrega únicamente el prompt para Claude.
```

El prompt debe preservar los identificadores y textos de requisitos, distinguir la evidencia de las hipótesis, y permitir identificar contradicciones, omisiones, ambigüedades, duplicados, conflictos de permisos o reglas y problemas de verificabilidad.

Si no se aportan documentos, una versión reutilizable puede contener `{{CONTEXTO_PROYECTO}}` y `{{REQUISITOS_PROYECTO}}`. Puedes sustituirlos al ejecutar el prompt. El modo genera instrucciones de auditoría, no una auditoría ejecutada por defecto.

## Uso con Claude.ai, Claude API y Claude Code

| Entorno de destino | Cómo utilizar el resultado |
| --- | --- |
| **Claude.ai** | Copia el bloque completo del prompt en una conversación de Claude. Adjunta las fuentes necesarias y completa los marcadores. |
| **Claude API** | Solicita una separación entre SYSTEM (si hay directrices estables) y USER (tarea, entradas y documentos). Incorpora cada parte en el campo que corresponda a tu integración. Para Messages API, las directrices de sistema se configuran mediante `system`, no como un mensaje con `role: system`. Verifica modelo, parámetros y formato admitido en las guías oficiales antes de ejecutar. |
| **Claude Code** | Copia las instrucciones en tu sesión de Claude Code. Especifica el repositorio, los archivos, las herramientas y los permisos reales, así como qué puede leerse o modificarse y cómo debe verificarse el trabajo. |
| **Otros entornos** | Indica las restricciones de la interfaz, el modelo y las capacidades disponibles. No presupongas herramientas que el entorno no tiene. |

Para obtener una respuesta directamente utilizable, añade por ejemplo: `Destino: Claude.ai. Idioma del prompt: inglés. Devuelve únicamente el prompt final.`

## Formato de respuesta y evaluación

En CREAR, OPTIMIZAR y las iteraciones, la respuesta suele contener:

1. **Prompt optimizado:** texto completo listo para copiar. Para API puede dividirse en SYSTEM y USER.
2. **Decisiones de optimización:** explicación breve de las técnicas, decisiones de diseño, supuestos materiales y, cuando corresponda, fuentes consultadas.
3. **Variables pendientes:** marcadores que realmente aparecen en el prompt, como `{{ENTRADA}}`, `{{CONTEXTO}}` o `{{REQUISITOS_PROYECTO}}`. Se omiten si no existen.
4. **Validación recomendada:** casos de prueba y criterios observables para evaluar el resultado.

AUDITAR, COMPARAR y CONTEXTO tienen formatos propios adaptados a su objetivo. Para recibir solo un bloque listo para copiar, pide explícitamente **«Devuelve únicamente el prompt final»**.

La revisión considera claridad, cobertura, consistencia, formato, robustez, economía de tokens y adaptación a Claude. Una revisión teórica no acredita que el prompt haya sido ejecutado ni que haya mejorado empíricamente la precisión.

### Probar y mejorar un prompt

1. Define un resultado correcto y uno o dos casos de entrada representativos.
2. Guarda el prompt generado y ejecútalo manualmente en Claude con el modelo y entorno de destino.
3. Evalúa el resultado con los mismos criterios de aceptación (exactitud, cobertura, formato, manejo de datos ausentes y ausencia de invenciones).
4. Regresa a ChatGPT y selecciona Claude Prompt Architect. Aporta el prompt, los casos, el modelo utilizado, la respuesta observada y qué esperabas.
5. Solicita una optimización focalizada y repite las pruebas con las mismas entradas y configuración, en la medida de lo posible.

Ejemplo:

```text
OPTIMIZAR a partir de resultados reales.
Modelo y entorno utilizados: [indicar].
Prompt anterior: [pegar].
Entrada de prueba: [pegar].
Respuesta de Claude: [pegar].
Resultado esperado: [describir criterios].
Se omitieron los responsables y se inventó una fecha.
Corrige únicamente los problemas observados y conserva el resto.
```

### Comprobación rápida después de instalar o actualizar

Usa conversaciones nuevas y selecciona el plugin explícitamente. Comprueba los seis ejemplos anteriores o variantes equivalentes. Considera satisfactoria la comprobación si CREAR entrega un prompt utilizable, OPTIMIZAR respeta el objetivo, AUDITAR fundamenta sus hallazgos, COMPARAR devuelve alternativas equivalentes, CONTEXTO no marca como aprobado un borrador sin confirmación y PROMPT DE REQUISITOS mantiene la trazabilidad sin ejecutar el análisis por defecto.

Estas comprobaciones verifican el comportamiento del skill dentro de ChatGPT. Para evaluar si los prompts funcionan en Claude es necesaria una prueba separada allí.

## Actualizaciones y sincronización con GitHub

El repositorio puede utilizarse como fuente de verdad para el código del plugin. Crear una etiqueta, una release o hacer `git push` **no actualiza por sí solo** un plugin de ChatGPT que todavía no está vinculado a GitHub.

### Opción 1: actualizar manualmente la instancia existente

Si el plugin sigue gestionado manualmente, modifica los archivos del repositorio, aumenta la versión de `plugin.json` y `.codex-plugin/plugin.json` de forma coherente, genera y revisa el paquete de la nueva versión y abre la ficha del plugin original en ChatGPT. Utiliza **Upload new version / Cargar nueva versión** si está disponible y tienes permisos; alternativamente, solicita una actualización con **Plugin Creator** identificando inequívocamente la instancia existente y adjuntando los cambios.

Emplea la opción de editar o actualizar, no la opción de agregar un plugin. Si se han eliminado archivos del código fuente, comprueba que la actualización elimina también los archivos obsoletos. Verifica el resultado y prueba las modalidades afectadas antes de usar la nueva versión.

### Opción 2: vincular un marketplace de GitHub (recomendado para administración centralizada)

OpenAI documenta la importación y sincronización de marketplaces de GitHub, incluidos repositorios privados, para administradores de espacios con esta función habilitada: [Import and sync plugins from GitHub](https://learn.chatgpt.com/docs/enterprise/plugin-management).

Un marketplace es un catálogo JSON que referencia los paquetes de plugins. Para este proyecto, si todavía no existe, crea `.agents/plugins/marketplace.json` en la raíz del repositorio. Antes de importar, verifica que `main` contiene el paquete estable y que ambos manifiestos son correctos.

Ejemplo para **migrar la instancia original de Claude Prompt Architect** al control de GitHub, conservando su identidad:

```json
{
  "name": "claude-prompt-architect-marketplace",
  "interface": {
    "displayName": "Claude Prompt Architect"
  },
  "plugins": [
    {
      "name": "claude-prompt-architect",
      "pluginId": "Plugin_7dee18fe0b188191b5c4a3b571281a9f",
      "source": {
        "source": "url",
        "url": "https://github.com/aarocax/claude-prompt-architect.git",
        "ref": "main"
      },
      "policy": {
        "installation": "AVAILABLE",
        "authentication": "ON_INSTALL"
      },
      "category": "Productivity"
    }
  ]
}
```

> El `pluginId` de este ejemplo corresponde a la instancia original. Úsalo solo en su mismo espacio de trabajo, después de comprobar el identificador real en la URL de la ficha y su nombre. Si administras otra instancia existente, usa su propio ID. Para importar como plugin nuevo en un espacio diferente, omite ese campo **solo si realmente deseas una nueva identidad**. No sirve para actualizar un plugin administrado por otro origen de GitHub. La política efectiva de acceso se administra en ChatGPT, no se impone mediante los campos de política del JSON.

1. Guarda el archivo en `.agents/plugins/marketplace.json`, haz commit y súbelo a `main`.
2. Como administrador, abre [Admin](https://admin.openai.com/) → **Plugins → Add → Import marketplace**.
3. Introduce `https://github.com/aarocax/claude-prompt-architect` como origen, deja **Path** vacío (el catálogo está en la raíz del repositorio) y utiliza `main` como rama. Una etiqueta o un commit fijo puede impedir recibir futuras actualizaciones.
4. Autoriza en ChatGPT una conexión de GitHub con permisos de lectura para el repositorio. Es una autorización independiente de las credenciales de GitHub CLI de tu ordenador.
5. Revisa **Import results** y comprueba la identidad, versión, instalación y acceso de la instancia migrada. Si aparece un error, resuélvelo antes de reintentar o crear otra copia.
6. Después de la configuración, los marketplaces nuevos buscan actualizaciones diariamente. Puedes solicitar una sincronización desde **Admin → Plugins → Marketplaces → seleccionar marketplace → Sync now**. Revisa el informe incluso si se indica que ha finalizado; una entrada puede haber fallado aunque el proceso global esté completo.

Una migración correcta mantiene el ID y la configuración del espacio de trabajo, pero las futuras actualizaciones deben realizarse desde GitHub, no por sustitución manual de ZIP. No borres el marketplace para desconectar o solucionar un error: eliminarlo puede eliminar también los plugins importados. Si la función no aparece en tu espacio, continúa con el procedimiento manual. No es necesario instalar un MCP ni configurar GitHub Actions para la sincronización nativa.

### Flujo de trabajo para una versión nueva

1. Desarrolla cambios en una rama independiente, revisa los archivos y ejecuta las pruebas.
2. Incrementa coherentemente la versión de ambos manifiestos, por ejemplo `1.1.1` para una corrección. Considera establecer `main` como rama estable protegida.
3. Integra los cambios aprobados en `main` y súbelos a GitHub. Si ya está habilitada la sincronización, estos cambios podrán distribuirse antes de crear la release.
4. Cuando la versión sea estable, etiqueta el commit correspondiente y crea una release en GitHub con sus notas de cambios.
5. Sincroniza (si está configurado el marketplace) o actualiza manualmente el plugin y verifica las seis modalidades en ChatGPT.

Ejemplo, después de haber editado y probado la nueva versión en `main`:

```bash
# Revisar cambios antes de incorporarlos
git status
git diff

# Confirmar y subir los archivos del plugin
git add plugin.json .codex-plugin/plugin.json skills/
git commit -m "Improve Claude Prompt Architect v1.1.1"
git push origin main

# Etiquetar el commit publicado
git tag -a v1.1.1 -m "Claude Prompt Architect 1.1.1"
git push origin v1.1.1
```

Convención de versionado recomendada: `1.1.1` correcciones compatibles, `1.2.0` nuevas funciones compatibles y `2.0.0` cambios incompatibles. Mantén sincronizados los números de versión de los manifiestos y conserva las etiquetas de las releases anteriores. Si necesitas revertir un cambio, prepara una nueva versión superior con las correcciones o con el comportamiento estable restaurado; no sobrescribas una etiqueta ya publicada.

## Estructura del proyecto

```text
claude-prompt-architect/
├── README.md
├── plugin.json
├── .codex-plugin/
│   └── plugin.json
├── .agents/
│   └── plugins/
│       └── marketplace.json              # opcional: sincronización desde GitHub
└── skills/
    └── claude-prompt-architect/
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        └── references/
            ├── claude-principles.md
            ├── context-workflow.md
            ├── evaluation.md
            ├── evaluator-extension.md
            ├── examples.md
            ├── output-patterns.md
            └── requirements-analysis.md
```

- [`plugin.json`](plugin.json): manifiesto portable con identidad, versión y presentación del plugin.
- [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json): manifiesto de compatibilidad; mantener coherencia con el principal.
- [`SKILL.md`](skills/claude-prompt-architect/SKILL.md): instrucciones y procedimientos de las seis modalidades.
- [`agents/openai.yaml`](skills/claude-prompt-architect/agents/openai.yaml): metadatos de la habilidad para OpenAI.
- [`references/`](skills/claude-prompt-architect/references/): guías, ejemplos, patrones y procedimientos de evaluación.
- `.agents/plugins/marketplace.json`: catálogo opcional para la gestión desde GitHub; se crea al configurar dicha sincronización si aún no existe.

El archivo [`evaluator-extension.md`](skills/claude-prompt-architect/references/evaluator-extension.md) documenta un diseño de extensión para evaluación futura. No representa una integración ya implementada.

## Solución de problemas

| Problema | Qué hacer |
| --- | --- |
| El plugin no aparece al buscarlo. | Comprueba que has iniciado sesión en el espacio correcto, que tienes acceso al plugin privado y que las instalaciones están permitidas; solicita acceso si no lo tienes. |
| Hay dos plugins con el mismo nombre. | Comprueba el ID de la URL y el origen. Selecciona la instancia correspondiente; no vuelvas a importar el ZIP para intentar actualizarla. |
| No aparece al escribir `@`. | Revisa que esté instalado y habilitado. Prueba en una conversación nueva o utiliza el selector `+` si está disponible. |
| No aparece un icono fijo en la barra lateral. | La v1.1.0 es un plugin basado en skill, no una aplicación interactiva con extensión propia. Utilízalo desde el directorio y las menciones. |
| ChatGPT no permite subir el ZIP o importar el marketplace. | Comprueba los permisos administrativos y la disponibilidad de la función en tu espacio. No es necesario crear un servidor MCP para el plugin actual. |
| El `git push` devuelve 403. | Comprueba la cuenta activa mediante `gh auth status` si utilizas GitHub CLI. El usuario autenticado debe tener permisos de escritura al repositorio. No compartas tokens ni códigos de autorización. |
| GitHub se actualizó, pero ChatGPT conserva la versión anterior. | Verifica que existe una vinculación de marketplace, revisa la rama, la versión de los manifiestos, la conexión de GitHub y el informe de sincronización. Si la gestión sigue siendo manual, publica una actualización de la instancia original. |
| La importación o sincronización muestra errores. | Revisa el JSON, la estructura del paquete, el nombre e ID de la instancia y los permisos del repositorio. Corrige el origen y reintenta; no dupliques el plugin ni elimines el marketplace. |
| Claude no respeta el formato solicitado. | Completa las variables, conserva entradas representativas, compara la respuesta con criterios observables y solicita una revisión al plugin. En API, verifica si el entorno permite imponer un esquema de salida. |
| El plugin pregunta por información que no conoces. | Responde «no definido» o «pendiente», o solicita una versión con supuestos explícitos y marcadores. |

## Limitaciones y privacidad

- La v1.1.0 es exclusivamente un paquete de instrucciones y documentación (*skill*); no ofrece interfaz gráfica independiente, servidor MCP ni llamada automatizada a Claude.
- La versión de Claude de destino puede variar. No asumas IDs, parámetros, herramientas o prestaciones de modelos sin verificar la documentación vigente.
- Las recomendaciones se distinguen entre fuentes oficiales, decisiones de diseño e hipótesis sujetas a prueba. El plugin no debe atribuir resultados empíricos a una revisión teórica.
- Los permisos de GitHub, ChatGPT y Claude se gestionan por separado. Mantener el repositorio privado no otorga por sí mismo acceso en ChatGPT.
- Evita introducir secretos, tokens de acceso, credenciales, datos personales o información confidencial innecesaria en los prompts y ejemplos. Al copiar un prompt en Claude, revisa qué información y documentos estás compartiendo con ese servicio.
- Este proyecto es una herramienta independiente de ingeniería de prompts; no es un plugin oficial de Anthropic y no presupone afiliación con Anthropic u OpenAI.

## Documentación de referencia

### OpenAI — instalación y mantenimiento

- [Plugins en ChatGPT — instalación, uso y edición](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt)
- [ChatGPT Learn — Plugins](https://learn.chatgpt.com/docs/plugins)
- [Import and sync plugins from GitHub](https://learn.chatgpt.com/docs/enterprise/plugin-management)
- [OpenAI Developers — Package your plugin](https://developers.openai.com/plugins/build/plugins)

### Anthropic — ingeniería de prompts

- [Prompt engineering](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering)
- [Claude prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)

Las guías de plataforma pueden cambiar. Las instrucciones de instalación y sincronización se han contrastado con la documentación de OpenAI el 22 de diciembre de 2026; comprueba la guía vigente y las opciones de tu cuenta antes de administrar el plugin. La sincronización con GitHub se describe como una configuración opcional, no como una conexión ya activa.
