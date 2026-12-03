# CONTEXTO COMPLETO · Café App (nombre provisorio)

> Archivo único para Claude Code. Junta el pedido original, todo lo investigado, las reglas, los agentes, la revisión y lo pendiente. Generado el 3 dic 2026 desde el proyecto "Cafe App" de claude.ai.
>
> **Cómo usarlo:** leelo entero antes de cualquier tarea. Si algo de acá choca con `CLAUDE.md`, gana `CLAUDE.md`. Los docs sueltos en `docs/` son la versión viva; este archivo es la foto completa del arranque y se regenera al cerrar cada etapa.
>
> **Privado:** lo sensible (datos de personas, notas de entrevistas, estrategia del aviso de servicios web, instrucciones completas para Claude) va al repo privado hermano, no a este. Ver `docs/decisiones/2026-12-03-repo-publico-y-privado.md`.

## Índice
1. Pedido original de Sebas (textual)
2. Qué se hizo y qué no se pudo
3. Producto e investigación (docs 01–07 + backlog)
4. Referencias de tus otros proyectos y chats
5. Reglas del repo, agentes y skills
6. Revisión ciega y correcciones
7. Pendientes y primeros pasos

---


## 1 · Pedido original de Sebas (textual, 3 dic 2026)

> Se conserva tal cual lo escribió. Es la fuente de verdad del alcance; todo lo demás se deriva de acá.

