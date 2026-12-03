# Encuesta Docta Builders

> Estado: **v2 (3 dic 2026)**. Reemplaza a la v1 (motivo en [`../decisiones/2026-12-03-encuesta-v2.md`](../decisiones/2026-12-03-encuesta-v2.md)). Se comparte por QR en Docta Builders el **vie 4 dic 2026** y queda abierta hasta el vie 11 dic. Hipótesis y umbrales en el [`README.md`](README.md).

## Para qué sirve
Es la parte rápida de la validación. En 2 minutos, mucha gente cuenta qué hizo la última vez que fue a tomar un café y qué le salió mal. Con eso vemos si los problemas que suponemos aparecen de verdad, y qué es lo que más quieren saber antes de ir. Las entrevistas después profundizan.

## Cómo está pensada
- **Anónima.** No pide nombre, mail ni cuenta de Google. Quien quiera dejar su contacto para una charla lo hace en un formulario aparte, al que se llega desde el mensaje final. Así nunca se puede unir una respuesta con una persona.
- **Sin escribir.** Todas las preguntas se responden tocando opciones, y la zona se elige de una lista. No hay errores de tipeo y todo se puede contar. La única pregunta abierta es la última y es opcional.
- **Hechos antes que opiniones.** Las preguntas 2 a 5 preguntan qué pasó. La 6 es la única de opinión ("qué te sirve saber") y está limitada a 3 opciones para que se vea qué pesa más, no que todo importa.
- **Opciones en primera persona.** Están escritas como lo diría quien contesta ("Llegué y estaba cerrado", "Es mi lugar de siempre"), así se reconoce en una sola lectura.
- **Corta.** Cuatro pantallas cortas en el celular. Quien casi nunca toma café afuera salta directo al final.

## Las preguntas

**Intro (la ve al abrir):**
> Hola, soy Seba. Estoy armando una app para encontrar cafeterías en Córdoba y quiero que salga de lo que le pasa de verdad a la gente, no de lo que yo me imagino.
> Son 8 preguntas cortas y tardás menos de 2 minutos. No te pido nombre ni mail.
> Contestá pensando en lo que hiciste, no en lo que harías.

**Pantalla 1**

**E1 · ¿Cada cuánto tomás un café afuera de tu casa?** (una opción)
Casi todos los días · Una o dos veces por semana · Un par de veces al mes · Casi nunca *(salta al final)*

**Pantalla 2 · La última vez** *("Pensá en la última vez que fuiste a tomar un café a algún lado.")*

**E2 · ¿A qué tipo de lugar fuiste?** (una opción)
De especialidad (de esos que te cuentan de dónde es el grano) · Un bar o café de los de siempre · Uno al paso para tomar rápido o llevar · Una cadena tipo Havanna o Café Martínez · Un lugar para trabajar o un cowork · Otro tipo de lugar

**E3 · ¿A qué fuiste?** (una opción)
A trabajar o estudiar con la compu · A juntarme con alguien · Estaba de paso y necesitaba un café · Fui por el café en sí · A pasear o conocer un lugar · Por otra cosa

**E4 · ¿Cómo lo elegiste?** (varias)
Es mi lugar de siempre · Me quedaba cerca o lo vi pasando · Lo busqué en Google Maps · Lo vi en Instagram o TikTok · Me lo recomendó alguien · Lo encontré en una app de cafés

**Pantalla 3 · Los últimos meses**

**E5 · En los últimos 3 meses, ¿te pasó alguna de estas cosas al buscar o ir a un café?** (varias)
Llegué y estaba cerrado · El horario de internet no era el real · No se parecía a lo que mostraban las fotos · Quería trabajar y no había enchufe o el wifi andaba mal · Había demasiado ruido para trabajar o charlar · Me hicieron sentir que me estaba quedando mucho · No me cargaba el mapa por mala señal · Fui con alguien a quien le costó entrar o usar el baño · Fui con alguien que no come TACC o no toma leche de vaca y no había opción · No me pasó ninguna

**E6 · Antes de ir a un café, ¿qué es lo que más te sirve saber?** (hasta 3)
Si está abierto ahora · Qué tan cerca me queda · Qué tan bueno es el café · Si hay enchufes y buen wifi · Si es tranquilo o ruidoso · Si hay lugar o está lleno · Si me puedo quedar varias horas · Cuánto sale más o menos · Si tiene opciones sin TACC o leches vegetales · Si es accesible (sin escalones y con baño adaptado) · Si aceptan mascotas

