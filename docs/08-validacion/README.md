# 08 · Validación (etapa 1b)

> Estado: **v1 (3 dic 2026)**. Instrumentos listos, todavía sin una sola respuesta. La encuesta sale mañana 4 dic en Docta Builders.

## Para qué existe esto
El criterio de cierre de la etapa 1b dice: *diferenciales confirmados o descartados con evidencia* (`06-roadmap.md`). Estos instrumentos no están para confirmar lo que ya creemos. Están armados para que una hipótesis pueda perder: cada una tiene un umbral para darla por confirmada y otro para darla por descartada, escritos **antes** de ver los resultados.

Reglas de lectura (valen para todo lo de esta carpeta):
- **Cuenta lo que la persona hizo, no lo que dice que haría.** Una situación real es una que la persona puede ubicar: cuándo fue (últimos 3 meses, 12 para accesibilidad), dónde y qué hizo. "Me parece que estaría bueno", "yo lo usaría" y los elogios no suman a ningún umbral.
- **Si no se llega al mínimo de casos, el veredicto es "sin evidencia".** No se rellena con intuición.
- **Si un dato contradice una hipótesis, se anota igual y con el mismo detalle** (tabla de evidencia en la guía de usuarios).
- **Resultados crudos, nombres, contactos y grabaciones van al repo privado** (`Cafe-para-todos-PRIVADO/etapa-1b/`). Acá solo entran instrumentos y síntesis anonimizada con códigos (P01, P02… para usuarios; DU01, DU02 para dueños, que no hay que confundir con los edge cases D1–D12).

## Archivos
| Archivo | Qué es |
|---|---|
| [`guia-entrevistas-usuarios.md`](guia-entrevistas-usuarios.md) | Guía de 30–40 min para las 8 entrevistas a usuarios |
| [`guia-entrevistas-duenos.md`](guia-entrevistas-duenos.md) | Guía para las 2 entrevistas a dueños de cafetería |
| [`encuesta-docta-builders.md`](encuesta-docta-builders.md) | Encuesta de 8 preguntas en Google Forms, armada por script, con resumen automático |

## Hipótesis
Salen de `01-vision.md` (diferenciales) y `03-competencia.md` (diferenciales candidatos). H7 reúne las preguntas que `02-research-usuarios.md` marca "sin fuentes".

| # | Hipótesis | De dónde sale |
|---|---|---|
| H1 | Todos los tipos de café (especialidad, bar notable, tradicional, al paso) le importan a la gente, no solo la especialidad | `01` pilar 1, `03` hueco grande |
| H2 | La frescura y la fuente del dato ("confirmado hace X días") cambian la decisión | `01` pilar 2, `03` diferencial 2 |
| H3 | "Apto para trabajar" (enchufes, wifi real, ruido, cuánto te podés quedar) es el filtro más valioso para remotos y estudiantes | `02` lo que más se repite, `03` diferencial 3 |
| H4 | La accesibilidad física verificada es un dolor real | `02` (SF Chronicle), `07` D11 |
| H5 | Los dueños quieren aparecer gratis y aceptarían verificarse (SMS, CUIT, video de fachada en el local) | `04` niveles 1–3, `03` modelo claro para cafés chicos |
| H6 | Funciona con mala señal, y la velocidad importa | `01` "lo que lo sostiene", `03` diferencial 5 |
| H7 | Exploratoria: qué les pasa a personas mayores, a quienes necesitan opciones sin TACC o leche vegetal y a las familias (sin fuente hoy) | `02` última fila |
| H8 | Encontrar un lugar que cierre para un plan de último momento (juntada, reunión, cita) cuesta | Pedido de Sebas, 3 dic 2026 |
| Barrio | Cuál es el barrio piloto (Nueva Córdoba, Güemes, Cofico u otro) | `06` etapa 1b |

## Qué instrumento cubre cada una
Los números son los de las preguntas en cada documento (N = núcleo, R = repregunta o bloque de perfil, C = prueba de concepto, E = encuesta).

