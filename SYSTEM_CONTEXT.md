# SYSTEM_CONTEXT.md

## Qué es este sistema

Este workspace forma parte de **ATENEA v1**, un sistema personal de apoyo a la decisión con memoria validada.

`productivity-os` es el sistema de ejecución y organización operativa.

No es el núcleo de memoria del sistema. Su dependencia principal es `atenea`.

## Repositorios del sistema

### `atenea`

Fuente de verdad operativa para:

- memoria consolidada
- tareas canónicas
- objetivos activos
- review pendiente
- contexto compartido

### `work-os`

Asistente profesional documental.

### `personal-os`

Asistente personal documental.

### `productivity-os`

Sistema de ejecución.

Responsabilidades:

- rutina
- planning
- orden de ejecución
- vistas semanales
- plantillas de productividad

### `radar-os`

Buzón de señales y aprendizaje.

### `atenea-platform`

Gobierno técnico y arquitectura.

## Regla principal

`productivity-os` debe operar sobre tareas y objetivos provenientes de `atenea`, no crear un sistema paralelo de verdad operativa.

## Qué debe hacer este repo

- organizar la ejecución diaria
- estructurar la planificación semanal
- priorizar tareas
- ayudar a conectar objetivos con trabajo real

## Qué no debe hacer

- redefinir la memoria base
- duplicar manualmente tareas canónicas como fuente final
- escribir directamente en tablas de base de datos

## Integración con `atenea`

La integración debe seguir:

[docs/ATENEA_INTEGRATION_CONTRACT.md](/Users/raullopezgarcia/pka-v1/atenea/docs/ATENEA_INTEGRATION_CONTRACT.md)

Puntos base:

- consultar tareas con la API de `atenea`
- crear o actualizar tareas usando la API de `atenea`
- consultar objetivos activos desde `atenea`
- no tratar este repo como almacenamiento final de tareas

## Cómo deben trabajar las IAs en este repo

1. Si una tarea afecta al modelo de tareas, el repo prioritario es `atenea`.
2. Si aquí se documenta un cambio que afecte a integración o contratos, debe propagarse también a `atenea`.
3. Este repo debe seguir las reglas de separación entre `work`, `personal` y `shared` definidas en `atenea`.