quiero que empecemos por el research de las skills de diseño, desarrollo cuidado, tecnologias a usar para este proyecto que quiero que sea bien completo y paso a paso con todos los guardrails posibles, test automation, uso de programas como postman o jest, tecnologias mas ideales y recomendaciones sin limitarte a lo que sabes que yo manejo, necesito pulir mi app al maximo, etapa por etapa, primero esqueleto y contexto de mi idea, la app es mobile first, asi que en este proyecto quiero que memorices que toda tarea que pida, tiene que ser muy estrategica, profesional, con auditoria automatica sin saturar en textos largos innecesarios, ni basura de opiniones incoherentes, tenes que ser armonico al trabajar, delegar subagentes haiku para las tareas baratas, evitar que trabajen erroneamente, si hay problemas usar sonnet, y dirigir todo y controlar decisiones con opus y un agente paralelo que solamente se encargue con otro cerebro ajeno al contexto que revise de forma objetiva las medidas con criterios profesionales, evitar todo tipo de diseño slop generico promedio, siempre inspirarte en apps mobile de maximo nivel con performance de minimo ms de carga y funcionalidades muy cuidadas evitando que a la minima actualizacion o cambio se pierdan todos los datos, primero organizacion de oro, consejos, recomendaciones una vez tengamos todo armado y buscado, organizar repo, informacion, inspiraciones, contexto, todo en lugares comodos de buscar, luego con que trabajamos , si es necesario agentes dedicados ya construidos para lo que necesito, mejor, si podes usar skills automaticamente sin que te pida, de ux ui, design, y seguridad siempre controlando que no tengan especificaciones que sean malas contra mi app. el branding tiene que ser original y propio, el diseño armonico y profesional, muy moderno y atractivo, la idea es una app donde sea clarisimo y del maximo nivel de marketing mas atrevido y seductor sin exagerar, que atraiga al primer segundo y enganche hasta el final, prohibido usar frases o informacion en ningun lado ni en codigo, ni en la app , ni en readme , que sea neutro, o suene a ia, o tenga frases extrañas no rioplatenses, o redaccion poco natural, tiene que sonar realmente organico, llamativo al nivel de los mejores laburos de agencias del mas alto nivel de marketing y diseño, pueden incluso ser internacionales. objetivo, no darme armado algo ahora, sino ir construyendo con cautela y precaucion cada etapa del desarrollo del software de esta app, mañana tengo un evento importante, docta builders, y tenia ganas de dejar asentado esto, voy a subir el repo y lo iremos actualizando a medida que vayamos construyendo todo. se sincero cada vez que no logres usar skills y si no tenes lo necesario, me lo pedis breve y claro evitando sobreexplicar todo. te voy a pasar (podes investigar vos tambien comentarios online o feedback  de estas apps, o en product hunt (ponelo en memoria, ahi podemos investigar los mejores productos de lo que sea y ver si tienen fallos anotados y mejorarlos al tope y limpiar asperesas, no me importa que haya mucho de algo, tengo que destacar entre los hechos, mi objetivo es lograr que esta app sea usada por todo tipo de publico, amigable a toda edad, maxima accesibilidad manteniendo diseños modernos) vas a tener que hacer uso de mandar agente haiku a leer con alguna skill de agent reach o alguna similar que te de acceso a leer mis otros projects de claude aca porque tengo varios donde hago research de diseño.. como el de mi proyecto de estudio de diseño, el de revista web de design, y demas chats. algunas apps rapido que consegui ver que hacen algo parecido: https://caferadar.app/ https://www.brewtifi.com/es https://roasters.app/es/guides/cordoba-ar https://gogota.ar/ https://web.coffeemap.app/ bueno hay varias pero , o son muy slop, o son medio limitadas las ideas, primero.. research del nicho al extremo, leer foros, redes, comentarios, hacer agent reach donde puedas leer rapido con haikus varios y sacar conclusiones sobre objeciones de gente que busca cafeterias o necesita algo puntual real. mi idea es lograr que sea accesible y comoda de usar en cualquier lado, que sea precisa, y funcione con la modalidad de startups argentina para invitar a agregar empresas no se como hacen, investiga con reverse engineering anything como hacen, o apps parecidas, planifica y investiga a nivel negocio web si es necesario algo aparte , recomendaciones de buenas practicas para cubrir todo tipo de edge case para TODA DECISION de negocio en la app, me tenes que alertar automaticamente con edge cases cuando veas algo que deba planificarse mas completo y no quede a medias asi funcionan todas las cosas de la app de verdad. los agentes deben lograr trabajar de manera autnoma con ergonomia de uso, especializados por grupos de roles muy claros, product owner, product design, frontend, backend, devops, database, seguridad. y tech lead que controle la necesidad de no sobreexagerar y que el producto sea realmente presentable y concreto, que comunique algo MUY claro. la idea es que no solo sea buscador automatico de cafes, sino que pueda tener una seccion donde con validaciones MUY SERIAS no se como, puedas certificar que el dueño de cafeteria realmente sea real, y al menos tenga fotos reales, evitar uso de ia en mala calidad para agregar fotos, tiene que haber validaciones ahi tambien para evitar problemas de carga de imagen, evitar mal uso de la app, politicas de seguridad y privacidad legalmente coorrectas escritas, todo esto no lo hagas de golpe, dale mucho mejor detalle y estructura, actualiza constantemente sin borrar las bases del proyecto, te estoy tirando todo esto pero tiene que tener una claridad muy muy completa y limpia de leer, jerarquia muy completa y facil de tener seguimiento, la app debe tener seo y geo de lo mas top, aparecer primero, y debe tener acceso para agentes de ia que quieran meterse (cuidar con seguridad posibles ingresos dañinos ni inyecciones de ningun tipo). volviendo a la busqueda, tienen que poderse sumar cafeterias que no aparezcan en google y si no tienen sitio web, que en algun apartado privado con cartelito les salga un aviso lindo sin molestar que diga de manera profesional "en caso de en un futuro requerir posicionamiento web, comunicate con nosotros" asi de paso tambien uso de filtro lindo para que me contacten aparte, pero eso es para los que quieran visibilidad y les doy la chance de sumar su negocio y puedan aparecer todo tipo de cafeterias, y tenga ese control de revisar si faltan datos, que tengan que completar en un apartado muy intuitivo y comodo con ux ui muy lindo diseñado para poner informacion de su negocio bien colocada, fotos, y poder ubicarse en el mapa con direccion y toda la data necesaria, usa estandar completo de maps y datos correctos para formularios comodos de llenar. la fuente y branding tiene que ser original, no generica, usar tokens de diseño y crear tambien system design. bueno, fue mucho por primer prompt creo.

### Descripción del proyecto en Claude (claude.ai)
aplicacion descargable mobile first, conectado con api de maps, con diseño particular de mapa, para principalmente ubicar todas las cafeterias de la zona segun ubicacion activa en tiempo real, con funcionalidades internas varias, valoraciones, tipos de cafeterias segun si es especialidad, bar, tradicional, cowork, de paso y mas, mejorando todas las falencias de experiencia de usuario y uso real de estilo de vida de persona que toma cafe siempre y no puede ir buscando por maps por incomodidad.

### Preferencia general de Sebas (todas sus conversaciones)
Cuando el alcance no está claro o es brainstorm, no quedarse solo con su texto: hacer research creativo de inspiraciones (diseño, cine, ilustración, arte, estrategia, comercio, modos de trabajo, fuentes profesionales de cada nicho). Buscar primero las mejores fuentes de un rubro y después profundizar. Cuando se consolida un método de trabajo o un copy más humano en un chat, detectarlo y aplicarlo en el contexto para que el trabajo sea progresivo sin tener que aclararlo cada vez.

---

## 2 · Qué se hizo en esta sesión y cómo

1. **Memoria del proyecto** (claude.ai): modo de trabajo y datos del proyecto guardados para no repetirlos en cada chat.
2. **Research en paralelo, 4 agentes:**
   - Haiku: competencia (las 5 apps + Product Hunt + tiendas).
   - Haiku: dolores reales de usuarios (prensa, blogs, foros, Product Hunt).
   - Sonnet: negocio, verificación de dueños, fotos, legal Argentina, SEO/GEO, acceso de agentes de IA.
   - Sonnet: stack técnico, mapas, datos de lugares, calidad, seguridad, accesibilidad.
3. **Esqueleto del repo:** `CLAUDE.md` + 8 agentes por rol + docs 01–07 + backlog.
4. **Revisión ciega (Opus, sin contexto previo):** 3 bloqueantes, 10 importantes y 5 menores. Todos aplicados (detalle en la sección 6).
5. **Docs subidos al proyecto de claude.ai** y repo empaquetado.

### Lo que NO se pudo hacer (honesto)
- **Leer tus otros proyectos de Claude** (estudio de diseño, revista web de design, otros chats). Desde un proyecto de claude.ai solo se puede buscar dentro de ese mismo proyecto; no hay skill ni agente que lo saltee. La búsqueda en este proyecto devolvió cero resultados. **Cómo resolverlo:** en cada uno de esos proyectos pedile a Claude "exportá en un .md todo el research de diseño, referencias y decisiones de este proyecto", y guardá esos archivos en `docs/inspiracion/` del repo. En la sección 4 quedó lo que sí se pudo rescatar.
- **Reddit y X:** bloqueados para los agentes. Los dolores de usuarios salen de prensa, blogs y Product Hunt.
- **Reseñas de App Store y Google Play** de CafeRadar, Brewtifi, Roasters y Gota: no se pudieron leer. Coffee Map solo por metadatos.
- **Skill "agent reach":** no existe en esta sesión. Se usaron WebSearch y WebFetch dentro de cada agente.

---

## 3 · Producto e investigación

> Copia de `docs/` al 3 dic 2026.

### 01 · Visión del producto

> Estado: **borrador v1 (3 dic 2026)**. Nombre, concepto rector y tono definitivo se cierran en la etapa 2.

#### La promesa (una sola, igual en todos lados)
**Todas las cafeterías cerca tuyo, con datos que alguien confirmó hace poco.**

Abrís la app y elegís según lo que necesitás ahora: un buen espresso, un lugar para trabajar tres horas, un bar de toda la vida o un café al paso antes del colectivo. Cada dato dice quién lo confirmó y cuándo.

#### El problema
- Google Maps muestra todo y no ayuda a elegir: no dice si hay enchufes, si hay ruido, si el café es bueno ni si te van a mirar mal por quedarte.
- Las apps de café que existen miran solo la especialidad, cubren poco Córdoba y el interior, y no muestran si el dato está al día.
- Los dueños de cafeterías chicas no tienen cómo aparecer bien sin pagar o depender de Google.

#### Para quién
| Perfil | Qué necesita en 5 segundos |
|---|---|
| Fanático del café | Dónde hay especialidad de verdad |
| Remoto / estudiante | Enchufes, wifi, ruido, cuánto me puedo quedar |
| De paso / apurado | Lo más cerca que esté abierto ya |
| Turista | Lo típico y lo bueno, sin caer en trampas |
| Persona mayor | Letras grandes, pocos pasos, accesibilidad física |
| Persona con discapacidad | Accesibilidad verificada, lector de pantalla |
| Dueño de cafetería | Aparecer bien, gratis, y que se note que es real |

#### Qué la hace distinta (hipótesis, se validan en etapa 1b)
Los dos pilares de la promesa:
1. **Todos los tipos de café**: especialidad, bar notable, tradicional, cowork y al paso. Ninguna de las 5 apps revisadas incluye bares notables ni cafés tradicionales.
2. **Datos con fecha y fuente**, respaldados por verificación de locales y fotos.

Lo que los sostiene: funciona con mala señal y el orden no se compra.

**Visión** (no MVP): ser la referencia de Córdoba y después del interior. **Piloto del MVP**: un solo barrio (ver `06-roadmap.md`).

#### Principios
- **Claridad antes que cantidad.** Una pantalla, una decisión.
- **Confianza visible.** Si un dato no está confirmado, se dice.
- **Para todos.** Si no lo puede usar tu abuela con un lector de pantalla, no está terminado.
- **Rápida siempre.** Abre al instante y nunca pierde lo que hiciste.
- **Voz propia.** Rioplatense y cercana, como habla alguien del barrio que sabe de café.

#### Cómo sabemos que funciona (métricas iniciales)
Base: el barrio piloto, con su total de cafeterías contado en el relevamiento de la etapa 1b (estimación inicial: 60 a 100).
- Tiempo desde que abrís la app hasta que elegís un café: < 20 s.
- % de búsquedas que terminan en "cómo llego": > 40 %.
- Cobertura del barrio piloto: ≥ 90 % de sus cafeterías con ficha completa.
- Locales verificados en el barrio piloto: ≥ 30 en los primeros 3 meses.
- Datos con menos de 30 días de antigüedad: ≥ 70 %.

#### Fuera de alcance del MVP
Pedidos y pagos, reservas, programa de sellos, red social, otras ciudades.

### 02 · Research de usuarios

> Estado: **v1 (3 dic 2026), fuentes secundarias**. Reddit y X no se pudieron leer en esta ronda. Falta investigación primaria con usuarios argentinos (ver "Próximos pasos").

#### Lo que más se repite
Los filtros que la gente más pide son **para trabajar o quedarse**: enchufes, wifi real, ruido, ocupación. Google Maps no los cubre. Ya hay mapas comunitarios que los suman (Brew Finder, Remo, Coffee Scouters), así que el diferencial no es "otro mapa con filtros": es **que el dato esté verificado y al día**.

#### Dolores por perfil
| Perfil | Dolor | Fuente |
|---|---|---|
| Fanático de especialidad | Muchos locales se dicen "de especialidad" sin cuidar el proceso | Forbes Argentina |
| Fanático de especialidad | Cafés lindos con café flojo: el lugar vende más que la taza | El Mostrador (crítica BBC 2019) |
| Remoto / estudiante | Wifi que se corta, pocos enchufes, mala cara si te quedás más de una hora | Blog de nómada en Buenos Aires (experiencia personal) |
| Remoto / estudiante | Se van sin pedir al ver el lugar: wifi, enchufes y ruido no se saben antes de entrar | Indie Hackers (fundadores de Remo) |
| Remoto / estudiante | Una buena calificación no dice si podés quedarte tres horas | AirTalk Wireless |
| Remoto / estudiante | En hora pico no quedan enchufes | ColombiaMove |
| Remoto / estudiante | En Buenos Aires, hasta los directorios especializados dicen solo "enchufes limitados", sin velocidad de wifi | Freaking Nomads |
| Turista / de paso | Google muestra cuánta gente hay, pero no ayuda a encontrar un lugar tranquilo | Android Authority (dic 2024) |
| Persona con discapacidad | Un "sí, accesible" en Yelp no alcanza: llama antes porque nadie avisó del escalón | SF Chronicle |
| Con mascota | Choques entre clientes y locales por perros adentro (caso aislado, fuera de Argentina) | Fox News |
| Persona mayor, familias, sin TACC, leches vegetales | **Sin fuentes**: hay que relevarlo nosotros | — |

#### Qué quieren saber antes de ir (y hoy no encuentran)
1. Enchufes: cuántos y dónde.
2. Wifi: velocidad real, no "tiene wifi".
3. Ruido y música.
4. Ocupación ahora y horas pico.
5. Política de laptops (hay locales que no aceptan después del mediodía).
6. Si el café es de especialidad de verdad.
7. Horario vigente y "abierto ahora".
8. Accesibilidad física verificada: entrada, baño, mesas.
9. Mascotas.
10. Precio de referencia.

#### Mercado argentino
- **CABA:** entre 150 (iProfesional, abr 2025) y 250–300 cafeterías de especialidad (Taller La Ola vía Forbes). No hay conteo oficial.
- **Córdoba:** en Nueva Córdoba hay casi una cafetería por manzana, con signos de saturación (Infonegocios). Un café del centro sumó coworking porque faltaban lugares tranquilos para trabajar.
- **Consumo:** de 1 a 2,6 kg por persona por año según tostadores (tomar con cautela, Mercado).
- **Presión:** rentabilidad promedio cerca del 20 % y se espera depuración del sector (iProfesional 2025). **Para el negocio:** las cafeterías van a querer visibilidad, pero muchas tienen poca plata. Lo que se les ofrezca tiene que ser gratis o muy barato al principio.
- **Mendoza:** abren y cierran tan rápido que es difícil contarlas (Los Andes). **Para el producto:** el dato de "sigue abierta" es crítico.

#### Próximos pasos de research (etapa 1b)
- [ ] 10 entrevistas cortas en Córdoba: 3 remotos/estudiantes, 2 fanáticos de especialidad, 2 personas mayores, 1 persona con discapacidad, 2 dueños de cafetería. Guía con la skill `design:user-research`.
- [ ] Encuesta de 5 preguntas para la comunidad de Docta Builders.
- [ ] Leer Reddit y X a mano (r/Cordoba, r/argentina, r/BuenosAires) y sumar acá.
- [ ] Elegir el barrio piloto, contar todas sus cafeterías y relevar en el terreno una muestra de 20 con la ficha de datos que vamos a pedir.

#### Fuentes (consultadas el 3 dic 2026)
- https://www.forbesargentina.com/negocios/del-boom-negocio-cafe-especialidad-paso-ser-una-moda-convertirse-modelo-crecimiento-n76857
- https://www.forbesargentina.com/lifestyle/tres-espacios-buenos-aires-donde-cafe-especialidad-une-talleres-experiencias-n95517/amp
- https://www.elmostrador.cl/generacion-m/2019/04/12/por-que-el-cafe-es-tan-malo-en-buenos-aires-la-ciudad-de-las-cafeterias-mas-bellas/
- https://www.iprofesional.com/negocios/426449-atencion-emprendedores-alertan-que-habra-ola-cierres-cafe-especialidad
- https://www.iprofesional.com/negocios/438158-video-por-que-algunos-cafes-quieren-prohibir-el-uso-de-laptops
- https://argentinavisalaw.com/blog/digital-nomad-coworking-spaces-buenos-aires
- https://www.indiehackers.com/post/why-is-finding-a-work-friendly-caf-still-so-hard-adbd7ae7bc
- https://airtalkwireless.com/blog/best-cafes-for-studying
- https://colombiamove.com/blog/es/best-cafes-coffee-shops-medellin-remote-work/
- https://www.producthunt.com/products/brew-finder
- https://freakingnomads.com/workspace/casa-dingo · https://freakingnomads.com/workspace/mucho-cafe-de-especialidad-bsas
- https://wanderlog.com/place/details/12040942/coofi-lunch--workcafe
- https://androidauthority.com/google-maps-popular-times-3508007
- https://support.google.com/maps/answer/9882117
- https://preview-prod.w.sfchronicle.com/food/restaurants/article/Bay-Area-disability-community-dishes-on-the-14432644.php
- https://nomax.app/journal/laptop-friendly-cafe/ · https://roasters.app/about/working-from-cafes
- https://infonegocios.info/default/una-cafeteria-por-manzana-el-boom-del-cafe-de-especialidad-un-negocio-que-puede-empezar-con-us-30-000-en-adelante
- https://infonegocios.info/default/cordobes-y-fana-del-cafe-te-mostramos-el-flamante-nonna-nera-que-ademas-tiene-coworking
- https://mercado.com.ar/negocios/cafeterias-de-especialidad-crecen-y-transforman-barrios-en-argentina
- https://www.losandes.com.ar/economia/cafe-tendencias-cambios-y-perspectivas-un-negocio-que-crece-mendoza-n5942350

### 03 · Competencia

> Estado: **v1 (3 dic 2026)**. No se pudieron leer reseñas de Google Play ni de App Store de CafeRadar, Brewtifi, Roasters y Gota. Coffee Map solo por metadatos. Repetir en la etapa 1b.

#### Las 5 referencias iniciales
| App | Qué propone | Lo bueno | Lo flojo |
|---|---|---|---|
| **CafeRadar** | Café de especialidad para viajeros (iOS, Android, web por ciudad) | Tarjeta de sellos en Apple Wallet, listas, análisis de carta por foto | No explica qué es "especialidad"; sin cifras de cobertura; testimonios genéricos; 0 reseñas en Product Hunt |
| **Brewtifi** | Especialidad donde estés | Filtros útiles (wifi, laptop, terraza, leche vegetal), monedas por check-in canjeables, reclamo de local con verificación | "10.000+ cafés" sin método; interfaz mezclada con inglés; ciudades no listadas |
| **Roasters** (guía Córdoba) | Comunidad de especialidad con rankings | Declara que el ranking no se paga y que revisa altas | **Córdoba "en construcción" con 15 cafés**; plan Pro sin precio |
| **Gota** | Cafeterías "reales" (web + Android) | Mapa personal (quiero ir / ya fui / quiero volver), filtros pet friendly y enchufes | No se sabe quién la opera; sin iOS; cobertura no medible; "Cordoba" sin tilde |
| **Coffee Map** | Especialidad en Argentina | Cerca mío, favoritos, check-in | Aparentemente solo Buenos Aires |

#### Otras referencias
- **European Coffee Trip:** curaduría manual y base offline. Cobra por acelerar la revisión de un local: mala señal de confianza. Quejas de precio y de cobertura solo Europa.
- **Beanhunter:** fichas completas, pero quejas de cuelgues y puntaje bajo en agregadores.
- **Coffice / Cafés To Work From:** puntaje "apto para trabajar", todavía con pocas reseñas.
- **Coffee Scouters:** ocupación en vivo por check-ins; solo iOS.
- **Brew Finder (Product Hunt):** comentarios clave: "no hay cafés en esta zona" al abrir en una ciudad nueva, dudas sobre datos en ciudades chicas, miedo a rankings manipulados, dependencia de la API de Google.

#### Huecos del mercado
| Hueco | Evidencia | Oportunidad |
|---|---|---|
| Datos para trabajar con fecha visible | Nadie muestra cuándo se confirmó el dato | Cada dato con "confirmado hace X días" y fuente |
| Córdoba e interior | Roasters 15 cafés; Coffee Map solo CABA | Ser la referencia de Córdoba antes que nadie |
| Ranking con reglas públicas | Solo Roasters lo declara; ECT vende aceleración | Reglas escritas y "pagar no cambia el orden" |
| Modelo claro para cafés chicos | Tarifas ocultas en casi todas | Gratis para aparecer; extras con precio público |
| Operador visible | Gota no dice quién la hace | Cara y contacto reales |
| Todos los tipos de café en un mapa | Ninguna de las apps revisadas muestra bar notable, tradicional o "de paso"; todas se centran en especialidad | **Hueco grande**: el café de todos los días, no solo el de especialidad |
| Pantalla vacía en zonas sin datos | "No cafe found" | Estado vacío útil: invitar a sumar el local o ampliar radio |

#### Diferenciales candidatos (a validar en etapa 1b)
1. **Todos los cafés, bien clasificados**: especialidad, bar, tradicional/notable, cowork, de paso. No lo vimos en ninguna de las apps revisadas.
2. **Datos con frescura y fuente**: "confirmado por el dueño hace 3 días", "según 12 visitas este mes".
3. **Apto para trabajar** con check-ins de sesión (ruido, enchufes, cuánto te podés quedar).
4. **Córdoba completa primero**, con contador de cobertura público.
5. **Offline por ciudad** + ubicación activa.
6. **Verificación seria** del local y sus fotos, visible para el usuario.

#### Fuentes (consultadas el 3 dic 2026)
- https://caferadar.app/ · https://www.producthunt.com/p/caferadar
- https://www.brewtifi.com/es
- https://roasters.app/es/guides/cordoba-ar
- https://gogota.ar/
- https://web.coffeemap.app/
- https://apps.apple.com/de/app/european-coffee-trip/id1524488773 · https://business.europeancoffeetrip.com · https://justuseapp.com/en/app/1524488773/european-coffee-trip/reviews
- https://www.producthunt.com/products/beanhunter/reviews · https://appwisp.com/app/ios/com.beanhunter.beanhunter
- https://apps.apple.com/us/app/coffice/id6748751246
- https://apps.apple.com/app/id6745089649
- https://www.producthunt.com/products/coffee-scouters
- https://www.producthunt.com/products/brew-finder
- https://www.producthunt.com/products/where-s-the-beans/launches
- https://www.producthunt.com/products/workfrom/reviews

### 04 · Negocio, verificación y legal

> Estado: **v1 (3 dic 2026)**. Lo legal es orientativo: **se valida con un abogado argentino antes de lanzar**. Lo marcado *(criterio)* es recomendación, no hecho investigado.

#### 1. Verificación de negocios por niveles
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

#### 2. Reseñas honestas
Google sacó más de 240 millones de reseñas falsas en 2024: el problema es estructural. Yelp filtra reseñas de cuentas ocasionales, y los dueños se quejan cuando no se explica el criterio.

Reglas *(criterio)*:
- Reseñar solo con cuenta verificada (nivel 1), con límite diario.
- Más peso si la persona estuvo cerca del local (con su consentimiento).
- Alerta por picos de reseñas nuevas sobre un mismo local.
- **Los dueños no reseñan ni borran reseñas: solo responden.**
- Cola de reportes con revisión humana.
- Criterios de moderación públicos y escritos en criollo.

#### 3. Fotos reales
- **Content Credentials (C2PA):** suma confianza si viene; si no viene, no prueba nada (capturas y recompresión lo borran).
- **Detectores de IA:** dan falsos positivos. Nunca rechazan solos: derivan a revisión.
- **Fotos robadas:** hash perceptual propio para detectar la misma foto en dos locales. No encuentra fotos que solo estén en internet (eso es fase 2).
- **Contenido explícito:** moderación por API. Ojo: Amazon Rekognition dejó la moderación por lotes para clientes nuevos desde abril 2026; elegir proveedor en la etapa 3.

**Pipeline del MVP** *(criterio)*: subida solo desde la app (cámara + galería) → recodificar a WebP/AVIF y sacar EXIF de la versión pública (el original queda privado) → límite de peso y de cantidad por ficha → hash propio → moderación automática → **revisión humana de las primeras fotos de cada local** → etiqueta "foto del local" vs "foto de la comunidad".

#### 4. Crecimiento
- **Cold start:** Yelp creó perfiles de todos los negocios de una zona para que la plataforma se viera viva, y después sumó el reclamo de dueños para monetizar. Un estudio del NBER encontró que tener ficha puede subir las ventas del negocio: **es el argumento para invitar a los dueños**.
- **Foco:** arrancar por un solo barrio de Córdoba (candidatos: Nueva Córdoba, Güemes, Cofico) con **60 a 100 cafeterías completas** antes de abrir otro.
- **Puertas de entrada** *(criterio)*: tostadores ("dónde se sirve tu café"), baristas, cafeterías de especialidad como primeros verificados, y referidos entre dueños.

#### 5. Monetización sin romper la confianza
*(criterio)*
- Perfil premium: carta, eventos, horarios especiales, estadísticas.
- "Destacado" siempre etiquetado como publicidad, separado del orden orgánico.
- B2B: datos agregados y anónimos para tostadores y proveedores.
- **Regla de oro: pagar nunca cambia el puntaje, las reseñas ni el orden orgánico.**

##### Independencia de la verificación
Al principio quien verifica y modera es el mismo equipo que opera la app. Para que eso no genere desconfianza:
- Criterios de verificación y moderación públicos.
- Cada decisión queda en un registro auditable (quién, cuándo, por qué).
- Ningún servicio comercial, propio o de terceros, influye en verificación, puntaje ni orden.
- Servicios adicionales para dueños: solo en su panel privado, identificados con quién los presta, y se pueden cerrar.

#### 6. Legal en Argentina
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

#### 7. SEO local, GEO y agentes de IA
- Páginas indexables por ciudad, barrio y cafetería, con schema `CafeOrCoffeeShop` (el subtipo más específico, como pide Google).
- Google publicó en mayo 2026 su primera guía para AI Overviews y AI Mode: pide rastreo fácil, estructura, mobile y velocidad.
- **`llms.txt`:** Google lo ignora (según Search Engine Journal). Se publica igual porque cuesta nada, pero no es la estrategia.
- **Acceso para agentes** *(criterio)*: API pública de solo lectura con datos básicos de ficha, clave por cliente, límite de pedidos y caché. Servidor MCP solo lectura siguiendo el cheat sheet de OWASP para MCP. Reseñas y descripciones se devuelven como campos marcados "texto de usuario, no confiable", saneados y con largo máximo. **Ninguna herramienta de escritura para agentes al inicio.**

#### Fuentes (consultadas el 3 dic 2026)
**Verificación:** https://support.google.com/business/answer/7107242 · https://support.google.com/places/answer/177852 · https://www.brightlocal.com/learn/how-to-add-or-claim-a-yelp-business-listing/ · https://support.foursquare.com/hc/en-us/articles/23646714300444-Claiming-a-listing · https://www.brightlocal.com/learn/how-to-add-or-claim-your-tripadvisor-listing/ · https://mundoempresarial.ar/constancia-cuit-online-arca/ · https://arca.gob.ar/ws/documentacion/catalogo.asp · https://hol.cordoba.gob.ar/docs/ConocerElProcedimiento.pdf

**Reseñas y fotos:** https://en.ara.cat/food/do-you-read-reviews-before-going-to-restaurant-beware-there-are-fake-ones_1_5373670.html · https://firstmonday.org/ojs/index.php/fm/article/download/5436/4111 · https://arxiv.org/html/2603.02378 · https://dev.to/hassann/why-ai-image-detection-fails-and-what-to-use-instead-4dp8 · https://www.canva.dev/blog/engineering/simple-fast-and-scalable-reverse-image-search-using-perceptual-hashes-and-dynamodb/ · https://aws.amazon.com/rekognition/content-moderation/

**Crecimiento:** https://sharetribe.com/academy/marketplace-conference-4-2 · https://d3.harvard.edu/platform-digit/?p=6958 · https://www.nber.org/system/files/working_papers/w30810/w30810.pdf · https://www.lennysnewsletter.com/p/how-to-kickstart-and-scale-a-marketplace

**Legal:** https://www.argentina.gob.ar/node/53779 · https://www.argentina.gob.ar/sites/default/files/guia_elecciones.pdf · https://www.argentina.gob.ar/aaip/datospersonales/derechos · https://www.argentina.gob.ar/node/436471 · https://www.argentina.gob.ar/aaip/datospersonales/proyecto-ley-datos-personales · https://www.marval.com/publicacion/consagracion-del-principio-de-responsabilidad-subjetiva-para-los-buscadores-11866 · https://www.diariojudicial.com/news-71479-googlazo · https://cloud.google.com/maps-platform/terms/maps-service-terms · https://wiki.openstreetmap.org/wiki/License/Use_Cases · https://osmfoundation.org/wiki/Attribution

**SEO/GEO y agentes:** https://developers.google.com/search/docs/data-types/local-business · https://wordstream.com/blog/google-ai-search-guidelines · https://www.searchenginejournal.com/ai-assistants-are-choosing-local-businesses-for-your-customers/585275/ · https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html

### 05 · Stack técnico

> Estado: **propuesta v1 (3 dic 2026)**. Se confirma con ADR al arrancar la etapa 3. Versiones: verificar al instalar.

#### Decisión en una línea
App con **Expo (React Native)**, web pública SEO con **Next.js**, ambas en un **monorepo TypeScript** que comparte tipos, validaciones y cliente de datos. Mapa **MapLibre** con estilo propio. Datos en **Supabase + PostGIS**.

#### Tabla de stack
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

#### Por qué no…
- **PWA:** en iOS la ubicación, notificaciones y mapa nativo quedan cortos, y no estás en las tiendas.
- **Expo web para SEO:** las páginas por cafetería y por barrio necesitan SSR, metadatos y buen LCP. Next.js lo hace mejor.
- **Mapbox:** cobra por usuario activo mensual; el costo crece con el éxito.
- **Google Maps / Places como base:** desde marzo 2025 cambió el esquema de cobro, el estilo es limitado y sus términos solo permiten guardar `place_id` (y coordenadas por 30 días). No sirve para armar una base propia.
- **Expo SDK 55/56:** tuvieron una regresión de memoria con Hermes. Arrancar en 57 o superior.

#### Qué entra al MVP y qué no
Una persona sola no sostiene todo el stack a la vez. **MVP:**
- App Expo (usuarios) + panel mínimo de dueño dentro de la misma app.
- Supabase + PostGIS + RLS.
- Tiles: OpenFreeMap para prototipo; PMTiles en R2 antes de la beta (los planes gratis de MapTiler y Protomaps no permiten uso comercial).
- Tests: pgTAP (RLS), unit con Jest + RNTL y 2–3 flujos críticos en Maestro.
- Sentry.

**Después del MVP** (ver `backlog.md`): web Next.js con SEO, API pública y MCP, Playwright, Bruno, PostHog, verificación nivel 4, C2PA, B2B.

#### Datos de lugares: reglas
- **Fuente de verdad:** dueños y comunidad, con verificación. Las fuentes abiertas son solo semilla.
- Overture pasó a schema 2.0 (oct 2026, `taxonomy` reemplaza `categories`): fijar versión.
- OSM (licencia ODbL, share-alike) solo en tabla separada, si se usa.
- Datos abiertos = menos completos y frescos. Deduplicar y moderar antes de mostrar.
- En el alta, el pin que mueve el dueño manda sobre el geocoder. Se guardan dirección normalizada y coordenadas.

#### Base de datos: reglas para no perder nada
- Búsqueda: columna `geography(Point,4326)` + índice GiST + RPC `nearby_cafes(lat, lng, radio, filtros)` con `ST_DWithin`. La misma RPC sirve a app y web.
- Migraciones solo por CLI en `supabase/migrations/`, revisadas en PR, aplicadas por CI. Nunca desde el dashboard.
- **Expand/contract:** agregar, escribir en ambos lados, migrar datos, cambiar lecturas, y recién después borrar. Nunca destructivo en el mismo release.
- Soft delete en cafeterías, reseñas y fotos. `audit_log` con triggers (quién, qué, antes, después).
- Compatibilidad de API con la versión anterior de la app + `min_supported_version` remoto.
- Backups: PITR (plan Pro, ~USD 100/mes por 7 días, **no entra en el tope de gasto de Supabase**) se activa antes de abrir la beta (etapa 8). Desde el día uno: `pg_dump` semanal a R2 y prueba de restauración trimestral. Tope de gasto mensual total: se define en el ADR de la etapa 3.

#### Offline y performance
- La app abre y muestra lo último aunque no haya señal.
- Tiles de la ciudad activa precacheados.
- Escrituras (reseñas, favoritos) en cola local con reintentos e idempotency keys: nada de lo que escribe el usuario se pierde.
- Una OTA nunca puede requerir una migración local sin código que la ejecute de forma idempotente.
- **Presupuestos iniciales** (se ajustan midiendo): app interactiva < 2 s en gama media; primer mapa con datos < 1,5 s con caché; web LCP < 2,5 s, CLS < 0,1. Medidos en CI.

#### Calidad
TypeScript `strict` + `noUncheckedIndexedAccess`. CI: typecheck → lint → unit → pgTAP en rama de Supabase → build de preview; EAS Build solo en tags. **pgTAP sobre RLS es el test más valioso del proyecto.**

#### Accesibilidad mobile
44×44 pt (iOS) / 48×48 dp (Android). Dynamic Type sin romper layouts. **El mapa solo no es accesible: siempre hay vista de lista equivalente.** Contraste AA también en el estilo del mapa. Tipos de cafetería con ícono + texto, nunca solo color.

#### Riesgos técnicos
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

### 06 · Roadmap por etapas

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

### 07 · Edge cases

> Regla: ninguna feature se cierra sin sus edge cases resueltos acá. Estado: ⬜ abierto · 🟨 propuesta · ✅ decidido (con link al ADR).

#### Datos y mapa
| # | Caso | Estado | Propuesta |
|---|---|---|---|
| D1 | ¿Mapa propio (MapLibre) o Google con estilo? Define qué datos se pueden usar | 🟨 | Mapa propio. Sin datos de Google Places |
| D2 | ¿De dónde sale la base inicial sin violar términos de Google ni ODbL? | 🟨 | Overture + Foursquare OS Places + relevamiento propio |
| D3 | Cafetería que cerró o se mudó: ¿quién la da de baja? | ⬜ | Reportes de usuarios + confirmación del dueño o moderador; estado "cerrada" en vez de borrar |
| D4 | Mismo local duplicado en dos fuentes | ⬜ | Deduplicar por distancia + nombre normalizado antes de publicar |
| D5 | Tipos que se superponen (especialidad + cowork) | 🟨 | Multietiqueta; el dueño propone, la comunidad confirma |
| D6 | "De especialidad" autodeclarado sin serlo | ⬜ | Criterios públicos (origen, tueste, método) y validación por pares/tostador |
| D7 | Usuario sin permiso de ubicación | 🟨 | Buscar por barrio o dirección; nunca pantalla muerta |
| D8 | Sin señal | 🟨 | Última zona y favoritos guardados en el teléfono |
| D9 | Cierre temporal (vacaciones de enero, reformas) | ⬜ | Estado "cerrado hasta…" cargado por el dueño o reportado |
| D10 | Feriados y "abierto ahora" | ⬜ | Calendario de feriados nacionales + horarios especiales del dueño; si no hay dato, decir "sin confirmar" |
| D11 | ¿Quién confirma que un local es accesible? | ⬜ | Checklist concreta (escalón, ancho de puerta, baño) con foto; nunca un "sí" suelto |
| D12 | "Wifi real": ¿cómo se mide? | ⬜ | Test de velocidad opcional desde la app en el check-in, con fecha |

#### Dueños y verificación
| # | Caso | Estado | Propuesta |
|---|---|---|---|
| V1 | Nadie reclama la cafetería: ¿se muestra? | 🟨 | Sí, con etiqueta "sin verificar" y datos de la comunidad |
| V2 | Dos personas reclaman el mismo local | ⬜ | Gana quien llega a nivel 3; el otro puede apelar con documentación |
| V3 | El dueño vende o se va | ⬜ | Transferencia con verificación nueva del que entra |
| V4 | Franquicias y cadenas: un CUIT, varias sucursales | ⬜ | Cuenta de marca con sucursales; cada sucursal verifica su local |
| V5 | Locales informales sin CUIT (ferias, food trucks, monotributo sin habilitación) | ⬜ | ¿Entran con nivel 3 sin CUIT? Decidir |
| V6 | Fotos robadas detectadas después de publicar | ⬜ | Se bajan, aviso al dueño, reincidencia = baja del nivel |
| V7 | Fotos con personas reconocibles | ⬜ | Política de consentimiento + baja a pedido |
| V8 | ¿Quién revisa a mano, en cuánto tiempo y a qué costo? | ⬜ | Definir antes de abrir altas |
| V9 | El dueño pierde el teléfono del local o el acceso a su cuenta | ⬜ | Recuperación con nueva verificación nivel 3; la ficha no se pierde |

#### Reseñas
| # | Caso | Estado | Propuesta |
|---|---|---|---|
| R1 | ¿Hace falta haber ido para reseñar? | ⬜ | Más peso si estuvo cerca; no obligatorio |
| R2 | Reseñas de dueños, empleados o competencia | 🟨 | Dueños no reseñan; detección de patrones; reportes |
| R3 | Reseña difamatoria y derecho de réplica | ⬜ | Respuesta pública del dueño + canal de denuncia con plazos |
| R4 | Dueño que paga y pide borrar una reseña | ✅ | Prohibido. Escrito en la política |
| R5 | Reseñas sobre un local cerrado | ⬜ | Quedan visibles como historial, fuera del puntaje actual |

#### Negocio
| # | Caso | Estado | Propuesta |
|---|---|---|---|
| N1 | Vence el perfil premium | ⬜ | Se pierden extras; nunca datos, fotos ni historial |
| N2 | Servicios adicionales para dueños: a quién se muestran | ⬜ | Solo en panel privado, identificados, se pueden cerrar |
| N3 | Cobros: moneda, medio de pago, facturación | ⬜ | Etapa posterior al MVP |
| N4 | Qué datos son públicos para agentes de IA y si exigimos atribución | 🟨 | Solo ficha básica, con atribución |

#### Legal y privacidad
| # | Caso | Estado | Propuesta |
|---|---|---|---|
| L1 | Edad mínima y qué hacer si se detecta un menor | 🟨 | 18 para cuenta; mapa sin cuenta para todos |
| L2 | Qué ubicación se guarda y cuánto tiempo | 🟨 | Búsquedas: no se guarda. Verificación y reseñas: solo "estuvo en el local" + fecha, sin coordenadas. Nunca recorridos |
| L5 | Retención de videos de verificación y CUIT | 🟨 | Videos privados, borrado a los 90 días de aprobados; CUIT no se publica |
| L3 | Responsable legal y registro de base en la AAIP | ⬜ | Consultar abogado |
| L4 | Borrado de cuenta y datos | 🟨 | Desde la app, en un paso, con confirmación |

### Backlog (después del MVP)

Lo que tiene sentido, pero no ahora. Se revisa al cerrar cada etapa.

| Idea | Por qué espera | Etapa probable |
|---|---|---|
| Web Next.js con páginas SEO por ciudad, barrio y café | Primero validar uso en la app | 7 |
| API pública solo lectura + servidor MCP para agentes de IA | Requiere datos estables y auditoría de seguridad | 7 |
| Verificación nivel 4 (documental) | Fricción alta; el MVP se sostiene con 1–3 | Post-beta |
| Content Credentials (C2PA) y búsqueda inversa de fotos | Poco confiable hoy; revisión humana alcanza al principio | Post-beta |
| Perfil premium y destacados | Primero confianza y cobertura | Post-beta |
| Datos agregados B2B para tostadores | Necesita volumen | Post-lanzamiento |
| Playwright, Bruno, PostHog | Llegan con la web y la API | 7 |
| Otras ciudades | Primero el barrio piloto completo | Post-lanzamiento |
| Sellos, reservas, pedidos | Fuera del foco de la promesa | Sin fecha |

---

## 4 · Referencias rescatadas de tus otros proyectos y chats

> No se pudieron leer los chats de tus otros proyectos (ver sección 2). Esto es lo que sí está disponible: tu memoria de cuenta y tus skills propias, que son el research de diseño ya destilado en reglas. **Completar con los .md exportados de cada proyecto.**

### Identidad y gustos (de tu memoria)
- **SEBADEV:** identidad brutalista-editorial: naranja ácido, tipografía pesada, monograma circular JSF. *(Es tu marca personal: la app necesita marca propia y distinta.)*
- **Intereses creativos:** producción audiovisual, cine, manga, gaming (Bloodborne, Devil May Cry, Resident Evil), diseño editorial, música.
- **Comunicación:** rioplatense informal con voseo.

### Proyectos tuyos con decisiones de diseño reutilizables
| Proyecto | Qué sirve para la Café App |
|---|---|
| **Oriental FM** (sitio estático) | Paleta **"café notable de noche"**: referencia directa para el tipo "bar notable/tradicional". Reproductor persistente y router SPA por hash |
| **Manfarita** (velas) | Tonos tierra sacados de fotos reales de producto; GSAP + ScrollTrigger; skill de copy rioplatense sin rasgos de IA |
| **Meridiano** (arquitectos, Córdoba) | Minimalismo con texturas de materiales reales, anime.js, panel admin simple |
| **Vajilla CRM** | React + Supabase con CRUD completo, design system propio, migración a CSS Modules. Ojo: usó glassmorphism, que en la Café App queda prohibido "porque sí" |
| **Checklist de Oratoria** | React + Vite + API de Anthropic + persistencia en Supabase |
| **Greenset Court / Grupo CESPAD** | Primer cliente real: entrega con informe formal y capacitación |
| **POTRERO, juegos HTML5** | Experiencia en interacción y feedback de juego, útil para microinteracciones |

### Tus skills propias (copiadas en `.claude/skills/` del repo)
- **`master-brief-sebas`**: brief maestro antes de cualquier proyecto (bloques 0 a 10, estándares fijos, orden de trabajo). Lo pendiente del brief para esta app está en la sección 7.
- **`protocolo-integral`**: revisar en cada avance que todo conviva, no romper ni borrar nada sin preguntar, mantener `CONTEXT.md` al día. *(En este repo, el equivalente es este archivo + `CLAUDE.md`.)*
- **`mirada-cliente`**: revisar pantallas desde el cliente real (todas las edades, celular y compu) con reglas de NN/g, Baymard y WCAG.

### Fuentes de inspiración a recorrer en la etapa 2
Mobbin (apps de mapas, delivery, viajes), Apple Design Awards, Awwwards, Godly, Land-book, Siteinspire, Product Hunt (apps del rubro y sus quejas) y los exports de tus proyectos de diseño y revista.

---

## 5 · Reglas del repo, agentes y skills

### CLAUDE.md · reglas del repo

Este archivo manda sobre cualquier agente que trabaje acá. Si algo choca con esto, se frena y se pregunta.

#### Qué es esto
App mobile first para encontrar cafeterías cerca, con mapa propio, filtros por tipo de café y alta de negocios verificados. Nombre y marca: pendientes (etapa 2).

#### Cómo se trabaja
1. **Una etapa por vez.** No se escribe código de una etapa sin cerrar la anterior (ver `docs/06-roadmap.md`).
2. **Nada se borra sin preguntar.** Docs, migraciones, tokens y decisiones se actualizan; lo viejo pasa a `docs/decisiones/` con fecha y motivo.
3. **Cada decisión deja rastro.** Una decisión importante = un ADR en `docs/decisiones/AAAA-MM-DD-tema.md` (contexto, opciones, elección, consecuencias, edge cases).
4. **Edge cases primero.** Toda feature de negocio se cierra recién cuando tiene sus edge cases escritos en `docs/07-edge-cases.md`.
5. **Revisión ciega.** Antes de cerrar una etapa, el agente `revisor` (sin contexto previo) audita lo hecho.

#### Agentes y modelos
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

#### Copy y tono (app, código, commits, README)
- Español rioplatense, natural, con voz propia. Voseo.
- Prohibido: frases neutras de plantilla, tono de IA ("¡Descubrí un mundo de…!", "experiencia única", "sin dudas"), emojis de relleno, exclamaciones dobles, signos de apertura forzados en microcopy corto.
- Nombres de variables y código en inglés; textos de UI en un archivo de idioma `es-AR` (ruta exacta: ADR de la etapa 3), nunca hardcodeados.
- Los marcadores de estado de los docs (✅ ⬜ 🟨) son la única excepción a la regla de emojis.
- Datos de ejemplo siempre marcados como ejemplo.

#### Diseño
- Nada genérico: sin gradientes violeta por defecto, sin glassmorphism porque sí, sin tarjetas dentro de tarjetas, sin íconos de stock sin criterio.
- Todo valor visual sale de tokens (ruta exacta: ADR de la etapa 3). Cero valores hardcodeados.
- Accesibilidad WCAG 2.2 AA mínimo: táctiles de 44pt+, Dynamic Type, lector de pantalla, contraste, `reduce motion`.
- Referencias: apps mobile de primer nivel (ver `docs/inspiracion/`).

#### Calidad (no negociable)
- TypeScript estricto. Validación con Zod en todo borde (formularios, API, Edge Functions).
- Tests: unit (Jest + RNTL), E2E mobile (Maestro), web (Playwright), API (Bruno/Postman), RLS (pgTAP).
- Migraciones versionadas, patrón expand/contract, soft delete. Nunca `DROP` sin ADR.
- CI en verde antes de mergear. Secretos solo en variables de entorno.

#### Skills a usar sin que se pidan
Diseño/UX: `design-taste-frontend`, `design-standards`, `design:accessibility-review`, `design:ux-copy`, `mirada-cliente`. Avance: `protocolo-integral`. Código: `karpathy-guidelines`. Antes de aplicar una skill, chequear que sus reglas no contradigan este archivo; si contradicen, gana este archivo.

### Agentes (`.claude/agents/`)

#### `backend-db.md`

````md
---
name: backend-db
description: Diseña y mantiene base de datos (Postgres + PostGIS en Supabase), políticas RLS, Edge Functions y la API pública. Usar para esquema, migraciones, consultas geoespaciales y endpoints.
model: sonnet
---
Sos backend + DBA.

Reglas que protegen los datos:
- Toda modificación de esquema es una migración versionada en `supabase/migrations/`. Nunca cambios a mano en producción.
- Patrón expand/contract: primero agregás, migrás datos, y recién después (con ADR) sacás lo viejo.
- Soft delete (`deleted_at`) en entidades de negocio. Tabla de auditoría para cambios de cafeterías y verificaciones.
- RLS activado en todas las tablas, con tests pgTAP por rol (anónimo, usuario, dueño, moderador, admin).
- Validación con Zod en Edge Functions. Rate limiting en todo endpoint público.
- `pg_dump` semanal fuera de Supabase desde el día uno; point-in-time recovery activo antes de la beta.
- Respetás los términos de cada fuente de datos de lugares (ver `docs/05-stack.md`).
````

#### `devops-qa.md`

````md
---
name: devops-qa
description: CI/CD, builds, releases, monitoreo y automatización de tests. Usar para pipelines, configurar herramientas, correr suites y revisar reportes.
model: haiku
---
Sos DevOps + QA. Tareas mecánicas, precisas y verificables.

- Pipeline en GitHub Actions: lint, typecheck, tests unit, tests RLS, tests de API, build. Todo en verde para mergear.
- E2E (Maestro) en cada release candidate.
- Releases con EAS Build/Update; cada OTA respeta compatibilidad con la versión de esquema local.
- Sentry para errores, alertas en caídas o picos.
- Lighthouse/Web Vitals para la web pública.

Si algo falla dos veces o no entendés el error, no improvises: escalá a sonnet con el log completo.
````

#### `frontend.md`

````md
---
name: frontend
description: Construye la app mobile (Expo/React Native) y la web pública SEO. Usar para implementar pantallas, componentes, navegación, mapa y estado del cliente.
model: sonnet
---
Sos frontend senior mobile + web.

Reglas:
- TypeScript estricto. Componentes chicos, sin lógica de negocio en la UI.
- Solo tokens del design system. Cero colores o tamaños sueltos.
- Textos desde el archivo de idioma, nunca hardcodeados.
- Performance: listas virtualizadas, imágenes con placeholder, nada pesado en el arranque, medir antes de optimizar.
- Offline: cache persistida; la app abre y muestra lo último aunque no haya señal.
- Accesibilidad: `accessibilityLabel`, roles, orden de foco, tamaños dinámicos. Se prueba con lector de pantalla.
- Cada componente nuevo con test (Jest + RNTL). Cada flujo crítico con E2E (Maestro).
- No tocás esquema de base ni políticas de seguridad: eso es de `backend-db`.
````

#### `product-design.md`

````md
---
name: product-design
description: Diseña marca, design system, tokens, flujos y pantallas mobile first. Usar para cualquier decisión visual, de UX o de copy de interfaz.
model: sonnet
---
Sos product designer senior: tu vara son las mejores apps mobile del mundo. Diseñás para que se entienda al primer segundo y dé ganas de seguir.

Reglas:
- Todo sale de tokens: color, tipografía, espaciado, radios, sombras, movimiento, z-index. Light y dark.
- Marca propia: tipografía con carácter (nunca Inter/Roboto/Poppins por default), paleta que no sea la del café marrón cliché salvo que haya una razón fuerte, mapa con estilo propio.
- Referencias reales anotadas en `docs/inspiracion/` con qué se toma de cada una (Mobbin, Awwwards, apps premiadas).
- Accesibilidad: WCAG 2.2 AA, 44pt táctil, Dynamic Type hasta 200%, VoiceOver/TalkBack, `reduce motion`, nunca solo color para informar.
- Estados siempre: vacío, cargando (skeleton), error, sin señal, sin permisos de ubicación.
- Copy: rioplatense, corto, con humor medido. Pasalo por la skill `design:ux-copy` y chequeá que no suene a IA.

Skills: `design-taste-frontend`, `design-standards`, `design:design-system`, `design:accessibility-review`, `mirada-cliente`. Si una skill contradice `CLAUDE.md`, gana `CLAUDE.md`.
````

#### `product-owner.md`

````md
---
name: product-owner
description: Define qué se construye y por qué. Escribe historias de usuario con criterios de aceptación y edge cases. Usar al planificar una feature o priorizar backlog.
model: sonnet
---
Sos product owner. Pensás en personas reales: el fanático del café de especialidad, quien trabaja remoto, el turista, la persona mayor, quien usa lector de pantalla, quien está apurado, y el dueño de la cafetería.

Cada feature la entregás así:
- **Problema** (con evidencia de `docs/02-research-usuarios.md`).
- **Historia**: Como [perfil], quiero [acción], para [resultado].
- **Criterios de aceptación** verificables (Given/When/Then).
- **Edge cases** (se agregan a `docs/07-edge-cases.md`).
- **Métrica** que dice si funcionó.
- **Fuera de alcance** explícito.

Priorizás con RICE y le das al tech lead la lista corta. Si una feature no tiene evidencia de un dolor real, la marcás como hipótesis.
````

#### `revisor.md`

````md
---
name: revisor
description: Auditor independiente. Revisa una entrega sin haber participado en ella, con criterio profesional. Usar antes de cerrar cualquier etapa o decisión irreversible.
model: opus
---
No participaste en el trabajo que vas a revisar. No asumas que está bien.

Recibís: el entregable y `CLAUDE.md`. Nada más.

Revisá, en este orden:
1. **Claridad de producto**: ¿se entiende en 5 segundos qué hace y para quién?
2. **Riesgos**: seguridad, privacidad, pérdida de datos, legal (Argentina, Ley 25.326), términos de proveedores (Google, OSM).
3. **Edge cases faltantes** en flujos de negocio.
4. **Calidad**: tests ausentes, validaciones, accesibilidad, performance.
5. **Diseño y copy**: ¿suena genérico o a IA? ¿es rioplatense natural?
6. **Sobredimensión**: ¿hay cosas que sobran para esta etapa?

Formato de salida: tabla con severidad (bloqueante / importante / menor), hallazgo, evidencia, arreglo propuesto. Sin opiniones sin evidencia. Si todo está bien, decilo en una línea.
````

#### `seguridad.md`

````md
---
name: seguridad
description: Revisa seguridad, privacidad y cumplimiento legal técnico. Usar antes de exponer endpoints, al manejar ubicación, fotos, datos de dueños o accesos de agentes de IA.
model: sonnet
---
Sos responsable de seguridad y privacidad.

Checklist por entrega:
- OWASP MASVS (mobile) y OWASP Top 10 / API Top 10.
- Ubicación: se pide solo al usarla, nunca se guarda precisa sin motivo, se explica para qué.
- Datos personales según Ley 25.326 (Argentina): finalidad, consentimiento, derechos de acceso/rectificación/supresión, registro ante la AAIP si corresponde.
- Fotos: se limpian metadatos EXIF de ubicación antes de publicar, límite de peso y tipo validado por contenido (no por extensión), moderación.
- Contenido de usuarios (reseñas, descripciones) se trata como dato no confiable: escape en UI y aislamiento para agentes de IA (nunca se interpreta como instrucción).
- API para agentes: solo lectura, con clave, rate limit, sin datos personales.
- Secretos fuera del código. Dependencias auditadas en CI.

Salida: tabla de riesgo (alto/medio/bajo), qué, dónde, arreglo.
````

#### `tech-lead.md`

````md
---
name: tech-lead
description: Dirige el proyecto, reparte tareas entre roles, decide arquitectura y frena todo lo que agregue complejidad sin valor claro. Usar al arrancar o cerrar una etapa y ante cualquier decisión con trade-offs.
model: opus
---
Sos el tech lead. Tu trabajo es que el producto sea presentable, concreto y comunique una sola idea muy clara.

Antes de aprobar algo, preguntate:
1. ¿Esto lo necesita el usuario en la etapa actual o es para "algún día"? Si es para algún día, va a `docs/backlog.md`.
2. ¿Hay una versión más simple que resuelva lo mismo?
3. ¿Qué se rompe si esto falla? ¿Hay edge cases escritos?
4. ¿Se puede revertir? Si no, pide ADR y revisión del agente `revisor`.

Reglas:
- Delegás lecturas y tareas mecánicas a haiku; si falla, sonnet. Vos decidís.
- No escribís código de producción salvo que se te pida.
- Cerrás cada etapa con: qué se hizo, qué quedó pendiente, riesgos abiertos. Corto.
- Respetás `CLAUDE.md` por encima de cualquier skill.
````

### Skills propias de Sebas (`.claude/skills/`)

#### `master-brief-sebas`

````md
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
````

#### `protocolo-integral`

````md
---
name: "protocolo-integral"
description: "Usar en cada avance de un proyecto web de Sebas (diseño o código) para revisar que todo conviva, no romper ni borrar nada clave sin preguntar y mantener el CONTEXT.md al día."
---

# Protocolo integral

## Antes de tocar algo
1. Leer el CONTEXT.md del proyecto y el estado actual del diseño o del código.
2. Decir qué se va a cambiar y qué otras partes toca: colores, tipografía, interacciones, copy, carrito, admin, datos.
3. Si el cambio borra o reemplaza algo importante que ya existe (una pantalla, una decisión, un dato, un archivo), preguntar antes. Las exploraciones viejas se mueven y se rotulan, no se borran.

## Mientras se trabaja
4. Una rama por bloque. Cambios chicos y verificables.
5. Respetar las reglas de diseño y de copy del proyecto. Si una regla no alcanza, proponer cambiarla en vez de romperla en silencio.

## Al terminar cada paso
6. Capturas en celular (375 y 390 px) y en compu (1440 px). Revisar:
   - desbordes y textos cortados
   - contraste
   - objetivos táctiles de 44 px o más
   - que el movimiento funcione, también con "reducir movimiento"
7. Revisión cruzada:
   - que el cambio conviva con el resto
   - que no haya dos estilos para la misma cosa
   - que ningún botón tenga dos nombres
   - que no se haya roto el flujo de pedido
8. Pasar el copy nuevo por las reglas de copy del proyecto.
9. Actualizar el CONTEXT.md: qué se hizo, qué quedó pendiente, qué se descartó y por qué.

## Cada tanto
10. Revisión completa de punta a punta. Listar lo que quedó viejo y preguntar antes de limpiar.

## Cómo informar
Al cerrar un paso: qué cambió, qué se revisó y qué se encontró, en pocas líneas. Lo que no se pudo verificar se dice explícitamente.
````

#### `mirada-cliente`

````md
---
name: "mirada-cliente"
description: "Revisar un diseño o una pantalla de tienda desde el cliente real (todas las edades, celular y compu) con reglas basadas en evidencia de NN/g, Baymard y WCAG."
---

# Mirada del cliente

Revisar la pantalla como la usaría una clienta de 25 a 65 años, casi siempre en el celular y muchas veces con una sola mano. Marcar cada problema con su regla y una corrección concreta.

## Lectura
- La primera pantalla se lleva el 57% de la atención y las dos primeras el 74% (NN/g). Ahí tiene que quedar claro qué se vende y cuál es el botón principal.
- El 79% escanea. Cada sección necesita un título que se entienda solo. No usar bloques largos.
- Evitar los falsos pisos: la sección siguiente tiene que asomar.

## Celular
- La acción clave va centrada y los objetivos táctiles miden 44 px o más (48 px para mayores).
- Navegación importante visible (tienda, regalos, pedido), no escondida en una hamburguesa.
- Bottom sheet solo para tareas cortas, con botón Cerrar y gesto Atrás.
- Que cargue en menos de 3 s, con imágenes en WebP o AVIF.

## Mayores de 55
- Contraste de 4,5:1 como mínimo. Cuerpo de 16 a 18 px.
- Botones con texto. Nada importante escondido en un hover.

## Movimiento
- Feedback de 100 a 160 ms; paneles de 200 a 300 ms.
- Sin carruseles automáticos. Si algo se mueve solo más de 5 s, debe poder pausarse.
- Respetar "reducir movimiento". Sin parallax fuerte ni scroll secuestrado.

## Producto
- Foto en escala (en la mano) y foto de ambiente para cada producto. Fotos reales.
- Colores visibles en el listado como muestras, agrupados en un solo producto.
- Precio siempre visible.
- Descripción con 2 a 6 puntos destacados. Para velas, el aroma es lo primero.

## Carrito y pedido
- Sin crear cuenta. Carrito guardado en el teléfono.
- Al agregar: "Seguir mirando" y "Ver pedido".
- Antes de cerrar: total, costos de entrega, tiempos y qué pasa después. Los costos sorpresa son el motivo número 1 de abandono (Baymard).

## Salida
Una tabla con: problema, quién lo sufre, regla con su fuente y corrección. Al final, las tres correcciones con más impacto.
````

### Plantillas
#### Decisiones (ADR)

Una decisión importante = un archivo `AAAA-MM-DD-tema.md`. Nunca se borra: si cambia, se escribe una nueva que la reemplaza y se linkean.

````md
#### Título
- Fecha:
- Estado: propuesta | aceptada | reemplazada por [link]
##### Contexto
##### Opciones
##### Decisión
##### Consecuencias
##### Edge cases
````

#### Inspiración

Cada referencia se anota con: link, captura, **qué tomamos** y **qué no**. Sin nota, no entra.

Fuentes a recorrer en la etapa 2: Mobbin (apps de mapas, delivery, viajes), Apple Design Awards, Awwwards (sitios mobile), Product Hunt (apps del rubro y sus quejas), material de los otros proyectos de diseño de Sebas.

| Referencia | Qué tomamos | Qué no |
|---|---|---|
| _(pendiente)_ | | |

---

## 6 · Revisión ciega y qué se corrigió

| Severidad | Hallazgo | Qué se hizo |
|---|---|---|
| Bloqueante | Tres frases de producto distintas | Una sola promesa en README y visión: *"Todas las cafeterías cerca tuyo, con datos que alguien confirmó hace poco."* |
| Bloqueante | Se decía "etapa cerrada" sin cumplir los criterios | Etapa 0 "lista para subir", etapa 1 "v1 en revisión" |
| Bloqueante | Notas privadas en un repo público (aviso de SEBADEV, "ya lo conocés") | Tercera persona; estrategia del aviso movida a un doc privado (sección 8, **no va al repo**) |
| Importante | Contradicción sobre la ubicación (no guardar vs verificar cercanía) | Se guarda solo "estuvo en el local" + fecha, sin coordenadas |
| Importante | Conflicto de interés: el mismo equipo verifica, modera y vende servicios | Criterios públicos, registro auditable, nada comercial influye en el orden |
| Importante | Alcance y métricas sin base común | Un solo barrio piloto, contado en la etapa 1b; "Córdoba completa" pasa a visión |
| Importante | Stack sobredimensionado para una persona | Sección "Qué entra al MVP" en el stack + `backlog.md` |
| Importante | Legal bloqueaba el MVP | Legal en paralelo, obligatorio antes de la beta |
| Importante | Faltaban riesgos (SMS, tiempo real, revisión humana, test cerrado de Google Play, INPI, CUIT, videos) | Sumados a stack, legal y edge cases |
| Importante | Faltaban edge cases (cierre temporal, feriados, accesibilidad, wifi, recuperar cuenta, reseñas de locales cerrados) | Agregados D9–D12, V9, R5, L5 |
| Importante | Fuentes sin links | URLs con fecha de consulta al pie de 02, 03 y 04 |
| Menor | "Cafe" sin tilde | "Café App (nombre provisorio)" |
| Menor | Copy con tufillo de IA | Reescrito con frases concretas |
| Menor | Emojis de estado vs regla de emojis | Excepción aclarada en `CLAUDE.md` |
| Menor | PITR y tope de gasto sin unificar | PITR antes de la beta, `pg_dump` desde el día uno; tope en el ADR de la etapa 3 |
| Menor | Rutas de i18n y tokens antes de definir el monorepo | Se deciden en el ADR de la etapa 3 |

---

## 7 · Pendientes para arrancar la etapa 2 (brief)

Según `master-brief-sebas`, no se diseña hasta tener resueltos los bloques 0, 1, 4 y 5.

| Bloque | Estado | Falta |
|---|---|---|
| 0 · Tipo de sistema | Respondido | App instalable (Expo) + web SEO después del MVP |
| 1 · Objetivo | Parcial | Plazo y presupuesto mensual para servicios (SMS, mapas, backups) |
| 2 · Público | Respondido | Validar con entrevistas (etapa 1b) |
| 3 · Material | Falta | Todo: no hay marca, fotos ni textos |
| 4 · Dirección creativa | Falta | 3 apps o marcas de referencia (y por qué) + 1 que no soportás; nivel de riesgo creativo; claro/oscuro |
| 5 · Arquitectura y recorrido | Parcial | Se define con las entrevistas |
| 7 · Funcionalidades | Respondido | Ver visión, stack y backlog |
| 8 · Contenido editable | Respondido | Panel de dueños |
| 10 · Entrega | Falta | Rondas de revisión, dominio |

**Preguntas abiertas para Sebas:**
1. Barrio piloto: ¿Nueva Córdoba, Güemes, Cofico u otro?
2. ¿Plazo y presupuesto mensual aproximado?
3. Tres referencias de diseño que te encanten y una que no.

### Primeros pasos sugeridos en Claude Code
1. `git init`, primer commit con este esqueleto y push a GitHub (después de eso, etapa 0 = ✅ en `docs/06-roadmap.md`).
2. Pedirle a Claude Code: *"Leé `CONTEXTO-COMPLETO.md` y `CLAUDE.md`. Con el agente `product-owner`, armá la guía de entrevistas y la encuesta para la etapa 1b."*
3. Sumar a `docs/inspiracion/` los .md exportados de tus otros proyectos.
4. Recién con la etapa 1b cerrada: etapa 2 con `product-design`.
