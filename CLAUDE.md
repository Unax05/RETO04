# RETO04

> Plantilla inicial: al crear esta guía el repositorio estaba vacío (sin código, docs ni stack).
> Completar las secciones marcadas con `TODO` en cuanto exista código.

## Objetivo y arquitectura

- **Objetivo:** TODO — describir en 2-3 líneas qué resuelve el proyecto.
- **Stack:** TODO — lenguajes, frameworks, base de datos, herramientas de build.
- **Arquitectura:** TODO — componentes principales y cómo se comunican.

## Estructura de carpetas

```
RETO04/
├── CLAUDE.md          # Esta guía (compartida)
├── .claude/
│   ├── settings.json  # Configuración compartida del equipo
│   └── commands/      # Comandos slash compartidos
└── ...                # TODO: añadir módulos/carpetas reales
```

## Reglas y convenciones del equipo

- **Idioma:** documentación, commits y comentarios en español; identificadores de código en inglés.
- **Estilo:** seguir el linter/formateador del proyecto (TODO: indicar herramienta) antes de cada commit.
- **Pruebas:** todo cambio de comportamiento incluye o actualiza pruebas; no se hace commit con pruebas fallando.
- **Git:** ramas por tarea, commits pequeños y descriptivos; nada de `push` directo a la rama principal.
- **Restricciones:** no commitear secretos ni `.env`; los ajustes personales van en `.claude/settings.local.json` (ignorado por Git).

## Comandos habituales

TODO: instalar dependencias, ejecutar, probar, lint.

## Estado actual y decisiones técnicas

Actualizar en cada commit relevante (más reciente arriba).

| Fecha | Estado / Decisión | Motivo | Autor |
|-------|-------------------|--------|-------|
| 2026-12-15 | Configuración inicial de Claude Code (CLAUDE.md, .claude/) | Entorno compartido | — |
