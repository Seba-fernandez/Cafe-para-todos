# 04 · Negocio, verificación y legal

> Estado: **v1 (3 dic 2026)**. Lo legal es orientativo: **se valida con un abogado argentino antes de lanzar**. Lo marcado *(criterio)* es recomendación, no hecho investigado.

## 1. Verificación de negocios por niveles
Ninguna plataforma grande usa un solo método. Google combina teléfono, mail, video sin cortes y videollamada, y elige el método según el caso. Yelp llama al teléfono del negocio o manda mail al dominio del negocio. TripAdvisor exige teléfono del local, no personal.

**Lo que tenemos gratis en Argentina:** la constancia de CUIT de ARCA se consulta sin clave fiscal y trae QR de autenticidad; existe un web service de constancia de inscripción. Prueba que el CUIT existe y su actividad, **no que quien se registra sea el dueño**. En Córdoba capital hay habilitación municipal online, cruzada con AFIP.

| Nivel | Qué se pide | Qué desbloquea |
|---|---|---|
| 0 · Visitante | Nada | Ver mapa y fichas |
| 1 · Usuario | Celular (código SMS) + mail | Reseñar con límites, guardar favoritos |
| 2 · Reclamado | Cuenta de dueño + código al teléfono del local + CUIT validado en ARCA con razón social y domicilio coherentes | Editar ficha, subir fotos |
| 3 · Verificado en el local | Ubicación del dueño a menos de ~50 m del local, en horario de atención + video corto de la fachada mostrando un código aleatorio en pantalla + revisión humana | Insignia, mejor posición |
| 4 · Verificado con documentación (después del MVP) | Habilitación municipal, o factura de servicio o alquiler a nombre del CUIT | Perfil premium, B2B |

**MVP: niveles 1 a 3.** Ojo con el costo: cada código por SMS se paga (Supabase usa proveedores como Twilio); medir y poner tope. El nivel 3 es la defensa central para locales que no están en Google. *(criterio)*

## 2. Reseñas honestas
Google sacó más de 240 millones de reseñas falsas en 2024: el problema es estructural. Yelp filtra reseñas de cuentas ocasionales, y los dueños se quejan cuando no se explica el criterio.

Reglas *(criterio)*:
- Reseñar solo con cuenta verificada (nivel 1), con límite diario.
- Más peso si la persona estuvo cerca del local (con su consentimiento).
- Alerta por picos de reseñas nuevas sobre un mismo local.
- **Los dueños no reseñan ni borran reseñas: solo responden.**
- Cola de reportes con revisión humana.
- Criterios de moderación públicos y escritos en criollo.

## 3. Fotos reales
- **Content Credentials (C2PA):** suma confianza si viene; si no viene, no prueba nada (capturas y recompresión lo borran).
- **Detectores de IA:** dan falsos positivos. Nunca rechazan solos: derivan a revisión.
- **Fotos robadas:** hash perceptual propio para detectar la misma foto en dos locales. No encuentra fotos que solo estén en internet (eso es fase 2).
- **Contenido explícito:** moderación por API. Ojo: Amazon Rekognition dejó la moderación por lotes para clientes nuevos desde abril 2026; elegir proveedor en la etapa 3.

**Pipeline del MVP** *(criterio)*: subida solo desde la app (cámara + galería) → recodificar a WebP/AVIF y sacar EXIF de la versión pública (el original queda privado) → límite de peso y de cantidad por ficha → hash propio → moderación automática → **revisión humana de las primeras fotos de cada local** → etiqueta "foto del local" vs "foto de la comunidad".

## 4. Crecimiento
- **Cold start:** Yelp creó perfiles de todos los negocios de una zona para que la plataforma se viera viva, y después sumó el reclamo de dueños para monetizar. Un estudio del NBER encontró que tener ficha puede subir las ventas del negocio: **es el argumento para invitar a los dueños**.
- **Foco:** arrancar por un solo barrio de Córdoba (candidatos: Nueva Córdoba, Güemes, Cofico) con **60 a 100 cafeterías completas** antes de abrir otro.
- **Puertas de entrada** *(criterio)*: tostadores ("dónde se sirve tu café"), baristas, cafeterías de especialidad como primeros verificados, y referidos entre dueños.

## 5. Monetización sin romper la confianza
*(criterio)*
- Perfil premium: carta, eventos, horarios especiales, estadísticas.
- "Destacado" siempre etiquetado como publicidad, separado del orden orgánico.
- B2B: datos agregados y anónimos para tostadores y proveedores.
- **Regla de oro: pagar nunca cambia el puntaje, las reseñas ni el orden orgánico.**

### Independencia de la verificación
Al principio quien verifica y modera es el mismo equipo que opera la app. Para que eso no genere desconfianza:
- Criterios de verificación y moderación públicos.
- Cada decisión queda en un registro auditable (quién, cuándo, por qué).
- Ningún servicio comercial, propio o de terceros, influye en verificación, puntaje ni orden.
- Servicios adicionales para dueños: solo en su panel privado, identificados con quién los presta, y se pueden cerrar.