| Hipótesis | Entrevistas a usuarios | Entrevistas a dueños | Encuesta |
|---|---|---|---|
| H1 tipos | N1, N2, N5, bloque fanático (F4–F5), C2 | A1, A2 | E4, E3 |
| H2 frescura y fuente | N6, N3, C3, C4 | B3, B4, B5 | E2, E7, E8 |
| H3 apto para trabajar | N7, bloque remoto (T1–T8), C5 (ranking) | B5 | E3, E7 |
| H4 accesibilidad | Bloque discapacidad (A1–A8), bloque mayores (M4–M5), C5 | B5 (qué saben de su propio local) | E7 (apenas, ver sesgo) |
| H5 dueños | no aplica | Toda la guía; núcleo en bloque D (D1–D8) | no aplica |
| H6 mala señal | N8, bloque mayores (M6), C6 | B6 | E2, E7 |
| H7 exploratoria | N1 (¿con quién ibas?), N5, M1–M8, C5 | no aplica | E7 (sin TACC y leche vegetal) |
| H8 último momento | N1 y N2 si la última vez fue un plan con otra persona | no aplica | E6 |
| Barrio | N2 y pregunta de cierre (Z1) | A1 (dónde está su local) | E9 |

## Criterios para dar cada hipótesis por resuelta
Base: 8 entrevistas a usuarios (3 remotos o estudiantes, 2 fanáticos, 2 mayores, 1 persona con discapacidad), 2 a dueños y la encuesta. Mínimo para leer la encuesta: **30 respuestas válidas**. Con menos, la encuesta no suma a ningún veredicto.

Una "situación real" se cuenta una vez por persona. El veredicto lo define quien sintetiza con las notas ya codificadas, no quien entrevistó (ver "Cómo se sintetiza" en la guía de usuarios).

| # | Confirmada si | Descartada si | En cualquier otro caso |
|---|---|---|---|
| H1 | ≥ 5 de 8 contaron una situación real de los últimos 3 meses en que eligieron o fueron a un lugar que **no** es de especialidad (bar, tradicional, al paso) **y** en la encuesta E4 ("cuál es más tu lugar") tradicional, al paso, barcito o "depende" suman ≥ 40 % | ≤ 2 de 8 y en la encuesta suman < 20 % | Sin evidencia: se reformulan los tipos o se suman entrevistas |
| H2 | ≥ 5 de 8 contaron una situación real en que un dato desactualizado (cerrado, horario, lugar cambiado) les hizo perder tiempo o cambiar el plan, **y** ≥ 3 de 8 hacen hoy algo para comprobar si el dato está al día (miran la fecha de las reseñas, llaman, preguntan, miran fotos recientes) **y** en E7 ≥ 40 % marcó cerrado, horario distinto o lugar distinto a lo publicado | ≤ 2 de 8 contaron una situación real **y** en E7 < 20 % | Sin evidencia |
| H3 | ≥ 3 de 3 remotos o estudiantes contaron una vez real en que se fueron, cambiaron de lugar o se incomodaron por enchufes, wifi, ruido o tiempo permitido, **y** en el ranking C5 el grupo "apto para trabajar" queda entre los 3 primeros para ≥ 2 de 3, **y** en E7, entre quienes en E3 eligieron "trabajar o estudiar" (n ≥ 15), ≥ 50 % marcó alguna opción de trabajo | ≤ 1 de 3 contó una situación real, **o** en E7 entre quienes trabajan en cafés < 25 % marcó alguna | Sin evidencia |
| H4 | La persona con discapacidad contó una situación real de los últimos 12 meses (llamó antes, no pudo entrar o usar el baño, se fue) **y** ≥ 1 de 2 mayores contó otra equivalente (escalón, baño, mesas, ruido, letra chica) | Ninguna de las 3 personas contó una situación real, **y** el relevamiento de 20 cafés muestra que casi ningún local tiene barreras (ese dato viene de otra tarea de la 1b) | Sin evidencia. Con una sola persona con discapacidad **nunca** se generaliza: el máximo es "señal a favor" y se suma una segunda entrevista antes de la etapa 5 |
| H5 | Los 2 dueños aceptan los pasos del nivel 2 (cuenta, código al teléfono del local, CUIT) **y** al menos 1 acepta el nivel 3 (video de fachada en el local en horario) sin pedir algo a cambio, **y** ninguno lo describe como algo que abandonaría | Los 2 abandonan o rechazan el nivel 2, **o** los 2 rechazan el nivel 3 | Sin evidencia. **Con n = 2 el máximo es "señal a favor" o "señal en contra"**: para confirmar hacen falta 5 dueños (el mismo número que pide la etapa 6) |
| H6 | ≥ 4 de 8 contaron una situación real del último mes en que la señal o la lentitud del celular les impidió ver información de un lugar, **y** en E7 ≥ 20 % marcó "no cargaba" | ≤ 1 de 8 **y** E7 < 10 % | Sin evidencia. Ojo: el público de Docta tiene buen plan de datos, la encuesta tiende a subestimar este problema; en H6 pesan más las entrevistas |
| H7 | Cada tema (mayores, sin TACC, leche vegetal, familias) pasa a "hipótesis con evidencia" si aparece **sin que se lo preguntemos** en ≥ 2 entrevistas distintas con una situación real | No se descarta nada: si no aparece, queda "sin evidencia" | Sin evidencia |
| H8 | En E6, entre quienes tuvieron que buscar a último momento (n ≥ 20), ≥ 40 % dijo que le costó o terminó en un lugar que no lo convencía, **y** ≥ 2 de 8 lo cuentan en una entrevista sin que se lo preguntemos | En E6 < 20 % | Sin evidencia |
| Barrio | No hay umbral de confirmación: se junta la cantidad de menciones en N2, Z1, A1 y E9 y se cruza con cuántas cafeterías tiene cada barrio (relevamiento de la 1b). La decisión es del tech lead con esa tabla | — | — |

