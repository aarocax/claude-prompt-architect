# Claude Prompt Architect

**Ingeniería de prompts especializada en Claude de Anthropic, desde ChatGPT.**

- **Versión documentada:** 2.4.1 ([releases de GitHub](https://github.com/aarocax/claude-prompt-architect/releases))
- **Repositorio:** [aarocax/claude-prompt-architect](https://github.com/aarocax/claude-prompt-architect)
- **Distribución:** plugin privado de ChatGPT, sujeto a los permisos del espacio de trabajo.
- **Idioma:** español por defecto; se pueden producir prompts en español, inglés u otros idiomas solicitados.

## Índice

- [Qué es y para qué sirve](#qué-es-y-para-qué-sirve)
- [Novedades de la versión 2.4.1](#novedades-de-la-versión-241)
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

Claude Prompt Architect es un plugin para ChatGPT que incorpora una habilidad (*skill*) de ingeniería de prompts. Actúa como ingeniero sénior especializado en Claude y transforma necesidades, instrucciones y documentos en prompts completos, precisos, verificables y directamente utilizables en el entorno de destino.

Ofrece cuatro modalidades: **CREAR**, **OPTIMIZAR**, **AUDITAR** y **COMPARAR**. Sirven para tareas de cualquier ámbito, incluidos proyectos de software, construcción de prompts para recopilar contexto y análisis de requisitos. CONTEXTO y PROMPT DE REQUISITOS dejan de figurar como modalidades independientes; estos objetivos pueden plantearse mediante CREAR u OPTIMIZAR, según la entrada.

Se basa en recomendaciones oficiales de Anthropic, seleccionando técnicas como instrucciones claras, delimitación entre datos e instrucciones, etiquetas XML cuando aportan valor, ejemplos *few-shot*, formatos de salida y criterios de aceptación. No añade complejidad por defecto.

> **Importante:** el plugin se ejecuta en ChatGPT; Claude es el destino de los prompts que genera. No incluye una conexión directa con Anthropic, no ejecuta automáticamente los prompts en Claude y no necesita un servidor MCP ni claves de API para funcionar.

## Novedades de la versión 2.4.1

La versión 2.4.1 sincroniza el plugin registrado en ChatGPT con la skill Claude Prompt Architect v2.4.1, conservando su identidad y distribución privada. Los cambios respecto de la versión documentada anteriormente son:

- **Entrega completa y lista para usar por defecto.** Los prompts para Claude.ai se entregan en un único bloque, sin marcadores, variables pendientes, secciones omitidas ni instrucciones de sustitución manual. Cuando se solicita explícitamente una plantilla parametrizable, sí se permiten variables editables.
- **Contexto y fuentes.** Se incorporan los materiales proporcionados fielmente. Si falta una fuente o decisión imprescindible, el especialista solicita la información antes de presentar un prompt como completo. Los datos futuros pueden recogerse durante la ejecución en Claude mediante un contrato de entrada explícito; no se presupone que Claude tenga acceso a esta conversación.
- **Cuatro modalidades y diseño proporcional.** Se priorizan un entregable principal, las instrucciones necesarias y los criterios observables, evitando registros, matrices o explicaciones redundantes.
- **Rigor en revisiones normativas y de requisitos.** Se establecen condiciones de evidencia para admitir y clasificar contradicciones, ambigüedades, lagunas y redundancias; criterios para distinguir recomendaciones completas o parciales; y verificaciones sustentadas en la fuente.
- **Evaluación solo cuando se solicita.** No se inician ni se sugieren nuevos experimentos, ejecuciones repetidas, revisiones independientes o modificaciones del especialista por defecto. No se afirma una validación empírica sin resultados reales.
- **Paquete sincronizado.** Ambos manifiestos indican la versión 2.4.1, se incluyen las referencias e icono vigentes y se retiran los archivos de referencia de la versión anterior que ya no forman parte de la skill. Se mantiene la invocación manual mediante `allow_implicit_invocation: false`; la declaración `policy.products` de la skill original se omite en el paquete por incompatibilidad de sus valores con el formato portable.

Se ha comprobado la integridad del ZIP y su coincidencia con el código fuente del plugin registrado. Esta sincronización no ha supuesto nuevas pruebas de comportamiento ni experimentos con Claude. La publicación de la etiqueta o release correspondiente en GitHub es una operación independiente.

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
      --output=../claude-prompt-architect-2.4.1.zip \
      v2.4.1 plugin.json .codex-plugin skills
    ```

    El ejemplo presupone que la etiqueta `v2.4.1` ya existe; si todavía no se ha creado, utiliza el commit confirmado que contiene los archivos de esa versión o el ZIP completo exportado del plugin. Verifica que `plugin.json`, `.codex-plugin/plugin.json` y `skills/` están en la raíz del ZIP. En Ubuntu puedes revisar el contenido con `unzip -l ../claude-prompt-architect-2.4.1.zip`.

4. En un espacio administrado, abre la [consola de administración](https://admin.openai.com/), selecciona el espacio y entra en **Plugins → Add → Upload plugin**, si tu cuenta tiene permiso y la opción está disponible. Selecciona el ZIP. Si la interfaz permite importar plugins personales, busca **Plugins → Add ZIP file** para crear una copia personal.
5. Revisa la versión, las habilidades incluidas y la política de acceso. Habilita la instalación solo para las personas autorizadas.
6. Instala el plugin desde su ficha y abre una conversación nueva para seleccionarlo explícitamente.

Si la opción de cargar ZIP no aparece, solicita ayuda al administrador. Otra vía admitida para crear plugins es **Plugin Creator**; no pidas crear una instancia nueva si lo que necesitas es actualizar una existente.

Una copia importada tiene su propia identidad y no hereda los permisos ni las actualizaciones de la instancia de origen. Si se pretende mantener una instalación administrada sincronizada automáticamente, utiliza el procedimiento de [GitHub](#actualizaciones-y-sincronización-con-github).

## Primer uso

1. Abre una conversación nueva en ChatGPT.
2. Escribe `@` en el cuadro de mensaje, busca **Claude Prompt Architect** y selecciona el plugin de la lista. Según la interfaz, también puedes elegirlo desde `+` o el selector de plugins. No basta con escribir el nombre si no se ha seleccionado una mención disponible. La skill está configurada para invocación manual, bajo demanda; selecciónala explícitamente.
3. A continuación, describe la necesidad o pega el prompt que quieres revisar. Indica el modo si ya lo conoces.
4. Responde a las aclaraciones imprescindibles que el especialista solicite y revisa los supuestos relevantes, si los hay.
5. Copia el prompt final completo directamente en Claude. Si has solicitado una plantilla parametrizable, completa sus variables; si has elegido un flujo con archivos, facilita a Claude los archivos identificados en el prompt.

Ejemplo de primera petición (selecciona primero la mención del plugin):

```text
CREAR. Diseña un prompt para Claude.ai que transforme notas de reuniones
comerciales en un resumen con decisiones, tareas, responsables y fechas.
Si falta un responsable o una fecha, indícalo como pendiente.
Entrega el prompt completo en español, listo para copiar y pegar.
```

Resultado esperado: un único prompt completo, listo para copiar y pegar, con los criterios observables que la tarea requiera. Puede acompañarse de hasta tres decisiones de diseño breves si resultan útiles. Si no conoces el modelo exacto de Claude, puedes omitirlo: el plugin no debe inventar una versión ni parámetros específicos.

No se necesita un comando especial de activación ni un formulario: los modos son instrucciones en lenguaje natural. El plugin también puede inferir el modo de una solicitud normal.

## Modalidades de trabajo

| Modalidad | Entrada principal | Resultado esperado |
| --- | --- | --- |
| **CREAR** | Idea, necesidad o tarea | Prompt completo y reutilizable |
| **OPTIMIZAR** | Prompt existente | Versión mejorada que conserva su intención y restricciones |
| **AUDITAR** | Prompt a revisar | Hallazgos priorizados, evidencias, impacto y correcciones |
| **COMPARAR** | Objetivo y restricciones | Dos alternativas completas, diferencias y condiciones de uso; evaluación controlada solo si se solicita |

### 1. CREAR — generar un prompt desde cero

Úsalo cuando tienes una necesidad pero todavía no has redactado instrucciones para Claude.

```text
CREAR para Claude.ai.
Necesito un prompt que clasifique solicitudes de soporte en incidencia,
consulta y petición de mejora, asignando prioridad y justificación breve.
No debe inventar información: si faltan datos, marca el caso como pendiente.
La salida debe ser una tabla con ID, categoría, prioridad y justificación.
```

Obtendrás una instrucción autocontenida con su contrato de entrada y salida. El plugin resuelve supuestos razonables sin inventar hechos y formula hasta tres preguntas concretas solo cuando falta información que impide una entrega útil y completa.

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

Obtendrás dos alternativas completas y una explicación concisa de los compromisos de cada enfoque. En este ejemplo también se entrega una prueba A/B porque se ha solicitado expresamente; la evaluación controlada no forma parte de la respuesta por defecto. No se debe declarar un ganador empírico sin resultados de ejecución.

### Casos de uso en proyectos de software

#### Construir un prompt para recopilar y validar el contexto de un proyecto

La recopilación de contexto se plantea como una tarea de CREAR. En lugar de ejecutar una entrevista de proyecto como modalidad independiente en ChatGPT, el especialista diseña un prompt para que Claude recopile y valide la información necesaria cuando se ejecute allí.

```text
CREAR para Claude.ai.
Estoy diseñando una aplicación de gestión de incidencias para una empresa.
Los empleados crean incidencias; un supervisor las asigna a técnicos.
Crea un prompt completo para que Claude recopile y valide el contexto
del proyecto mediante preguntas progresivas, sin inventar decisiones.
El resultado debe distinguir información confirmada, pendiente de
validar, no definida y no aplicable.
```

El prompt puede especificar cómo obtener los datos, distinguir los estados solicitados y elaborar un bloque de contexto reutilizable en Claude. Si hay información aprobada, incorpórala fielmente. No se presupone acceso al contexto de otra conversación ni se presenta un borrador como verificado de forma independiente.

#### Construir un prompt de análisis de requisitos

Utiliza CREAR para preparar instrucciones para que Claude contraste requisitos de software entre sí y con el contexto del proyecto. Si ya dispones de un prompt, utiliza OPTIMIZAR.

```text
CREAR para Claude.ai.
Contexto aprobado: solo los administradores pueden eliminar registros.
REQ-001: los usuarios estándar pueden eliminar sus propios registros.
REQ-002: la aplicación registra las eliminaciones en una bitácora.
Prepara un prompt que detecte inconsistencias, cite IDs y fragmentos,
separe gravedad de certeza y proponga correcciones y criterios de aceptación.
No realices tú la auditoría; entrega únicamente el prompt para Claude.
```

El prompt debe preservar los identificadores y el texto de los requisitos, distinguir la evidencia de las hipótesis y permitir identificar contradicciones, omisiones, ambigüedades, redundancias, conflictos de permisos o reglas y problemas de verificabilidad.

La v2.4.1 incorpora criterios específicos para diseñar estos prompts:

- Revisar cada requisito y sus interacciones, incluyendo actores, condiciones, estados, plazos, excepciones y modalidad normativa. Tras consolidar hallazgos por causa, comprobar que no se han perdido condiciones o interacciones relevantes.
- Diferenciar una contradicción confirmada de una potencial: la primera exige evidencia de obligaciones incompatibles y de que las reglas descartan alternativas de cumplimiento plausibles. Una posibilidad de cumplimiento no resuelta impide clasificarla como confirmada.
- Identificar ambigüedades, decisiones necesarias no resueltas y redundancias mediante evidencia de la fuente; no convertir mejoras opcionales o mecanismos no especificados en defectos.
- Distinguir soluciones completas de parciales o condicionadas; conservar las reglas no afectadas y marcar los cambios que requieran aprobación.
- Vincular cada resultado esperado de una verificación a las condiciones y a la cláusula que lo exige, conservando unidades, límites y secuencias y comprobando los resultados numéricos cuando proceda.
- Priorizar un único registro consolidado de hallazgos en revisiones ordinarias, sin matrices, inventarios o planes redundantes que no se hayan solicitado.

Si la especificación o el contexto imprescindibles no se han aportado, el especialista solicita esos materiales antes de entregar un prompt que se presente como completo. Si se desea un flujo general para datos que Claude recibirá más adelante, el prompt define cómo Claude debe obtenerlos y manejar su ausencia. Los marcadores como `{{CONTEXTO_PROYECTO}}` y `{{REQUISITOS_PROYECTO}}` solo se admiten cuando se solicita explícitamente una plantilla parametrizable.

El plugin genera instrucciones de auditoría; no ejecuta la auditoría por defecto.

## Uso con Claude.ai, Claude API y Claude Code

| Entorno de destino | Cómo utilizar el resultado |
| --- | --- |
| **Claude.ai** | Copia el bloque completo del prompt en una conversación de Claude, sin editarlo por defecto. Cuando se haya solicitado un flujo basado en archivos, aporta los archivos que el prompt identifica; completa marcadores únicamente si solicitaste una plantilla parametrizable. |
| **Claude API** | Solicita una separación entre SYSTEM (si hay directrices estables) y USER (tarea, entradas y documentos). Incorpora cada parte en el campo que corresponda a tu integración. Para Messages API, las directrices de sistema se configuran mediante `system`, no como un mensaje con `role: system`. Verifica modelo, parámetros y formato admitido en las guías oficiales antes de ejecutar. |
| **Claude Code** | Copia las instrucciones en tu sesión de Claude Code. Especifica el repositorio, los archivos, las herramientas y los permisos reales, así como qué puede leerse o modificarse y cómo debe verificarse el trabajo. |
| **Otros entornos** | Indica las restricciones de la interfaz, el modelo y las capacidades disponibles. No presupongas herramientas que el entorno no tiene. |

Para obtener una respuesta directamente utilizable, añade por ejemplo: `Destino: Claude.ai. Idioma del prompt: inglés. Devuelve únicamente el prompt final.`

## Formato de respuesta y evaluación

En CREAR y OPTIMIZAR, la respuesta comienza por **Prompt listo para Claude**, con el prompt íntegro y directamente utilizable. Para Claude.ai se entrega en un único bloque copiable; para la API puede dividirse en SYSTEM y USER cuando el entorno lo requiere. Si aportas documentos, requisitos u otras fuentes necesarias, se incorpora su contenido fielmente o se identifica su disponibilidad en el flujo de archivos que hayas solicitado.

Cuando resulten útiles, se explican hasta tres decisiones de diseño, supuestos materiales o fuentes consultadas. No se entregan variables pendientes como formato habitual ni se añade una validación experimental por defecto. Si falta una fuente imprescindible que no puede recuperarse, se solicita antes de presentar la entrega como completa.

AUDITAR devuelve hallazgos priorizados y, cuando se solicita o resulta útil, un prompt corregido completo. COMPARAR ofrece dos formulaciones completas y explica sus diferencias, sin atribuirles superioridad empírica no demostrada. Para recibir solo un bloque listo para copiar, pide explícitamente **«Devuelve únicamente el prompt final»**.

La revisión previa a la entrega considera el objetivo, el contexto, el formato, la consistencia, la cobertura, las condiciones y restricciones, la proporcionalidad y la adaptación a Claude. Una revisión teórica o una comprobación de integridad del prompt no acredita que se haya ejecutado en Claude ni que haya mejorado empíricamente la precisión.

### Probar y mejorar un prompt (solo bajo petición expresa)

Si el usuario solicita una evaluación de resultados o un protocolo de pruebas, puede aportar ejecuciones reales de Claude para una optimización focalizada. En ese caso:

1. Define un resultado correcto y casos de entrada representativos.
2. Guarda el prompt generado y ejecútalo manualmente en Claude con el modelo y entorno de destino.
3. Evalúa el resultado con los mismos criterios de aceptación (exactitud, cobertura, formato, manejo de datos ausentes y ausencia de invenciones).
4. Regresa a ChatGPT y selecciona Claude Prompt Architect. Aporta el prompt, los casos, el modelo utilizado, la respuesta observada y qué esperabas.
5. Solicita una optimización focalizada o una comparación con las mismas entradas y configuración, si así lo deseas.

Por ejemplo, cuando ya dispongas de resultados reales, facilita al especialista el modelo y entorno utilizados, el prompt anterior, la entrada, la respuesta observada y el resultado esperado. Puedes añadir una instrucción concreta como esta:

```text
OPTIMIZAR a partir de los resultados reales que adjunto.
Se omitieron los responsables y se inventó una fecha.
Corrige únicamente los problemas observados y conserva el resto.
Entrega el prompt completo, listo para utilizar.
```

El especialista no inicia ni propone este procedimiento por iniciativa propia. No es un requisito para utilizar el plugin.

### Comprobación técnica después de instalar o actualizar

Comprueba la identidad del plugin, los dos manifiestos de versión, la presencia de la skill y su inventario de referencias, el modo de invocación manual y la ausencia de archivos obsoletos. La integridad del paquete no equivale a una evaluación de comportamiento ni a la validación de resultados en Claude.

## Actualizaciones y sincronización con GitHub

El repositorio puede utilizarse como fuente de verdad para el código del plugin. Crear una etiqueta, una release o hacer `git push` **no actualiza por sí solo** un plugin de ChatGPT que todavía no está vinculado a GitHub.

### Opción 1: actualizar manualmente la instancia existente

Si el plugin sigue gestionado manualmente, modifica los archivos del repositorio, aumenta la versión de `plugin.json` y `.codex-plugin/plugin.json` de forma coherente, genera y revisa el paquete de la nueva versión y abre la ficha del plugin original en ChatGPT. Utiliza **Upload new version / Cargar nueva versión** si está disponible y tienes permisos; alternativamente, solicita una actualización con **Plugin Creator** identificando inequívocamente la instancia existente y adjuntando los cambios.

Emplea la opción de editar o actualizar, no la opción de agregar un plugin. Si se han eliminado archivos del código fuente, comprueba que la actualización elimina también los archivos obsoletos. Verifica la identidad, versión e inventario del paquete actualizado. Las comprobaciones de comportamiento o experimentos se realizan únicamente cuando se solicitan.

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

1. Desarrolla cambios en una rama independiente y comprueba la integridad del paquete y los cambios de código. Realiza pruebas de comportamiento solo si se han solicitado.
2. Incrementa coherentemente la versión de ambos manifiestos, por ejemplo `2.4.2` para una corrección de la versión 2.4.1, y mantén la documentación de la skill coherente. Considera establecer `main` como rama estable protegida.
3. Integra los cambios aprobados en `main` y súbelos a GitHub. Si ya está habilitada la sincronización, estos cambios podrán distribuirse antes de crear la release.
4. Cuando la versión sea estable, etiqueta el commit correspondiente y crea una release en GitHub con sus notas de cambios.
5. Sincroniza (si está configurado el marketplace) o actualiza manualmente la instancia existente del plugin y verifica su identidad, versión e inventario en ChatGPT.

Ejemplo para incorporar la versión 2.4.1, una vez revisados los archivos. Si partes del ZIP completo exportado, reemplaza el directorio `skills/claude-prompt-architect/` en su conjunto para retirar referencias obsoletas, sin eliminar otros archivos del repositorio. Crea la etiqueta únicamente si aún no existe:

```bash
# Revisar cambios antes de incorporarlos
git status
git diff

# Confirmar y subir los archivos del plugin
git add plugin.json .codex-plugin/plugin.json skills/ README.md
git commit -m "release: sincronizar Claude Prompt Architect v2.4.1"
git push origin main

# Etiquetar el commit publicado
git tag -a v2.4.1 -m "Claude Prompt Architect 2.4.1"
git push origin v2.4.1
```

Convención de versionado recomendada: `2.4.2` correcciones compatibles, `2.5.0` nuevas funciones compatibles y `3.0.0` cambios incompatibles. Mantén sincronizados los números de versión de los manifiestos y conserva las etiquetas de las releases anteriores. Si necesitas revertir un cambio, prepara una nueva versión superior con las correcciones o con el comportamiento estable restaurado; no sobrescribas una etiqueta ya publicada.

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
        ├── assets/
        │   └── icon.svg
        └── references/
            ├── claude-principles.md
            ├── examples.md
            └── output-patterns.md
```

- [`plugin.json`](plugin.json): manifiesto portable con identidad, versión y presentación del plugin.
- [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json): manifiesto de compatibilidad; mantener coherencia con el principal.
- [`SKILL.md`](skills/claude-prompt-architect/SKILL.md): instrucciones y procedimientos de las cuatro modalidades, contrato de entrega completa y criterios de calidad.
- [`agents/openai.yaml`](skills/claude-prompt-architect/agents/openai.yaml): metadatos de la habilidad para OpenAI y política de invocación explícita.
- [`assets/icon.svg`](skills/claude-prompt-architect/assets/icon.svg): icono de la habilidad.
- [`claude-principles.md`](skills/claude-prompt-architect/references/claude-principles.md): principios de ingeniería de prompts para Claude.
- [`examples.md`](skills/claude-prompt-architect/references/examples.md): ejemplos de las modalidades.
- [`output-patterns.md`](skills/claude-prompt-architect/references/output-patterns.md): patrones de construcción de prompts.
- `.agents/plugins/marketplace.json`: catálogo opcional para la gestión desde GitHub; se crea al configurar dicha sincronización si aún no existe.

Los antiguos archivos de referencia `context-workflow.md`, `evaluation.md`, `evaluator-extension.md` y `requirements-analysis.md` no forman parte del paquete 2.4.1. No deben quedar como referencias activas al sustituir la skill. No existe una integración de evaluación automatizada.

## Solución de problemas

| Problema | Qué hacer |
| --- | --- |
| El plugin no aparece al buscarlo. | Comprueba que has iniciado sesión en el espacio correcto, que tienes acceso al plugin privado y que las instalaciones están permitidas; solicita acceso si no lo tienes. |
| Hay dos plugins con el mismo nombre. | Comprueba el ID de la URL y el origen. Selecciona la instancia correspondiente; no vuelvas a importar el ZIP para intentar actualizarla. |
| No aparece al escribir `@`. | Revisa que esté instalado y habilitado. Prueba en una conversación nueva o utiliza el selector `+` si está disponible. |
| No aparece un icono fijo en la barra lateral. | La v2.4.1 es un plugin basado en skill, no una aplicación interactiva con extensión propia. Utilízalo desde el directorio y las menciones. |
| ChatGPT no permite subir el ZIP o importar el marketplace. | Comprueba los permisos administrativos y la disponibilidad de la función en tu espacio. No es necesario crear un servidor MCP para el plugin actual. |
| El `git push` devuelve 403. | Comprueba la cuenta activa mediante `gh auth status` si utilizas GitHub CLI. El usuario autenticado debe tener permisos de escritura al repositorio. No compartas tokens ni códigos de autorización. |
| GitHub se actualizó, pero ChatGPT conserva la versión anterior. | Verifica que existe una vinculación de marketplace, revisa la rama, la versión de los manifiestos, la conexión de GitHub y el informe de sincronización. Si la gestión sigue siendo manual, publica una actualización de la instancia original. |
| La importación o sincronización muestra errores. | Revisa el JSON, la estructura del paquete, el nombre e ID de la instancia y los permisos del repositorio. Corrige el origen y reintenta; no dupliques el plugin ni elimines el marketplace. |
| Claude no respeta el formato solicitado. | Comprueba que el prompt contiene el contexto necesario y que los archivos declarados están disponibles en Claude. Solo completa variables si solicitaste una plantilla. Si hay un resultado real que no cumple las condiciones, puedes solicitar una optimización focalizada. En API, verifica si el entorno permite imponer un esquema de salida. |
| El plugin pregunta por información que no conoces. | Indica qué información no está definida. Si es imprescindible, aporta o valida la decisión antes de pedir el prompt completo; si los datos se conocerán al ejecutarlo en Claude, solicita un contrato de entrada. Pide marcadores solo si deseas una plantilla parametrizable. |

## Limitaciones y privacidad

- La v2.4.1 es exclusivamente un paquete de instrucciones y documentación (*skill*); no ofrece interfaz gráfica independiente, servidor MCP ni llamada automatizada a Claude.
- La versión de Claude de destino puede variar. No asumas IDs, parámetros, herramientas o prestaciones de modelos sin verificar la documentación vigente.
- Las recomendaciones se distinguen entre fuentes oficiales, decisiones de diseño e hipótesis. El plugin no debe atribuir resultados empíricos a una revisión teórica y no inicia ni sugiere pruebas adicionales salvo petición expresa.
- La skill no presupone que los documentos adjuntos a ChatGPT ni el historial de la conversación sean accesibles en Claude. Si se facilita material a Claude, revisa la información que se va a compartir.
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

Las guías de plataforma pueden cambiar. Las instrucciones de instalación y sincronización se contrastaron el 22 de diciembre de 2026, según la versión anterior de este README; esta actualización documenta la versión 2.4.1 del plugin y no revalida esas opciones de plataforma. Comprueba la guía vigente y las opciones de tu cuenta antes de administrar el plugin. La sincronización con GitHub se describe como una configuración opcional, no como una conexión ya activa.