**Pantalla 4 · Para terminar**

**E7 · ¿En qué zona de Córdoba tomás café más seguido?** (lista desplegable)
Alberdi · Alta Córdoba · Argüello · Centro · Cerro de las Rosas · Cofico · General Paz · Güemes · Jardín · Nueva Córdoba · Observatorio · San Vicente · Urca · Villa Belgrano · Otro barrio de Córdoba capital · Afuera de la capital (Gran Córdoba o alrededores) · No tengo una zona fija · No vivo en Córdoba

**E8 · ¿Te pasó algo con un café que no esté acá? Contalo como te salga.** (texto libre, opcional)

**Mensaje final:**
> Gracias, me ayudaste un montón.
> Si te copa charlar media hora sobre esto, dejame tu contacto acá. Es otro formulario, así lo que contestaste recién sigue siendo anónimo: *(link)*

## Qué mide cada pregunta
| Pregunta | Para qué sirve |
|---|---|
| E1 | Separa a quien toma café seguido (su respuesta pesa más) de quien casi nunca |
| E2 | H1: cuánto se elige un lugar que no es de especialidad |
| E3 | H1 y H3: para qué se usa cada tipo de lugar; marca a quienes fueron a trabajar |
| E4 | H2: cuánto de la elección pasa por datos de internet que pueden estar mal |
| E5 | H2, H3, H4, H6 y H7: la pregunta central, todo en hechos |
| E6 | Qué filtro conviene mostrar primero en la app. Contrasta H2 (abierto ahora) con H3 (enchufes) |
| E7 | Elegir el barrio piloto |
| E8 | Problemas que no se nos ocurrieron |

## Dónde llegan las respuestas
Todo lo arma un script de Google Apps Script que se corre una sola vez (está en el repo privado, `etapa-1b/encuesta/`). Crea una carpeta en Drive con:
1. **La encuesta** en Google Forms, con el link corto para el QR.
2. **Una planilla de respuestas** con tres pestañas:
   - **Respuestas:** una fila por persona, tal cual la carga Forms.
   - **Resumen:** se actualiza sola. Muestra cuántas respuestas hay, el porcentaje de cada opción, un ranking de lo que más quieren saber, un ranking de zonas y una línea por hipótesis con su lectura automática ("Faltan respuestas", "Acompaña", "Mixto", "Contradice"), según los umbrales del README.
   - **Revisar:** respuestas contradictorias (por ejemplo, "No me pasó ninguna" junto con otra opción). No se borran: se miran a mano.
3. **El formulario de contacto** y **su planilla aparte**, con los datos personales separados de las respuestas.

Además, la pestaña "Respuestas" del propio Forms muestra gráficos de cada pregunta sin hacer nada.

## Antes del evento
1. Correr el script y abrir el link de la encuesta en el celular.
2. Contestarla 2 o 3 veces con respuestas distintas y ver que aparezcan en el Resumen.
3. Borrar esas respuestas de prueba en Forms (Respuestas → menú → Eliminar todas las respuestas).
4. Sacar el QR desde Chrome (compartir → Crear código QR) con el link corto y probarlo en un Android y en un iPhone, con wifi y con datos.
5. Texto para poner abajo del QR: **"8 preguntas sobre cómo elegís un café. Menos de 2 minutos. Anónima."**

## Cómo se lee
- **Mínimo 30 respuestas válidas** (que tomen café afuera). Con menos, el Resumen dice "Faltan respuestas" y nada se da por confirmado.
- **El público es tech**: va a inflar H3 y quedarse corto en accesibilidad y mala señal. La encuesta acompaña o contradice, pero no confirma H1, H4, H5 ni H6 sola: para eso están las entrevistas.
- **E6 es opinión**: sirve para ordenar prioridades de diseño, no para confirmar hipótesis.
- Al repo público va solo el resumen con cantidades y porcentajes. El CSV completo se guarda en el repo privado (`etapa-1b/notas-crudas/`).

## Fuentes
- [NN/g, Survey Best Practices](https://www.nngroup.com/articles/survey-best-practices/): preguntar solo lo esencial, hechos recientes en vez de predicciones, opciones exhaustivas y excluyentes, una idea por opción.
- Rob Fitzpatrick, *The Mom Test*: preguntar por el pasado concreto, no por el futuro (resumen secundario, ver README).
