---
name: "master-brief-sebas"
description: "Brief maestro de Sebas antes de cualquier proyecto web (landing, sitio, ecommerce, web app, portfolio): qué preguntar, qué estándares aplicar siempre y en qué orden trabajar."
---

# MASTER BRIEF SEBAS

Usar siempre que Sebas pida diseñar, rediseñar o construir una web, landing, ecommerce, web app, portfolio o PWA, para él o para un cliente.

Objetivo: que nada importante quede sin definir antes de diseñar. Lo técnico se resuelve una vez (estándares fijos); lo creativo se decide en cada proyecto (preguntas).

## Cómo correr el brief

1. Leer lo que Sebas ya dio (mensaje, links, Instagram, archivos) y marcar cada punto del brief como **respondido**, **inferible** o **falta**.
2. Preguntar **solo lo que falta**, en orden de bloques. Usar la herramienta de preguntas de opción múltiple cuando esté disponible: máximo 4 preguntas por tanda, con opciones concretas y una recomendada primero.
3. Para lo inferible, proponer el valor y pedir confirmación en una línea, no preguntar en abierto.
4. Si Sebas dice "decidí vos", decidir con criterio y dejarlo escrito como supuesto.
5. Cerrar con un **resumen del brief** (una tabla por bloque: decisión, fuente, pendiente) antes de pasar a referencias o diseño. No diseñar ni codear hasta tener el bloque 0, 1, 4 y 5 resueltos.

## Bloques del brief (en este orden)

### 0. Tipo de sistema (destraba el resto)
| Tipo | Qué agrega |
| --- | --- |
| Landing | Una página, un objetivo, recorrido guiado |
| Sitio institucional | Varias páginas, navegación, contenido que crece |
| Sitio visual / portfolio | Imagen y movimiento mandan |
| Ecommerce | Catálogo, carrito, pagos, envíos, stock |
| Web app / dashboard | Usuarios, login, datos, estados de pantalla |
| PWA / app instalable | Uso en celular, notificaciones, offline |

### 1. Objetivo
- Acción final: consultar, comprar, reservar, registrarse.
- Cómo se mide el éxito.
- Plazo y presupuesto.

### 2. Público
- Quién entra y desde qué dispositivo principal.
- Qué duda o miedo tiene antes de decidir.
- Idioma, región, nivel técnico.

### 3. Material disponible
- Logo, manual de marca, fotos, videos, textos.
- Qué falta y quién lo produce.
- Testimonios reales, contacto, datos legales.

### 4. Dirección creativa
- Concepto: una idea rectora en una frase.
- Referencias: 3 que gustan (y por qué) y 1 que no.
- Paleta, tipografía, materialidad (texturas, estilo de foto, ilustración).
- Nivel de riesgo creativo: convencional ↔ experimental.
- Prohibidos (estilos o recursos que no quiere ver).
- Modo claro, oscuro o ambos.

### 5. Arquitectura y recorrido
- Secciones o páginas y su orden psicológico.
- CTA principal y cuántas veces aparece.
- Formato distinto por sección o estructura uniforme.
- Tipo de navegación (lateral, superior, fija).

### 6. Movimiento
- Nivel: nada, sutil o protagonista.
- Qué se anima y qué comunica cada animación.
- Scroll normal, fijo o narrativo.

### 7. Funcionalidades
Formulario, WhatsApp, mapa, reservas, blog, multi-idioma, buscador y filtros, newsletter, pagos, login, analytics.

### 8. Contenido editable
- Qué cambia el cliente solo y con qué frecuencia.
- Si hace falta panel admin y base de datos; roles.
- Quién mantiene el sitio después.

### 9. Extras según el tipo
- Ecommerce: variantes, stock, Mercado Pago, envíos, facturación, botón de arrepentimiento (obligatorio en Argentina para venta online).
- Web app: tipos de usuario, flujos principales, pantallas vacías, de error y de carga.

### 10. Entrega
- Qué se entrega: mockup, prototipo, código, sitio publicado.
- Rondas de cambios y quién aprueba.
- Dominio, mails del dominio, hosting.

## Estándares fijos (no preguntar, aplicar siempre salvo que Sebas diga lo contrario)

- Responsive real: mobile, tablet (incluido iPad) y desktop; menú mobile accesible.
- Carga progresiva: solo lo del primer pantallazo al inicio; imágenes con lazy loading, preload de lo crítico, animaciones importadas cuando su sección se acerca. Objetivo Lighthouse mobile 90+ y CLS 0.
- Imágenes optimizadas: AVIF/WebP, varios anchos, width/height, placeholder.
- Accesibilidad WCAG AA: contraste, teclado, foco visible, un solo h1, formularios con label y errores anunciados, respeto de prefers-reduced-motion.
- SEO completo: title, description, canonical, Open Graph, Twitter, datos estructurados, sitemap, robots, favicon y manifest.
- Contenido editable desde un panel simple cuando hay datos que cambian; lo que falte queda como placeholder marcado para completar desde ahí.
- Copy en el idioma y registro del público (por defecto, español rioplatense profesional).
- Nada de contenido inventado presentado como real: testimonios o datos de ejemplo siempre marcados como ejemplo.
- Prototipos sin indexar (noindex) hasta que el cliente apruebe.
- Stack por defecto: el de Sebas (HTML, CSS, JS, React + Vite, Supabase, GSAP o anime.js, Git, Vercel), salvo que el tipo de sistema pida otro.

## Orden de trabajo después del brief

1. ADN de la marca (relevar material y redes).
2. Referencias reales (Awwwards, Godly, Siteinspire, Land-book, Mobbin) con una nota de qué se toma de cada una.
3. Sistema de diseño: tokens de color, tipografía, espaciado, esquinas, movimiento y componentes firma.
4. Arquitectura sección por sección con el recorrido psicológico.
5. Wireframe mobile primero, después mockup.
6. Desarrollo por bloques reutilizables y separados del contenido.
7. QA: capturas desktop y mobile, modo oscuro, Lighthouse, teclado.
8. Deploy (GitHub + Vercel) y entrega con README y lista de pendientes del cliente.

Al terminar un proyecto, proponer a Sebas qué bloques nuevos vale la pena guardar en su biblioteca de componentes, ya desacoplados del contenido y la marca del cliente.