**Cómo se anota el veredicto en la tabla final:** ✅ confirmada, 🟨 sin evidencia o señal parcial, y "Descartada" en texto. Cada fila cita los códigos que la sostienen (P03, P05…) y la cantidad exacta, nunca "varios".

## Sesgos conocidos (leer antes de usar los números)
- **La encuesta es de público tech**: gente joven o de mediana edad, con laptop, buen plan de datos, que trabaja o estudia en cafés más que el promedio. No representa a mayores, a personas con discapacidad, a dueños ni a turistas. Por eso H3 sale inflada y H4 y H6 salen subestimadas. Regla de lectura: **la encuesta puede refutar o acompañar, pero no alcanza para confirmar H1, H4, H5 ni H6.** Si ni siquiera el público que más trabaja en cafés tiene el problema (H3), eso sí pesa en contra.
- **Las 8 entrevistas no son una muestra**: sirven para ver si el dolor existe y cómo se cuenta, no para estimar qué porcentaje de cordobeses lo tiene.
- **Reclutar solo por Docta o por conocidos sesga todo.** La guía exige que al menos 3 de las 8 personas vengan de fuera del mundo tech (detalle en el repo privado).
- **Una persona con discapacidad y dos mayores es muy poco.** El método se adapta (ver guía), pero el resultado es una señal, no una cifra.

## Cronograma corto
| Fecha | Qué |
|---|---|
| Jue 3 dic | Instrumentos listos. Probar la encuesta en un celular propio con mala señal |
| Vie 4 dic | Docta Builders: se comparte el QR. La encuesta queda abierta hasta el vie 11 dic |
| Vie 4 – dom 6 dic | Pilotear la guía con 1 persona conocida (P00, no cuenta para ningún umbral) y corregir |
| Lun 7 – vie 18 dic | 10 entrevistas, máximo 2 por día. Notas dentro de las 2 horas de terminada cada una |
| Sáb 19 – mié 23 dic | Síntesis: tabla de evidencia por hipótesis, lectura en paralelo por una segunda persona o por el `revisor` |
| Jue 24 dic | Veredictos H1–H8 en este README y propuesta de barrio piloto al tech lead |

