# 05 · Stack técnico

> Estado: **propuesta v1 (3 dic 2026)**. Se confirma con ADR al arrancar la etapa 3. Versiones: verificar al instalar.

## Decisión en una línea
App con **Expo (React Native)**, web pública SEO con **Next.js**, ambas en un **monorepo TypeScript** que comparte tipos, validaciones y cliente de datos. Mapa **MapLibre** con estilo propio. Datos en **Supabase + PostGIS**.

## Tabla de stack
| Capa | Elección | Alternativa | Por qué |
|---|---|---|---|
| App iOS/Android | Expo SDK estable (57/58), New Architecture, Expo Router | Flutter | Mismo lenguaje que el resto del stack (React/TS), OTA, ecosistema |
| Web SEO + panel de dueños | Next.js 16 en Vercel | Astro | SSR/ISR, metadatos, sitemap; formularios largos van mejor en pantalla grande. **Después del MVP** |
| Código compartido | Monorepo (pnpm + Turborepo): tipos de DB, esquemas Zod, cliente, filtros | Copiar entre proyectos | Una sola fuente de verdad |
| Mapa | MapLibre Native (app) + MapLibre GL JS (web) | Mapbox, Google | Estilo propio en JSON versionable, sin costo por usuario |
| Tiles | PMTiles de Argentina autoalojado en Cloudflare R2 | MapTiler Cloud | Costo plano, sin depender de un tercero |
| Lugares (semilla) | Overture Places + Foursquare OS Places | Google Places | Licencias permisivas; base propia |
| Direcciones AR | Georef (datos.gob.ar) para normalizar + geocoder OSM/MapTiler para autocompletar | Google Geocoding | Costo bajo; medir alturas en Córdoba antes de decidir |
| DB / Auth / Storage | Supabase + PostGIS + RLS + Edge Functions | Neon + auth propia | Stack conocido por el equipo; PITR |
| Offline | TanStack Query persistido en MMKV; SQLite para favoritos y última zona | WatermelonDB | Simple primero |
| Imágenes | expo-image + CDN + AVIF/WebP + blurhash | Cloudflare Images | Rápido con mala señal |
| OTA | EAS Update con `runtimeVersion` por fingerprint | — | Diffs, canales, rollback |
| Calidad | Biome, Jest + RNTL, Maestro, Playwright + axe, pgTAP, Bruno | ESLint, Detox, Postman | Cobertura real con poco mantenimiento |
| CI | GitHub Actions | EAS Workflows | Estándar; migraciones desde CI |
| Observabilidad | Sentry + PostHog (con consentimiento, sin datos personales) | Datadog | Barato y respetuoso |
| Seguridad | OWASP MASVS 2.1 + MASTG 2.0, Zod, rate limiting | WAF pago | Checklist verificable |

## Por qué no…
- **PWA:** en iOS la ubicación, notificaciones y mapa nativo quedan cortos, y no estás en las tiendas.
- **Expo web para SEO:** las páginas por cafetería y por barrio necesitan SSR, metadatos y buen LCP. Next.js lo hace mejor.
- **Mapbox:** cobra por usuario activo mensual; el costo crece con el éxito.
- **Google Maps / Places como base:** desde marzo 2025 cambió el esquema de cobro, el estilo es limitado y sus términos solo permiten guardar `place_id` (y coordenadas por 30 días). No sirve para armar una base propia.
- **Expo SDK 55/56:** tuvieron una regresión de memoria con Hermes. Arrancar en 57 o superior.

## Qué entra al MVP y qué no
Una persona sola no sostiene todo el stack a la vez. **MVP:**
- App Expo (usuarios) + panel mínimo de dueño dentro de la misma app.
- Supabase + PostGIS + RLS.
- Tiles: OpenFreeMap para prototipo; PMTiles en R2 antes de la beta (los planes gratis de MapTiler y Protomaps no permiten uso comercial).
- Tests: pgTAP (RLS), unit con Jest + RNTL y 2–3 flujos críticos en Maestro.
- Sentry.

**Después del MVP** (ver `backlog.md`): web Next.js con SEO, API pública y MCP, Playwright, Bruno, PostHog, verificación nivel 4, C2PA, B2B.

