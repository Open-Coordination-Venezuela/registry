# Registry — Open Coordination Venezuela
# Registro — Open Coordination Venezuela

**EN:** This repository is **not a software project**. It is a **structured coordination system** for documenting real-world problems, recording existing solutions, identifying gaps, and guiding decisions on whether something should be built.

**ES:** Este repositorio **no es un proyecto de software**. Es un **sistema estructurado de coordinación** para documentar problemas reales, registrar soluciones existentes, identificar brechas y guiar decisiones sobre si algo debe construirse o no.

---

## What is the registry? / ¿Qué es el registry?

**EN:** The registry is the central knowledge hub of **Open Coordination Venezuela**. It organizes verifiable information about the Venezuelan context so that people, communities, and organizations can coordinate with sound judgment and without duplicating efforts. No code is written here — only **structured knowledge** that guides collective public-interest action.

**ES:** El registry es el punto central de conocimiento de **Open Coordination Venezuela**. Organiza información verificable sobre el contexto venezolano para que personas, comunidades y organizaciones puedan coordinar con criterio y sin duplicar esfuerzos. No se escribe código aquí — solo **conocimiento estructurado** que orienta la acción colectiva de interés público.

---

## Purpose / Propósito

**EN:** Turn coordination into an evidence-based process:

- **Understand** real-world problems
- **Avoid** duplicating solutions that already exist
- **Identify** true gaps, not loose ideas
- **Guide** future development decisions

This is a coordination system, not a development repository.

**ES:** Transformar la coordinación en un proceso basado en evidencia:

- **Entender** problemas reales del mundo
- **Evitar** duplicar soluciones que ya existen
- **Identificar** brechas reales, no ideas sueltas
- **Guiar** decisiones sobre desarrollo futuro

Este es un sistema de coordinación, no un repositorio de desarrollo.

---

## Core workflow / Flujo de trabajo

```
Problem → Existing Solutions → Gaps → Decision
Problema → Soluciones existentes → Brechas → Decisión
```

| Step / Etapa | Folder / Carpeta | What happens / Qué ocurre |
|--------------|------------------|---------------------------|
| 1 | [`problems/`](problems/) | Document an observable, real, verifiable problem / Se documenta un problema observable, real y verificable |
| 2 | [`solutions/`](solutions/) | Record tools, platforms, or initiatives that already address the problem / Se registran herramientas, plataformas o iniciativas que ya abordan el problema |
| 3 | [`gaps/`](gaps/) | Identify validated missing capabilities after analyzing problems and solutions / Se identifican capacidades faltantes validadas tras analizar problemas y soluciones |
| 4 | — | Decide whether to act, adapt, prioritize, or not intervene / Se decide si actuar, adaptar, priorizar o no intervenir |

---

## Fundamental rule / Regla fundamental

**EN:** **No software is built without prior documentation.** Before designing tools, services, or technical initiatives, the team must be able to answer with documented evidence:

- What is the problem?
- Who is affected?
- What solutions already exist?
- Why are they insufficient?
- What capability is truly missing?

**ES:** **No se construye software sin documentación previa.** Antes de diseñar herramientas, servicios o iniciativas técnicas, el equipo debe poder responder con evidencia documentada:

- ¿Cuál es el problema?
- ¿Quién lo sufre?
- ¿Qué soluciones ya existen?
- ¿Por qué no son suficientes?
- ¿Qué capacidad falta realmente?

---

## Repository structure / Estructura del repositorio

```
registry/
├── problems/      # Documented problems / Problemas documentados
├── solutions/     # Existing solutions / Soluciones existentes
├── gaps/          # Unmet needs / Necesidades no cubiertas
└── templates/     # Documentation templates / Plantillas
```

---

## How to use this system / Cómo usar este sistema

### Document a new problem / Documentar un problema nuevo

**EN:**
1. Check if the problem already exists in [`problems/`](problems/).
2. Copy [`templates/problem-template.md`](templates/problem-template.md).
3. Complete all sections with verifiable facts.
4. Save the file in `problems/` with a descriptive name (e.g. `missing-persons.md`).
5. Open a pull request explaining your sources.

**ES:**
1. Revisa si el problema ya existe en [`problems/`](problems/).
2. Copia [`templates/problem-template.md`](templates/problem-template.md).
3. Completa todas las secciones con hechos verificables.
4. Guarda el archivo en `problems/` con un nombre descriptivo (ej.: `personas-desaparecidas.md`).
5. Abre un pull request explicando tus fuentes.

### Record an existing solution / Registrar una solución existente

**EN:**
1. Verify the related problem is documented.
2. Create a file in [`solutions/`](solutions/) describing the tool, platform, or initiative.
3. Link to the related problem and document strengths and limitations.
4. Open a pull request.

**ES:**
1. Verifica que el problema relacionado esté documentado.
2. Crea un archivo en [`solutions/`](solutions/) describiendo la herramienta, plataforma o iniciativa.
3. Enlaza al problema correspondiente y documenta fortalezas y limitaciones.
4. Abre un pull request.

### Identify a gap / Identificar una brecha

**EN:**
1. Make sure you have analyzed the problem and existing solutions.
2. Document in [`gaps/`](gaps/) what capability is missing and why current solutions do not cover it.
3. Open a pull request. Validated gaps are direct input for group decisions.

**ES:**
1. Asegúrate de haber analizado el problema y las soluciones existentes.
2. Documenta en [`gaps/`](gaps/) qué capacidad falta y por qué las soluciones actuales no la cubren.
3. Abre un pull request. Las brechas validadas son insumo directo para decisiones del grupo.

### Conventions / Convenciones

| EN | ES |
|----|-----|
| One topic per file | Un tema por archivo |
| Lowercase names with hyphens: `medical-supply-coordination.md` | Nombres en minúsculas con guiones: `coordinacion-insumos-medicos.md` |
| Link related documents across folders | Enlaza documentos relacionados entre carpetas |
| Prioritize verifiable facts over opinions | Prioriza hechos verificables sobre opiniones |
| Update existing documents instead of creating duplicates | Actualiza documentos existentes en lugar de crear duplicados |

---

## Principles / Principios

| EN | ES |
|----|-----|
| **Document before building** — Coordination precedes development | **Documentar antes de construir** — La coordinación precede al desarrollo |
| **Evidence over assumptions** — Every entry must be based on real observation | **Evidencia sobre suposiciones** — Cada entrada debe basarse en observación real |
| **Transparency** — Information must be useful to those outside the internal context | **Transparencia** — La información debe ser útil para quien no conoce el contexto interno |
| **Simplicity** — Markdown only. No APIs, services, or technical architecture | **Simplicidad** — Solo Markdown. Sin APIs, servicios ni arquitectura técnica |
| **Practical utility** — Every entry must help make a concrete decision | **Utilidad práctica** — Cada entrada debe ayudar a tomar una decisión concreta |

---

*Open Coordination Venezuela — Evidence-based public-interest coordination.*
*Open Coordination Venezuela — Coordinación de interés público basada en evidencia.*
