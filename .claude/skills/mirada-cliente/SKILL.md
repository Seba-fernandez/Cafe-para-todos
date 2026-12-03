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