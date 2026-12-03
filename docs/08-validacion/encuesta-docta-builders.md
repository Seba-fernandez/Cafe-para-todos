# Encuesta Docta Builders

> Estado: **v1 (3 dic 2026)**, lista para pegar. Se comparte por QR en Docta Builders el **vie 4 dic 2026** y queda abierta hasta el vie 11 dic. Hipótesis y umbrales: [`README.md`](README.md).

## Antes de pegarla: el sesgo de esta muestra
Docta Builders es una comunidad de gente que construye cosas con tecnología en Córdoba. Quien conteste va a ser, en su mayoría: joven o de mediana edad, con laptop, con buen plan de datos, que trabaja o estudia afuera de la oficina más que el promedio. **No representa a personas mayores, a personas con discapacidad, a dueños de cafeterías ni a turistas.** Por eso las preguntas están hechas así:
- Todas preguntan por **algo que pasó** (la última vez, los últimos 3 meses), no por lo que "usarían" o "les gustaría". NN/g lo recomienda para encuestas: las personas no predicen bien y recuerdan mejor un hecho reciente.
- La mayoría de los problemas de la pregunta 4 son de gente que **va acompañada** ("fui con alguien a quien le costó entrar"), para poder captar algo de accesibilidad y alimentación aunque quien contesta no tenga el problema.
- **H3 (apto para trabajar) va a salir inflada** y H4 y H6 subestimadas. La regla está en el README: la encuesta puede refutar o acompañar, no confirma H1, H4, H5 ni H6.
- Sirve bien para **dos cosas**: ver qué tipos de lugar eligen en la práctica (H1) y cuánto les pasa lo del dato desactualizado (H2).

## Cómo se carga
- **Herramienta**: Tally (mejor en celular y permite campos ocultos) o Google Forms. Las dos aguantan la lectura de pantalla.
- **Configuración**:
  - **No pedir mail ni iniciar sesión.** Respuestas anónimas.
  - Pregunta 1 obligatoria (sin ella no se puede cruzar). El resto, opcional.
  - **Mezclar el orden de las opciones** de las preguntas 1, 2, 3 y 4, **dejando fijas** "Otro", "No tomo café afuera", "Ninguna de estas me pasó" y "No tengo zona fija" al final.
  - Una pregunta por pantalla si la herramienta lo permite (en celular se completa más rápido y mejor).
  - Sin imágenes, para que cargue aun con el wifi del evento.
- **Origen**: poner en el link `?src=docta` (Tally: campo oculto "src"). Si después se comparte en otro lado, cambia el valor y las respuestas no se mezclan.
- **QR**: se genera del link corto de la encuesta, **se prueba en dos celulares distintos** (uno Android, uno iPhone) antes del evento, con el wifi apagado y con datos.
- **Texto debajo del QR (para el cartel o la pantalla)**: "Cinco preguntas sobre cómo elegís un café. Menos de 2 minutos. Anónimo."
- **Duración estimada**: 90 a 120 segundos. Probarla con 3 personas distintas antes de salir; si alguien tarda más de 3 minutos, se recorta.

## Texto de introducción
> **Cinco preguntas sobre cómo elegís dónde tomar un café en Córdoba.**
> Tarda menos de 2 minutos. Es anónima: no pedimos nombre ni mail. Nos sirve para decidir cómo armar una app para encontrar cafeterías. Contestá pensando en lo que hiciste, no en lo que harías.

## Preguntas

### Pregunta 1 (obligatoria) · Tipo de lugar
**Pensá en la última vez que tomaste un café afuera de tu casa. ¿Qué tipo de lugar era?**
Tipo: elegir una sola opción (radio).

- Café de especialidad (granos, tueste y métodos cuidados)
- Bar o café de los de toda la vida (tradicional)
- Café al paso (barra, kiosco, estación, para llevar)
- Cafetería de cadena
- Lugar para trabajar o cowork con café
- Otro: ____ (texto corto)
- No tomo café afuera de casa

*Mide H1. Se analiza como: % de especialidad / % de los demás tipos (bar + tradicional + al paso + cadena) / % de "otro".*

### Pregunta 2 · A qué fuiste
**Esa vez, ¿a qué fuiste?**
Tipo: elegir una sola opción (radio).

- A trabajar o estudiar
- A encontrarme con alguien
- Estaba de paso y necesitaba un café
- Por el café en sí
- A pasear o conocer (turismo)
- Otro: ____ (texto corto)

