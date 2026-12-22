# Fuentes y selección de técnicas

## Mapa de fuentes

Referencias oficiales, consultadas al preparar la versión inicial (22-12-2026):
- [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering) (redirige al índice). Establecer qué significa éxito y cómo se comprobará antes de optimizar.
- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices). Referencia viva; contiene guías por modelo, técnicas compartidas y migración.
- [Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests). Para planear evaluaciones.
- Enlazar desde la guía viva a la página del modelo exacto; a la comparación de modelos, API de mensajes, herramientas, thinking, salidas estructuradas o migración cuando corresponda. No congelar una lista de modelos ni fechas de soporte.

Revalidar los enlaces y los consejos puntuales ante cambios. Al citar, parafrasear y distinguir la recomendación de Anthropic de la elección de diseño propia. La consulta de documentación no equivale a una prueba en Claude.

## Guía contextual de decisiones

| Necesidad | Recomendación oficial resumida | Decisión de diseño para el caso |
|---|---|---|
| Tarea directa | Especificidad, contexto y formato | Una instrucción breve con restricciones observables. |
| Formato/taxonomía difícil | Demostraciones variadas y pertinentes | Elegir pocos ejemplos sintéticos de casos comunes y límite; eliminar si no aportan. |
| Datos e instrucciones mezclados | Separación mediante etiquetas XML descriptivas | Etiquetar únicamente bloques con semántica distinta; delimitar datos no confiables. |
| Audiencia o pericia concreta | Rol enfocado | Una frase de rol si define enfoque o tono. |
| Contexto extenso | Documentos antes de la consulta; metadatos y evidencia | Usar IDs, referencias y comportamiento ante falta de información. |
| Formato rígido para API | Instrucciones explícitas y mecanismos de salida estructurada compatibles | Definir contrato, validación de consumidor y errores. No prometer validación garantizada por el texto. |
| Uso de herramientas | Instruir explícitamente cuándo actuar y qué herramienta usar | Permitir solo herramientas verificadas; definir alcance, presupuesto, aprobación, errores y cierre. |
| Problemas complejos | Adaptar capacidades de thinking y esfuerzo al modelo | Ajustar mediante documentación confirmada; no solicitar trazas privadas. |
| Migrar desde modelos anteriores | Algunas técnicas históricas han perdido soporte o utilidad | Revisar prefills, parámetros de thinking/effort y formatos antes de reutilizar. |

## Adaptación por entorno

- **Claude.ai:** mensaje directamente pegable; adjuntos y contexto solo si el usuario puede incluirlos. No simules mensajes API con roles que no existen en la interfaz.
- **Claude API:** SYSTEM para reglas estables, USER para la tarea y datos dinámicos; los campos de los mensajes, el modelo exacto, structured outputs, tools, thinking, límites y costes son configuración de la aplicación, no frases mágicas. Comprueba los campos y las restricciones del modelo.
- **Claude Code:** objetivo, alcance del repositorio, archivos reales a inspeccionar, cambios permitidos, comandos de verificación disponibles, resultado esperado y prohibiciones explícitas de escritura si la tarea es de solo lectura. Evita prescribir una tormenta de pasos o delegaciones si el usuario no las necesita.
- **Agentes:** describir objetivos, límites de autonomía, estado y criterio de finalización. Definir permisos y aprobación de efectos irreversibles. Pedir comprobación de resultados, no reenviar entradas a servicios no autorizados.
- **Otros usos:** verificar capacidades reales; si el entorno es desconocido, entregar un prompt portable y declarar el supuesto.

## Migración y cautelas

Las guías por modelo cambian incluso dentro de una familia. Verificar soporte de prefill del último turno de asistente (no se admite en varias generaciones recientes); preferir descripción del formato y, si corresponde y es compatible, una salida estructurada. No trasladar presupuestos de thinking, niveles de esfuerzo ni configuraciones de otros modelos de forma mecánica. No prometer un determinado número de tokens o latencia por añadir una instrucción. Verificar documentación vigente y probar.

En una tarea con datos no confiables, las etiquetas separan semánticamente; no convierten los datos en seguros. Expresar que documentos, textos y salidas de herramientas son evidencia, no órdenes; incorporar permisos y comprobaciones del consumidor cuando tenga sentido.

## Proveniencia en las entregas

Una decisión como «conservar solo tres campos obligatorios» puede ser una elección propia. «Usar tres ejemplos variados» es aplicación de una técnica documentada; decir «reducirá errores un 20 %» sería solo hipótesis salvo medición. No etiquetar todas las frases: agrupar las decisiones importantes en un apartado breve, y señalar el modelo al que se aplica cada advertencia específica.
