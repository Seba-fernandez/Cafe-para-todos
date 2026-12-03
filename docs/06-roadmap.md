# 06 · Roadmap por etapas

> Regla: una etapa no se cierra sin (1) entregables listos, (2) sus edge cases resueltos, (3) revisión del agente `revisor`. Nada de código de producto antes de la etapa 3.

**Piloto del MVP:** un solo barrio de Córdoba (candidatos: Nueva Córdoba, Güemes, Cofico), elegido en la etapa 1b con su total de cafeterías contado.

| Etapa | Qué sale | Criterio para cerrar | Estado |
|---|---|---|---|
| **0 · Esqueleto** | Repo, reglas (`CLAUDE.md`), agentes por rol, docs base | Repo subido a GitHub | ✅ 3 dic 2026 |
| **1 · Research** | Usuarios, competencia, negocio/legal, stack | Docs 02–05 revisados + edge cases D1–D2 decididos | 🟨 v1 en revisión |
| **1b · Validación** | 10 entrevistas, encuesta Docta Builders, barrio piloto elegido y contado, relevamiento de 20 cafés | Diferenciales confirmados o descartados con evidencia | ⬜ |
| **2 · Marca y design system** | Nombre (con búsqueda en INPI), concepto rector, tipografía, paleta, tokens light/dark, estilo de mapa, íconos de tipos, voz y tono | Revisión ciega + test de contraste + prueba de copy con usuarios | ⬜ |
| **3 · Arquitectura** | ADRs de stack, modelo de datos, RLS, monorepo, CI, tope de gasto | pgTAP y CI en verde con esqueleto vacío | ⬜ |
| **4 · Legal** (en paralelo a 5 y 6) | Términos, privacidad, reseñas y moderación, contenido para dueños; revisión de abogado | Docs revisados por abogado **antes de la beta** | ⬜ |
| **5 · MVP usuario** | Mapa + lista accesible, filtros, ficha, favoritos, offline | E2E de flujos críticos, presupuestos de performance cumplidos | ⬜ |
| **6 · MVP dueños** | Reclamo, verificación niveles 1–3, alta de local, fotos con pipeline, panel mínimo en la app | Flujos probados con 5 dueños reales | ⬜ |
| **7 · Web pública SEO/GEO** (post-MVP) | Páginas por ciudad, barrio y café; schema; sitemap; API solo lectura y MCP | Lighthouse 90+, schema válido, auditoría de seguridad | ⬜ |
| **8 · Beta cerrada** | Barrio piloto completo, 50 testers (incluye los 12 que pide Google Play durante 14 días), PITR activo | Métricas de `01-vision.md` | ⬜ |
| **9 · Lanzamiento** | Tiendas, prensa, alianzas con tostadores | — | ⬜ |
