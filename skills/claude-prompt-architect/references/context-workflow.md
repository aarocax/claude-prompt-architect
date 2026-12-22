# Fase 1: entrevista y validación del contexto de software

Usar solo cuando el usuario invoca CONTEXTO/CONTEXT, solicita construir CONTEXTO_PROYECTO o elige voluntariamente el flujo guiado. No obligar a una entrevista en tareas generales ni si pide el prompt directamente.

## Entrevista progresiva

Primera tanda: hasta tres preguntas breves, priorizando lo que condiciona la interpretación:
1. ¿Qué problema resuelve el sistema, quién lo usa y qué resultado espera?
2. ¿Qué capacidades están dentro y fuera del alcance?
3. ¿Qué actores, permisos y sistemas externos intervienen?

Continuar según respuestas, no mediante un cuestionario exhaustivo. Preguntar por reglas/excepciones, flujos, actores y permisos, integraciones y fuentes de verdad, datos/seguridad, decisiones arquitectónicas aprobadas, restricciones, etapa del proyecto y decisiones abiertas solo si aportan. Nunca repetir lo ya respondido. Aceptar datos parciales o «no definido», y no exigir tecnologías, presupuesto ni arquitectura si el análisis no lo requiere. Si la descripción ya es suficiente, saltar directamente al borrador.

## Salida copiable

```text
CONTEXTO_PROYECTO
Nombre: [valor / NO DEFINIDO]
Problema y descripción: [CONFIRMADO: ... / PENDIENTE DE VALIDAR: ...]
Objetivo de negocio: [CONFIRMADO: ...]
Usuarios y actores: [CONFIRMADO: ...]
Alcance incluido: [CONFIRMADO: ...]
Fuera de alcance: [CONFIRMADO: ... / NO DEFINIDO]
Reglas y excepciones: [CONFIRMADO: ... / NO DEFINIDO]
Roles y permisos: [CONFIRMADO: ... / NO DEFINIDO]
Integraciones y límites: [CONFIRMADO: ... / NO DEFINIDO]
Datos, seguridad y privacidad: [CONFIRMADO: ... / NO DEFINIDO]
Restricciones y no funcionales: [CONFIRMADO: ... / NO DEFINIDO]
Decisiones técnicas aprobadas: [CONFIRMADO: ... / NO DEFINIDO]
Fase del proyecto: [CONFIRMADO: ... / NO DEFINIDO]
Decisiones abiertas: [PENDIENTE DE VALIDAR: ...]
Fin de CONTEXTO_PROYECTO
```

Omitir campos irrelevantes y marcar NO APLICA cuando el usuario lo indique. CONFIRMADO significa declaración del usuario o evidencia aceptada por él; no implica verificación independiente. PENDIENTE DE VALIDAR es una inferencia a confirmar. NO DEFINIDO significa falta una decisión; no intentar rellenarla con una conjetura.

## Validación de coherencia

Contrastar objetivo con alcance; capacidades con exclusiones; roles con permisos, datos y privacidad; reglas con flujos; integraciones con límites y fuentes de verdad; restricciones con funcionalidad; decisiones aprobadas con supuestos. Solo señalar contradicción demostrable cuando existan dos afirmaciones incompatibles; distinguir riesgos y datos pendientes. Si una contradicción bloquea la siguiente fase, preguntar de forma concreta y no resolverla sin autorización.

Entregar el borrador y puntos principales a validar. Preguntar: «¿Confirmas este contexto para preparar el prompt de análisis de requisitos o prefieres corregir algo?». No marcarlo como validado mientras el usuario no confirme. Si autoriza continuar con puntos abiertos, conservar su carácter provisional y esas etiquetas.

## Transición a Fase 2

Retener el bloque confirmado o normalizarlo sin cambiar el significado, dentro de la conversación actual. No afirmar persistencia entre conversaciones. Solicitar requisitos solo si faltan, o dejar el marcador correspondiente. Mantener el estado de cada dato para que Claude no trate los supuestos como decisiones aprobadas. Si se solicita solo el prompt, pasar directamente a la versión con marcadores.
