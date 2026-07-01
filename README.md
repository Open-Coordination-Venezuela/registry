# Registry — Open Coordination Venezuela

Este repositorio es un **registro estructurado de conocimiento**. No es un proyecto de software. Su función es documentar problemas reales, soluciones existentes y necesidades no cubiertas, para que la coordinación entre personas y organizaciones se base en información clara y compartida.

## ¿Qué es el registry?

El registry es el punto central de documentación de **Open Coordination Venezuela**. Aquí se registran hechos verificables sobre la realidad venezolana: qué problemas existen, qué se ha intentado resolver, qué funciona, qué no funciona y qué falta por hacer.

No se escribe código aquí. Se escribe **conocimiento estructurado** que orienta decisiones colectivas.

## Propósito: coordinación, no desarrollo

Este espacio existe para **coordinar**, no para construir aplicaciones. Antes de diseñar herramientas, servicios o iniciativas, el equipo debe poder responder con evidencia documentada:

- ¿Cuál es el problema?
- ¿Quién lo sufre?
- ¿Qué soluciones ya existen?
- ¿Por qué no son suficientes?
- ¿Qué falta por resolver?

El registry evita duplicar esfuerzos, priorizar con criterio y alinear a quienes trabajan en distintos frentes.

## Flujo de trabajo

```
Problema → Soluciones existentes → Brechas (gaps) → Decisión
```

| Etapa | Carpeta | Qué ocurre |
|-------|---------|------------|
| 1. Problema | [`problems/`](problems/) | Se documenta un problema real con contexto y alcance |
| 2. Soluciones existentes | [`solutions/`](solutions/) | Se registran iniciativas, herramientas o enfoques que ya abordan el problema |
| 3. Brechas | [`gaps/`](gaps/) | Se identifica qué sigue sin resolverse o qué limitaciones persisten |
| 4. Decisión | — | Con la información reunida, el grupo decide si actuar, priorizar, adaptar o no intervenir |

**Regla fundamental:** no se construye software ni se lanza una iniciativa técnica sin documentación previa en este registro.

## Estructura del repositorio

```
registry/
├── problems/      # Problemas documentados
├── solutions/     # Soluciones existentes
├── gaps/          # Necesidades no cubiertas
└── templates/     # Plantillas para documentar con consistencia
```

## Cómo contribuir

1. **Revisa** si el problema o la solución ya está documentado.
2. **Usa las plantillas** en [`templates/`](templates/) para mantener un formato uniforme.
3. **Coloca cada documento** en la carpeta correspondiente (`problems/`, `solutions/` o `gaps/`).
4. **Enlaza** los documentos entre sí cuando un problema tenga soluciones asociadas o brechas identificadas.
5. **Abre un pull request** con una descripción clara de qué aportas y por qué.
6. **Prioriza hechos verificables** sobre opiniones. Indica fuentes cuando sea posible.

### Convenciones sugeridas

- Nombra los archivos en minúsculas, con guiones: `acceso-agua-rural.md`
- Un archivo por problema, solución o brecha
- Mantén el lenguaje claro y accesible
- Actualiza documentos existentes si la situación cambia, en lugar de crear duplicados

## Principios

- **Documentar antes de construir** — La coordinación precede al desarrollo.
- **Transparencia** — La información debe ser útil para quien no conoce el contexto interno.
- **Simplicidad** — Solo Markdown. Sin arquitectura técnica innecesaria.
- **Utilidad práctica** — Cada entrada debe ayudar a tomar una decisión concreta.

---

*Open Coordination Venezuela — Coordinación basada en evidencia.*