*Mide H1 y H3 (permite ver qué tipo de lugar se usa para qué) y define el grupo que responde las opciones de trabajo en la 4.*

### Pregunta 3 · Cómo lo elegiste
**Esa vez, ¿cómo elegiste el lugar? Marcá todo lo que hiciste.**
Tipo: elegir varias (checkbox).

- Ya lo conocía o voy siempre
- Pasé por la puerta o me quedaba cerca
- Lo busqué en Google Maps
- Lo vi en Instagram, TikTok u otra red
- Me lo recomendó alguien
- Usé una app de cafés
- Otro: ____ (texto corto)

*Mide H2 y H6 de refilón: cuánto del descubrimiento pasa por datos de internet (que pueden estar mal) y cuánto es costumbre o boca a boca. Contexto de competencia (Maps, Instagram, apps).*

### Pregunta 4 · Qué te pasó
**En los últimos 3 meses, ¿cuáles de estas cosas te pasaron al buscar o ir a un café? Marcá todas las que te pasaron.**
Tipo: elegir varias (checkbox).

- Llegué y estaba cerrado
- El horario real no era el que decía internet
- El lugar no era como lo mostraban las fotos o la información
- Me fui o me incomodé porque no había enchufes, el wifi andaba mal o había mucho ruido
- Me hicieron sentir que me quedaba demasiado tiempo
- No me cargaba el mapa o la información por mala señal
- Fui con alguien a quien le costó entrar o usar el baño (escalón, puerta angosta, etc.)
- Fui con alguien que necesitaba una opción sin TACC o leche vegetal y no sabíamos si había
- Otro: ____ (texto corto)
- Ninguna de estas me pasó *(exclusiva: al marcarla se desmarcan las demás)*

*Es la pregunta más importante. Mide H2 (cerrado, horario, no era como decía), H3 (enchufes/wifi/ruido y tiempo), H4 (acceso), H6 (mala señal) y H7 (sin TACC y leche vegetal). Cada opción es un hecho, no una opinión. Las opciones están separadas para no mezclar dos ideas en una.*

### Pregunta 5 · Zona
**¿En qué zona de Córdoba tomás café más seguido?**
Tipo: elegir una sola opción (radio).

- Nueva Córdoba
- Güemes
- Cofico
- Centro
- Otro barrio de Córdoba capital: ____ (texto corto)
- Gran Córdoba o interior de la provincia
- No tengo zona fija
- No vivo en Córdoba

*Aporta al barrio piloto. Cuenta cuántas veces se menciona cada zona. Los límites entre barrios son confusos (Centro y Nueva Córdoba se tocan): no se interpreta como medición exacta, solo como señal de dónde se mueve este grupo.*

## Pregunta opcional de contacto (aparte, con consentimiento)
**Va en un segundo formulario, al que se llega con un link al final de la encuesta ("Si querés contarnos más en una charla de 30 minutos, dejá tu contacto acá"). No en el mismo formulario**, para que las respuestas de arriba sigan siendo anónimas y nunca queden pegadas a un contacto.

> **¿Querés que te escribamos para una charla de 30 minutos sobre cómo elegís un café?**
> Dejá un mail o un WhatsApp. Lo usamos solo para escribirte por esto, no lo compartimos y lo borramos cuando termine esta etapa (diciembre 2026) salvo que nos pidas que sigamos en contacto. Si preferís que lo borremos antes, escribinos a [medio de contacto]. Responsable de los datos: [responsable del proyecto: a completar].
> Nombre (como quieras que te llamemos): ____
> Mail o WhatsApp: ____
> [ ] Acepto que me contacten para una charla sobre esto *(casilla obligatoria para enviar)*

Estas respuestas van al repo privado y a nadie más. Nunca se cruzan con la encuesta anónima. Ojo con el sesgo: quien deja el contacto es quien tiene más ganas de hablar y más tiempo, y es del mismo mundo tech. Para las entrevistas se usan **como máximo 2 de las 8** (ver README), el resto se recluta por afuera.

## Orden pensado
1. **Tipo de lugar (P1)**: algo fácil y concreto que cualquiera puede contestar en 5 segundos. Sirve de ancla para lo demás.
2. **A qué fuiste (P2)**: sigue la misma historia, sin cambio de tema.
3. **Cómo lo elegiste (P3)**: todavía sobre esa última vez.
4. **Qué te pasó en 3 meses (P4)**: la más cargada y la que más cuesta. Va cuando la persona ya está metida, y antes de que se canse.
5. **Zona (P5)**: la más liviana al final. Si se cansa en la 5, no se pierde nada importante.