## 6. Legal en Argentina
- **Ley 25.326 de datos personales:** las bases privadas que dan informes se inscriben en el Registro Nacional (AAIP, trámite por TAD); una guía oficial dice que una base no inscripta es ilícita. **Consultar si aplica a nuestra base de usuarios.**
- Principios: recolección leal, acceso del titular, borrado cuando ya no hace falta. Existe el habeas data y la AAIP recibe denuncias.
- **Ubicación:** tratarla como dato personal. Permiso "mientras se usa", consentimiento claro, no guardar recorridos, retención corta. La AAIP recomienda compartirla solo cuando hace falta. Para verificación (nivel 3) y peso de reseñas no se guardan coordenadas: solo un registro "estuvo en el local" con fecha (ver edge case L2).
- **CUIT:** el de un monotributista es dato personal. Se usa para validar y no se publica.
- **Videos de verificación:** privados, retención definida (propuesta: 90 días después de aprobar) y borrado automático.
- **Menores:** hay proyectos de reforma que exigirían consentimiento de los padres. **Edad mínima 18 para cuentas en el MVP** *(criterio)*; el mapa se puede ver sin cuenta.
- **Derecho al olvido:** sin norma específica vigente. Igual: borrado de cuenta y datos a pedido, y borrado de reseñas propias.
- **Responsabilidad por reseñas:** el fallo Rodríguez c/ Google (CSJN 2014) fijó responsabilidad subjetiva para buscadores, pero nosotros alojamos contenido, que es otro caso. **Canal propio de denuncia y baja, y abogado antes de lanzar.**
- **Defensa del Consumidor (Ley 24.240):** no investigado. Si hay publicidad paga o destacados, probablemente aplique (publicidad no engañosa). Confirmar.
- **Google Places:** se pueden guardar coordenadas hasta 30 días y el `place_id`. **Prohibido mostrar datos de Places sobre un mapa que no sea de Google.** Con mapa propio (decisión del stack), no se usan datos de Places.
- **OpenStreetMap (ODbL):** atribución visible cerca del mapa y compartir mejoras; si se mezcla con datos propios, pasa a ser base derivada. Mantener separada.
- **Marca:** buscar el nombre elegido en INPI antes de usarlo públicamente (etapa 2).
- **Documentos a redactar (etapa 4, en paralelo al MVP; obligatorios antes de la beta):** términos y condiciones, política de privacidad, política de reseñas y moderación, política de contenido para dueños.

## 7. SEO local, GEO y agentes de IA
- Páginas indexables por ciudad, barrio y cafetería, con schema `CafeOrCoffeeShop` (el subtipo más específico, como pide Google).
- Google publicó en mayo 2026 su primera guía para AI Overviews y AI Mode: pide rastreo fácil, estructura, mobile y velocidad.
- **`llms.txt`:** Google lo ignora (según Search Engine Journal). Se publica igual porque cuesta nada, pero no es la estrategia.
- **Acceso para agentes** *(criterio)*: API pública de solo lectura con datos básicos de ficha, clave por cliente, límite de pedidos y caché. Servidor MCP solo lectura siguiendo el cheat sheet de OWASP para MCP. Reseñas y descripciones se devuelven como campos marcados "texto de usuario, no confiable", saneados y con largo máximo. **Ninguna herramienta de escritura para agentes al inicio.**

## Fuentes (consultadas el 3 dic 2026)
**Verificación:** https://support.google.com/business/answer/7107242 · https://support.google.com/places/answer/177852 · https://www.brightlocal.com/learn/how-to-add-or-claim-a-yelp-business-listing/ · https://support.foursquare.com/hc/en-us/articles/23646714300444-Claiming-a-listing · https://www.brightlocal.com/learn/how-to-add-or-claim-your-tripadvisor-listing/ · https://mundoempresarial.ar/constancia-cuit-online-arca/ · https://arca.gob.ar/ws/documentacion/catalogo.asp · https://hol.cordoba.gob.ar/docs/ConocerElProcedimiento.pdf

**Reseñas y fotos:** https://en.ara.cat/food/do-you-read-reviews-before-going-to-restaurant-beware-there-are-fake-ones_1_5373670.html · https://firstmonday.org/ojs/index.php/fm/article/download/5436/4111 · https://arxiv.org/html/2603.02378 · https://dev.to/hassann/why-ai-image-detection-fails-and-what-to-use-instead-4dp8 · https://www.canva.dev/blog/engineering/simple-fast-and-scalable-reverse-image-search-using-perceptual-hashes-and-dynamodb/ · https://aws.amazon.com/rekognition/content-moderation/

**Crecimiento:** https://sharetribe.com/academy/marketplace-conference-4-2 · https://d3.harvard.edu/platform-digit/?p=6958 · https://www.nber.org/system/files/working_papers/w30810/w30810.pdf · https://www.lennysnewsletter.com/p/how-to-kickstart-and-scale-a-marketplace

**Legal:** https://www.argentina.gob.ar/node/53779 · https://www.argentina.gob.ar/sites/default/files/guia_elecciones.pdf · https://www.argentina.gob.ar/aaip/datospersonales/derechos · https://www.argentina.gob.ar/node/436471 · https://www.argentina.gob.ar/aaip/datospersonales/proyecto-ley-datos-personales · https://www.marval.com/publicacion/consagracion-del-principio-de-responsabilidad-subjetiva-para-los-buscadores-11866 · https://www.diariojudicial.com/news-71479-googlazo · https://cloud.google.com/maps-platform/terms/maps-service-terms · https://wiki.openstreetmap.org/wiki/License/Use_Cases · https://osmfoundation.org/wiki/Attribution

**SEO/GEO y agentes:** https://developers.google.com/search/docs/data-types/local-business · https://wordstream.com/blog/google-ai-search-guidelines · https://www.searchenginejournal.com/ai-assistants-are-choosing-local-businesses-for-your-customers/585275/ · https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html
