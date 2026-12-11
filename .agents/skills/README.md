# .agents/skills/ — skills compartidas en formato Agent Skills estándar

Carpeta de skills de equipo en el formato estándar de Agent Skills. Objetivo: validar la portabilidad del Banco de Skills SOFIA a cualquier harness que cargue `.agents/skills/` (caso de prueba: Databricks Genie Code CLI, GA v0.5.1; informe INF-GENIE-CLI-001 en `vila-fe/sofia-human-ai-avf`, 11/12/2026, S-20261211-VIB).

Convenciones:

- Las skills de este directorio son **copias verbatim del canon** `skills/<nombre>/SKILL.md` de este repo (fuente canónica última: la página Notion vigente). No editar aquí: regenerar desde el canon y actualizar PROVENANCE.
- Formato idéntico al estándar Agent Skills: carpeta con `SKILL.md` (frontmatter `name` + `description`).
- Criterio de adopción de Genie Code CLI en el stack: PROP-GENIE-ADOPT-001 (propuesto) — solo si el test comparativo en sandbox (Genie vs `ug claude` vs harness propio) muestra ventaja real en la vía datos manteniendo gobernanza HITL y presupuesto; si no, este directorio queda únicamente como canal de distribución de skills.

## Provenance

| Skill | Origen | Fecha | Sesión |
|---|---|---|---|
| aprende-avfrere | copia verbatim de `skills/aprende-avfrere/SKILL.md` (homologado v1.0 + anexo v1.1) | 11/12/2026 | S-20261211-VIB |
| investigacion-herramientas | copia verbatim de `skills/investigacion-herramientas/SKILL.md` (homologado v1.0) | 11/12/2026 | S-20261211-VIB |
