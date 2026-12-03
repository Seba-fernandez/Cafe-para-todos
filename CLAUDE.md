# CLAUDE.md · reglas del repo

Este archivo manda sobre cualquier agente que trabaje acá. Si algo choca con esto, se frena y se pregunta.

## Qué es esto
App mobile first para encontrar cafeterías cerca, con mapa propio, filtros por tipo de café y alta de negocios verificados. Nombre y marca: pendientes (etapa 2).

## Cómo se trabaja
1. **Una etapa por vez.** No se escribe código de una etapa sin cerrar la anterior (ver `docs/06-roadmap.md`).
2. **Nada se borra sin preguntar.** Docs, migraciones, tokens y decisiones se actualizan; lo viejo pasa a `docs/decisiones/` con fecha y motivo.
3. **Cada decisión deja rastro.** Una decisión importante = un ADR en `docs/decisiones/AAAA-MM-DD-tema.md` (contexto, opciones, elección, consecuencias, edge cases).
4. **Edge cases primero.** Toda feature de negocio se cierra recién cuando tiene sus edge cases escritos en `docs/07-edge-cases.md`.
5. **Revisión ciega.** Antes de cerrar una etapa, el agente `revisor` (sin contexto previo) audita lo hecho.
6. **Dos repos.** Este es público: app oficial y docs de producto sin datos personales. Datos de personas, notas crudas de entrevistas, estrategia comercial sensible, ideas sin filtrar e instrucciones completas para Claude van al repo privado hermano. Ante la duda, privado (ver `docs/decisiones/2026-12-03-repo-publico-y-privado.md`).

## Agentes y modelos
| Rol | Archivo | Modelo |
| --- | --- | --- |
| Tech lead (dirige, decide, frena excesos) | `.claude/agents/tech-lead.md` | opus |
| Revisor independiente | `.claude/agents/revisor.md` | opus, contexto limpio |
| Product owner | `.claude/agents/product-owner.md` | sonnet |
| Product design | `.claude/agents/product-design.md` | sonnet |
| Frontend mobile/web | `.claude/agents/frontend.md` | sonnet |
| Backend + database | `.claude/agents/backend-db.md` | sonnet |
| Seguridad y legal técnico | `.claude/agents/seguridad.md` | sonnet |
| DevOps + QA | `.claude/agents/devops-qa.md` | haiku para tareas mecánicas, sonnet si falla |
Arranque recomendado: tech-lead, product-owner, product-design y revisor. El resto se suma en la etapa 3.

Lecturas masivas, relevamientos y chequeos repetitivos: haiku. Si un haiku falla o duda, escala a sonnet. Decisiones de arquitectura, negocio o marca: opus.

## Copy y tono (app, código, commits, README)
- Español rioplatense, natural, con voz propia. Voseo.
- Prohibido: frases neutras de plantilla, tono de IA ("¡Descubrí un mundo de…!", "experiencia única", "sin dudas"), emojis de relleno, exclamaciones dobles, signos de apertura forzados en microcopy corto.
- Nombres de variables y código en inglés; textos de UI en un archivo de idioma `es-AR` (ruta exacta: ADR de la etapa 3), nunca hardcodeados.
- Los marcadores de estado de los docs (✅ ⬜ 🟨) son la única excepción a la regla de emojis.
- Datos de ejemplo siempre marcados como ejemplo.

## Diseño
- Nada genérico: sin gradientes violeta por defecto, sin glassmorphism porque sí, sin tarjetas dentro de tarjetas, sin íconos de stock sin criterio.
- Todo valor visual sale de tokens (ruta exacta: ADR de la etapa 3). Cero valores hardcodeados.
- Accesibilidad WCAG 2.2 AA mínimo: táctiles de 44pt+, Dynamic Type, lector de pantalla, contraste, `reduce motion`.
- Referencias: apps mobile de primer nivel (ver `docs/inspiracion/`).

## Calidad (no negociable)
- TypeScript estricto. Validación con Zod en todo borde (formularios, API, Edge Functions).
- Tests: unit (Jest + RNTL), E2E mobile (Maestro), web (Playwright), API (Bruno/Postman), RLS (pgTAP).
- Migraciones versionadas, patrón expand/contract, soft delete. Nunca `DROP` sin ADR.
- CI en verde antes de mergear. Secretos solo en variables de entorno.

## Skills a usar sin que se pidan
Diseño/UX: `design-taste-frontend`, `design-standards`, `design:accessibility-review`, `design:ux-copy`, `mirada-cliente`. Avance: `protocolo-integral`. Código: `karpathy-guidelines`. Antes de aplicar una skill, chequear que sus reglas no contradigan este archivo; si contradicen, gana este archivo.