No se pregunta edad, ocupación ni género: NN/g pide preguntar solo lo esencial y no pedir lo que no vamos a usar. Si hace falta saber si es público tech, ya se sabe por el canal (`src=docta`).

## Qué hipótesis mide cada una
| Pregunta | H1 | H2 | H3 | H4 | H6 | H7 | Barrio |
|---|---|---|---|---|---|---|---|
| P1 Tipo de lugar | sí | | | | | | |
| P2 A qué fuiste | sí | | sí | | | | |
| P3 Cómo elegiste | | sí | | | sí (lateral) | | |
| P4 Qué te pasó | | sí | sí | sí | sí | sí | |
| P5 Zona | | | | | | | sí |

## Cómo se analiza
Mínimo para leer algo: **30 respuestas válidas** (válida = P1 contestada y no es "No tomo café afuera"). Con menos, se informa la cantidad y se deja en "sin evidencia". Con 100 o más se puede cruzar con confianza; con 30 a 60, solo se miran las proporciones gruesas y no se hacen cruces finos.

1. **Limpiar**: sacar duplicados evidentes (misma hora, mismas respuestas), respuestas vacías y las de "No tomo café afuera" del denominador. Anotar cuántas se sacaron.
2. **H1**: porcentaje de P1 en "especialidad" y en el resto (bar, tradicional, al paso, cadena). Umbral del README: los no-especialidad ≥ 40 % acompaña la hipótesis; < 20 % la contradice. "Cadena" y "lugar para trabajar" se muestran por separado porque no son lo que la hipótesis llama "tipos de café".
3. **H2**: porcentaje que marcó al menos una de las tres primeras opciones de P4 (cerrado, horario distinto, no era como decía). ≥ 40 % acompaña, < 20 % contradice.
4. **H3**: entre quienes eligieron "A trabajar o estudiar" en P2 (n ≥ 15 para leerlo), porcentaje que marcó alguna de las dos opciones de trabajo en P4. ≥ 50 % acompaña, < 25 % contradice. **Comparar siempre contra las otras opciones de P4**: la hipótesis es que es el problema más frecuente de los remotos, no solo que existe.
5. **H4 y H7**: se informa el porcentaje que marcó "alguien a quien le costó entrar" y "sin TACC o leche vegetal". Un 5 % en este público no descarta nada (la muestra casi no tiene a quienes lo viven); un 20 % sí es una señal fuerte. Se cruza con las entrevistas.
6. **H6**: porcentaje que marcó "no me cargaba". ≥ 20 % acompaña. Menos no contradice (público con buen plan), se mira junto con las entrevistas.
7. **P3**: ranking de formas de elegir. Si Google Maps e Instagram son lo más frecuente, el dato desactualizado pesa; si domina "ya lo conocía", el hueco es menor.
8. **Barrio**: tabla de P5 en orden. Se pasa al tech lead cruzada con la cantidad de cafeterías de cada barrio (relevamiento en terreno).
9. **Texto libre ("Otro")**: se leen todos, se agrupan y se anotan como temas nuevos. Si algo aparece 3 veces o más, pasa a hipótesis para las entrevistas.
10. **Qué NO se hace**: promedios de nada, porcentajes por cada subgrupo con menos de 15 personas, ni comparar con otras ciudades.

Cuando termina, se exporta el CSV y se guarda en `Cafe-para-todos-PRIVADO/etapa-1b/notas-crudas/` (ver su README). Al público va solo el resumen con porcentajes y cantidades.

## Fuentes y límites
- [NN/g, Survey Best Practices](https://www.nngroup.com/articles/survey-best-practices/): preguntar solo lo esencial, lenguaje natural y neutral, no pedir predicciones sino hechos recientes, evitar preguntas con dos ideas, opciones exhaustivas y excluyentes, opciones de salida separadas, hacer opcionales la mayoría de las preguntas. Leída.
- Rob Fitzpatrick, [The Mom Test](https://www.momtestbook.com/): preguntar por el pasado concreto y no por el futuro. No se pudo leer el libro; resumen secundario en el README.
- **No exhaustivo**: la lista de barrios de P5 no cubre toda la ciudad (queda "Otro"), y las categorías de P1 no son un estándar: son las del doc `03-competencia.md`. Si más del 15 % marca "Otro" en P1 o P5, se revisa la lista antes de la próxima ronda.
- Texto de consentimiento orientativo, pendiente de abogado (ver README).
