# productivity-os

Sistema de ejecución y organización operativa dentro de ATENEA v1.

Lee primero [SYSTEM_CONTEXT.md](/Users/raullopezgarcia/pka-v1/productivity-os/SYSTEM_CONTEXT.md) para entender cómo encaja este repositorio dentro del sistema completo.

## Rol

`productivity-os` organiza la ejecución diaria y semanal del trabajo real.

Su función es:

- ordenar tareas
- sostener rutina
- estructurar planning
- conectar objetivos con ejecución
- ofrecer vistas documentales y plantillas de productividad

No define la memoria base del sistema.
Opera sobre la base de datos y la API de `atenea`.

## Estructura mínima

```text
productivity-os/
  README.md
  SYSTEM_CONTEXT.md
  AGENTS.md
  CLAUDE.md
  routines/
  weekly/
  planning/
  templates/
  inbox/
```

## Regla de integración

Las tareas, objetivos y estados operativos canónicos viven en `atenea`.

Este repo debe leer y escribir sobre `atenea` siguiendo el contrato definido en:

[docs/ATENEA_INTEGRATION_CONTRACT.md](/Users/raullopezgarcia/pka-v1/atenea/docs/ATENEA_INTEGRATION_CONTRACT.md)

## Qué debe vivir aquí

- vistas de rutina
- plantillas de planificación
- organización semanal
- criterios de priorización
- documentación de ejecución

## Qué no debe vivir aquí como verdad final

- memoria validada canónica
- objetivos canónicos fuera de `atenea`
- tareas canónicas duplicadas manualmente
