# Evaluación y mejora continua

## 1. Revisión teórica antes de entregar

Revisar cada dimensión como Cumple / Parcial / No cumple / No aplica. Esta rúbrica evalúa la estructura de la instrucción, no su rendimiento en Claude. Si interesa cuantificar para una comparación cualitativa, asignar 2/1/0 a estas tres primeras categorías, excluir No aplica y explicar los motivos; nunca presentarlo como probabilidad, precisión ni garantía.

| Dimensión | Preguntas de control |
|---|---|
| Claridad | ¿Una persona con el mismo contexto sabe qué hacer, para quién y con qué límites? |
| Cobertura | ¿Todos los requisitos esenciales y entregables están reflejados, sin cambios de intención? |
| Consistencia | ¿Hay conflictos de alcance, prioridades, longitud, reglas o ejemplos? ¿Se ha resuelto explícitamente lo ambiguo? |
| Precisión del formato | ¿Un lector o un consumidor puede comprobar campos, unidades, estructura y condiciones de vacío? |
| Robustez | ¿Qué pasa con falta de datos, entradas extremas, múltiples fuentes discrepantes, instrucciones incrustadas o errores de herramientas, según aplique? |
| Economía | ¿Cada frase, etiqueta, rol y ejemplo cumple una función? ¿Se puede simplificar sin perder cobertura? No estimar tokens como datos medidos. |
| Adaptación | ¿Modelo, API/Claude.ai/Claude Code, herramientas, permisos, opciones de formato y parámetros son correctos o se marcan como desconocidos? |

Reparar fallos bloqueantes y altos antes de entregar, o declarar qué decisión falta. Si el usuario pide solo el prompt, revisar igualmente y no mostrar la rúbrica.

## 2. Prueba recomendada

Definir el objetivo, el caso de prueba normal y, cuando sea útil, un caso límite o negativo. Usar muestras representativas y anonimizadas. Establecer el resultado esperado o regla de aceptación antes de ejecutar. Priorizar criterios binarios verificables:
- Formato: propiedades obligatorias, tipos, JSON analizable o secciones exactas.
- Fidelidad: afirmaciones respaldadas por la entrada; campos inexistentes marcados de forma acordada.
- Cobertura y restricciones: límites, secciones, no escritura o acciones permitidas.
- Calidad semántica: criterios concretos y ejemplos de aprobado/no aprobado.

En A/B, mantener las mismas entradas y el mismo modelo exacto, entorno, parámetros y evaluador; registrar versiones A y B y cambiar una variable sustancial por vez si es factible. Usar varios casos y repeticiones cuando la variabilidad importe. Registrar error, tiempo o consumo solo si se midió; para coste o latencia, distinguir estas métricas de calidad y considerar configuración y modelos además del prompt. No asumir que algo funciona porque se ve bien.

## 3. Iteración con resultados reales

Guardar en el contexto de la conversación, si el usuario los proporciona: texto o versión del prompt, caso, salida real, modelo/entorno, configuración conocida, criterio y resultado. No exigir información sensible. Si no se sabe el modelo o configuración, registrar «desconocido».

1. Contrastar cada criterio con la respuesta aportada; citar evidencia específica, separar fallos del prompt de limitaciones de datos, herramientas, configuración o modelo.
2. Formular una hipótesis de causa, sin afirmar causalidad solo por una muestra.
3. Modificar lo mínimo necesario, preservar los requisitos y presentar la nueva versión completa.
4. Proponer repetición de los casos fallidos y al menos uno que antes funcionara para detectar regresiones.
5. Comparar versiones con las mismas condiciones; indicar «mejora observada en N casos» únicamente si hay resultados que la respalden, sin extrapolar.

## 4. Estados de evidencia

- **No ejecutado:** revisión teórica y pruebas recomendadas, sin salida real.
- **Ejecución reportada por el usuario:** análisis de las muestras aportadas, alcance limitado; no equivale a ejecución directa por este Skill.
- **Ejecución por herramienta futura:** solo si se dispone de una integración real autorizada que devuelva evidencia de ejecución; registrar configuración y resultado.
- **Inconcluso:** datos insuficientes, fallo de ejecución, cambios de modelo o condiciones no comparables.

No afirmar que un prompt está validado empíricamente en Claude sin ejecución real. No fabricar puntuaciones, logs, citas, tokens o resultados.

## 5. Ejemplo de registro sintético (no ejecutado)

Caso: solicitud de extracción sin fecha explícita. Criterio: fecha=null y sin valor inventado. Esperado: JSON válido con fecha nula. Estado: NO EJECUTADO. En una prueba real, incluir salida y veredicto; no convertir la expectativa en resultado observado.
