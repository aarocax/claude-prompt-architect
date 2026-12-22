# Punto de extensión: evaluador Claude (diseño, no implementado)

Versión inicial: exclusivamente Skill. Sin MCP, endpoint, API key, credenciales ni transmisión automática a Anthropic. La consulta de documentación pública, cuando esté disponible, es distinta de ejecutar prompts del usuario en Claude. No hay un servidor, función o herramienta de evaluación integrada.

## Separación de responsabilidades

1. **Arquitecto:** construye versiones de prompts, contextos y criterios sin depender de un proveedor ejecutor.
2. **Especificación de evaluación:** casos sintéticos/anonimizados, versión y criterio observable; se puede completar manualmente.
3. **Adaptador futuro:** aislado del Skill, implementaría una operación autorizada que envía únicamente los datos aprobados a Claude con un modelo y configuración confirmados.
4. **Evaluador:** aplica criterios deterministas o rúbricas, conserva evidencia y compara versiones; no confunde una respuesta esperada con una observada.

Contrato conceptual versionado (no define una herramienta disponible):
```json
{
  "contract_version": "1.0",
  "prompt_version": "v1",
  "target": {"provider": "anthropic", "model": null, "environment": "API", "configuration": {}},
  "prompt": {"system": null, "user": "{{PROMPT}}"},
  "cases": [{"id": "T01", "inputs": {}, "criteria": [{"id": "C01", "rule": "Formato esperado"}]}]
}
```
Salida prevista: ID de caso y versión, modelo/configuración efectivamente usados, estado de ejecución (success, error, not_run), salida real o error, métricas medidas si están disponibles, criterios individuales con evidencia/estado y fuente de la ejecución. Permitir valores desconocidos, distinguir errores del adaptador de fallos de calidad. Nunca fabricar resultados.

Antes de incorporar el adaptador: autorización explícita, minimización y control de datos sensibles, gestión de secretos exclusivamente en el entorno de ejecución, presupuestos y límites de coste, versiones verificadas de API/modelos, tratamiento de rate limits y errores, test con datos sintéticos, controles de no envío por defecto. Usar permisos y formularios de confirmación apropiados. Añadir integración a la versión futura del plugin solo a petición del usuario.

Mantener el Skill, sus guías y sus pruebas independientes del adaptador. Al añadir una integración, conservar el modo manual y actualizar documentación, manifest, consentimiento y pruebas de regresión. Ningún ejemplo de este archivo se ejecuta.