## Datos de lugares: reglas
- **Fuente de verdad:** dueños y comunidad, con verificación. Las fuentes abiertas son solo semilla.
- Overture pasó a schema 2.0 (oct 2026, `taxonomy` reemplaza `categories`): fijar versión.
- OSM (licencia ODbL, share-alike) solo en tabla separada, si se usa.
- Datos abiertos = menos completos y frescos. Deduplicar y moderar antes de mostrar.
- En el alta, el pin que mueve el dueño manda sobre el geocoder. Se guardan dirección normalizada y coordenadas.

## Base de datos: reglas para no perder nada
- Búsqueda: columna `geography(Point,4326)` + índice GiST + RPC `nearby_cafes(lat, lng, radio, filtros)` con `ST_DWithin`. La misma RPC sirve a app y web.
- Migraciones solo por CLI en `supabase/migrations/`, revisadas en PR, aplicadas por CI. Nunca desde el dashboard.
- **Expand/contract:** agregar, escribir en ambos lados, migrar datos, cambiar lecturas, y recién después borrar. Nunca destructivo en el mismo release.
- Soft delete en cafeterías, reseñas y fotos. `audit_log` con triggers (quién, qué, antes, después).
- Compatibilidad de API con la versión anterior de la app + `min_supported_version` remoto.
- Backups: PITR (plan Pro, ~USD 100/mes por 7 días, **no entra en el tope de gasto de Supabase**) se activa antes de abrir la beta (etapa 8). Desde el día uno: `pg_dump` semanal a R2 y prueba de restauración trimestral. Tope de gasto mensual total: se define en el ADR de la etapa 3.

## Offline y performance
- La app abre y muestra lo último aunque no haya señal.
- Tiles de la ciudad activa precacheados.
- Escrituras (reseñas, favoritos) en cola local con reintentos e idempotency keys: nada de lo que escribe el usuario se pierde.
- Una OTA nunca puede requerir una migración local sin código que la ejecute de forma idempotente.
- **Presupuestos iniciales** (se ajustan midiendo): app interactiva < 2 s en gama media; primer mapa con datos < 1,5 s con caché; web LCP < 2,5 s, CLS < 0,1. Medidos en CI.

## Calidad
TypeScript `strict` + `noUncheckedIndexedAccess`. CI: typecheck → lint → unit → pgTAP en rama de Supabase → build de preview; EAS Build solo en tags. **pgTAP sobre RLS es el test más valioso del proyecto.**

## Accesibilidad mobile
44×44 pt (iOS) / 48×48 dp (Android). Dynamic Type sin romper layouts. **El mapa solo no es accesible: siempre hay vista de lista equivalente.** Contraste AA también en el estilo del mapa. Tipos de cafetería con ícono + texto, nunca solo color.

## Riesgos técnicos
1. Cobertura de lugares en Argentina (mitigación: semilla + dueños + medir por ciudad antes de lanzar).
2. Autocompletado de direcciones (Georef no autocompleta; probar con direcciones reales).
3. Licencias mezcladas (ODbL, atribuciones, términos de Google).
4. Madurez de MapLibre RN 11 + Expo: fijar versiones, probar en gama baja, no actualizar SDK el mes del lanzamiento.
5. OTA o migración incompatible: expand/contract, `runtimeVersion` estricto, rollback ensayado.
6. RLS mal configurada: pgTAP obligatorio.
7. Abuso (reseñas y locales falsos, scraping): moderación + rate limit + verificación desde el día uno.
8. Costos de PITR y tráfico: alertas de gasto.
9. Equipo de una persona con trabajo de día: automatizar todo, MVP chico y fechas realistas.
10. Costo de SMS para verificación (niveles 1 y 2): medir y poner tope.
11. Costo y tiempo de la revisión humana (fotos y verificación): definir antes de abrir altas (edge case V8).
12. Google Play exige para cuentas personales nuevas un test cerrado con 12 testers durante 14 días antes de publicar: reclutar testers en la etapa 8.

Fuentes: changelogs de Expo (SDK 55–58), blog de Next.js 16, docs de MapLibre RN, Protomaps, MapTiler, Google Maps Platform (términos y precios mar-2025), Overture Maps, Foursquare OS Places, Georef, docs de Supabase (backups, PITR, precios), releases de OWASP MASVS/MASTG.
