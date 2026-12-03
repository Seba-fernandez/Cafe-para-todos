# Repo público y repo privado
- Fecha: 2026-12-03
- Estado: aceptada

## Contexto
El repo de la app es público. La etapa 1b junta datos de personas (entrevistas, encuestas) y hay estrategia comercial que no conviene publicar. La carpeta `privado/` ignorada por git no tenía respaldo ni historial.

## Opciones
1. Todo en el público, con `privado/` ignorado por git: sin respaldo, fácil de perder o de subir por error.
2. Repo público entero privado: se pierde la vitrina del proyecto.
3. Dos repos: público para la app y docs de producto, privado hermano para lo sensible.

## Decisión
Opción 3. Al privado van datos de personas, notas crudas, grabaciones, estrategia comercial sensible, ideas sin filtrar e instrucciones completas para Claude. Al público, solo síntesis anonimizada (códigos P01, D01). Ante la duda, privado.

## Consecuencias
- Cada agente chequea dónde escribe antes de crear un archivo.
- Los resultados de la 1b se publican resumidos y anonimizados en `docs/08-validacion/`.
- `privado/` queda en `.gitignore` como red de seguridad.

## Edge cases
- Algo sensible llega al público por error: borrarlo del archivo no alcanza, queda en el historial. Avisar, evaluar reescritura de historial con el dueño del repo y rotar lo que haga falta.
- Una persona entrevistada pide que borren sus datos: se borran del privado; la síntesis pública ya es anónima.
