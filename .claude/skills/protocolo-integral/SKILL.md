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