En paralelo (no cubierto por estos instrumentos): elegir y contar el barrio piloto y relevar 20 cafés (ver `02-research-usuarios.md`). Enero es mes de vacaciones y cierres temporales (edge case D9): si las entrevistas se atrasan, quedan para febrero y la etapa 1b no se cierra antes.

## Decisiones abiertas
- Quién es el **responsable de la base** que figura en el texto de consentimiento (hoy dice `[responsable del proyecto]`). Depende de `L3` en `07-edge-cases.md`.
- Si se invita un café a quien participa (se propone sí, el mismo monto para todos, en el lugar que elija la persona) y con qué presupuesto.
- Si hacen falta 3 dueños más para poder confirmar H5.
- Una segunda entrevista con una persona con discapacidad (otro tipo de discapacidad que la primera).

## Fuentes y qué se pudo consultar
Consultadas el 3 dic 2026. Se cita el link y qué parte se leyó realmente.

| Fuente | Qué se usó | Estado |
|---|---|---|
| [NN/g, User Interviews 101](https://www.nngroup.com/articles/user-interviews/) | Preguntas abiertas, "la última vez que…", neutralidad, probes, piloto de la guía | Leída (vía resumen automático de la página) |
| [NN/g, Survey Best Practices](https://www.nngroup.com/articles/survey-best-practices/) | Preguntar solo lo esencial, sin predicciones, sin doble carga, opciones exhaustivas y excluyentes, preguntas opcionales | Leída (vía resumen automático) |
| [NN/g, Mobile accessibility research](https://www.nngroup.com/articles/mobile-accessibility-research/) | Sesiones con lector de pantalla: presencial si se puede, el audio por videollamada se distorsiona, sumar tiempo extra | Solo resultados de búsqueda, no la página completa |
| [Section508.gov, Usability testing with people with disabilities](https://www.section508.gov/test/usability-testing-with-people-with-disabilities/) | No hablar encima del lector de pantalla, preguntar qué tecnología de asistencia usa | Solo resultados de búsqueda |
| [Teresa Torres, Story-Based Customer Interviews](https://www.producttalk.org/story-based-customer-interviews/) y [glosario](https://www.producttalk.org/glossary-discovery-story-based-interviews/) | Entrevistas de historias: la última vez, cavar para sacar la historia completa | Solo resultados de búsqueda; la página principal no se pudo abrir (404 en el link directo) |
| Rob Fitzpatrick, [The Mom Test](https://www.momtestbook.com/) | Tres reglas: hablar de su vida y no de tu idea, preguntar por el pasado concreto, escuchar más de lo que hablás; elogios y generalidades no son datos | El libro no está online; la página oficial es solo de venta. Se usó [un resumen secundario](https://sachinrekhi.com/the-mom-test-rob-fitzpatrick) más lo que sabemos del libro. **Marcado: sin leer la fuente primaria** |
| Bob Moesta, [switch interview / timeline](https://jobstobedone.org/switch-interview/) | Reconstruir hacia atrás el momento de la decisión: primer pensamiento, búsqueda pasiva, búsqueda activa, decisión | Solo resultados de búsqueda; adaptado a algo mucho más chico que una compra grande. **Marcado: adaptación libre** |
| Erika Hall, [Interviewing Humans (A List Apart)](https://alistapart.com/article/interviewing-humans) y *Just Enough Research* | Escribir las preguntas antes, escuchar más que hablar, separar lo que dijo, lo que hizo y lo que interpretás | Solo resultados de búsqueda; la separación dicho/hecho/interpretación viene de un resumen de segunda mano. **Marcado** |
| Ley 25.326 de datos personales | Finalidad, consentimiento informado, derecho de acceso y supresión, datos sensibles (la discapacidad es dato de salud) | **Conocimiento previo, no consultada en esta ronda.** El texto de consentimiento es orientativo y lo revisa un abogado (ver `04-negocio-verificacion-legal.md`, sección 6) |
