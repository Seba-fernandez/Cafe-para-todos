# 07 · Edge cases

> Regla: ninguna feature se cierra sin sus edge cases resueltos acá. Estado: ⬜ abierto · 🟨 propuesta · ✅ decidido (con link al ADR).

## Datos y mapa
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

## Dueños y verificación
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
| V10 | El "teléfono del local" es el WhatsApp personal del dueño (nivel 2) | ⬜ | Validar en las entrevistas a dueños (etapa 1b) |
| V11 | El CUIT está a nombre de un socio o de otra sociedad | ⬜ | Validar en la etapa 1b; posible vínculo declarado + nivel 3 |
| V12 | El dueño verifica desde la cocina o el depósito y la ubicación da más de 50 m | ⬜ | Margen por precisión del GPS y reintento en la puerta |
| V13 | El nivel 3 falla por mala señal justo en el local | ⬜ | Video grabado sin conexión con código y hora, se sube después dentro de un plazo |
| V14 | El video de fachada muestra clientes reconocibles | ⬜ | Privado y con borrado (L5); instrucción de encuadre antes de grabar. Ver V7 |

## Reseñas
| # | Caso | Estado | Propuesta |
|---|---|---|---|
| R1 | ¿Hace falta haber ido para reseñar? | ⬜ | Más peso si estuvo cerca; no obligatorio |
| R2 | Reseñas de dueños, empleados o competencia | 🟨 | Dueños no reseñan; detección de patrones; reportes |
| R3 | Reseña difamatoria y derecho de réplica | ⬜ | Respuesta pública del dueño + canal de denuncia con plazos |
| R4 | Dueño que paga y pide borrar una reseña | ✅ | Prohibido. Escrito en la política |
| R5 | Reseñas sobre un local cerrado | ⬜ | Quedan visibles como historial, fuera del puntaje actual |

## Negocio
| # | Caso | Estado | Propuesta |
|---|---|---|---|
| N1 | Vence el perfil premium | ⬜ | Se pierden extras; nunca datos, fotos ni historial |
| N2 | Servicios adicionales para dueños: a quién se muestran | ⬜ | Solo en panel privado, identificados, se pueden cerrar |
| N3 | Cobros: moneda, medio de pago, facturación | ⬜ | Etapa posterior al MVP |
| N4 | Qué datos son públicos para agentes de IA y si exigimos atribución | 🟨 | Solo ficha básica, con atribución |

## Legal y privacidad
| # | Caso | Estado | Propuesta |
|---|---|---|---|
| L1 | Edad mínima y qué hacer si se detecta un menor | 🟨 | 18 para cuenta; mapa sin cuenta para todos |
| L2 | Qué ubicación se guarda y cuánto tiempo | 🟨 | Búsquedas: no se guarda. Verificación y reseñas: solo "estuvo en el local" + fecha, sin coordenadas. Nunca recorridos |
| L5 | Retención de videos de verificación y CUIT | 🟨 | Videos privados, borrado a los 90 días de aprobados; CUIT no se publica |
| L3 | Responsable legal y registro de base en la AAIP | ⬜ | Consultar abogado |
| L4 | Borrado de cuenta y datos | 🟨 | Desde la app, en un paso, con confirmación |

## Validación (etapa 1b)
| # | Caso | Estado | Propuesta |
|---|---|---|---|
| I1 | Consentimiento sin responsable ni contacto definido | ⬜ | Completar antes de la primera entrevista (depende de L3) |
| I2 | Solo 2 dueños y 1 persona con discapacidad: no alcanza para confirmar | 🟨 | Sumar 3 dueños y una segunda persona con otro tipo de discapacidad, o leer como señal |
| I3 | Discapacidad o restricción alimentaria son datos sensibles | ⬜ | Consentimiento específico aparte, texto a revisar con abogado |
| I4 | Incentivo para entrevistados (monto, y sesgo si es un café de especialidad) | ⬜ | Decidir monto y formato neutro |
| I5 | Audio de entrevistas pasado por un servicio de transcripción externo | 🟨 | No usar sin aviso en el consentimiento; audio fuera de git |
| I6 | El cronograma se corre a enero, con locales cerrados por vacaciones | ⬜ | Cerrar entrevistas a dueños antes del 24 dic |
