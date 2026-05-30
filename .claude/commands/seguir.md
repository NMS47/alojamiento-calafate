---
description: Agrega una propiedad a seguimiento.json para vigilar en futuros reportes
argument-hint: <link al anuncio o descripción de la propiedad>
---

El usuario quiere marcar una propiedad para vigilarla en futuros reportes.

**Input:** $ARGUMENTS

## Pasos

1. Si el input parece un URL, usar `WebFetch` para obtener título, precio actual, m², zona, y resumen del anuncio. Si no es un URL, pedir al usuario más contexto (link o ubicación).
2. Leer `datos/seguimiento.json` (es un array JSON).
3. Verificar que no esté ya en seguimiento (comparar por URL si está disponible). Si ya está, avisar y no duplicar.
4. Agregar un objeto al array:
   ```json
   {
     "id": "<hash corto o slug del título>",
     "titulo": "...",
     "url": "...",
     "zona": "...",
     "precio_usd_inicial": 12345,
     "m2": 500,
     "fecha_agregada": "YYYY-MM-DD",
     "notas_usuario": "<si el usuario agregó algo después del link>"
   }
   ```
5. Escribir el JSON formateado (indentado, válido).
6. Confirmar al usuario: "Agregada a seguimiento: <título>. Va a aparecer en la sección 'Cambios' de los próximos reportes."

## Reglas

- Validar que el JSON queda válido después de escribir.
- Si no se puede obtener data del URL, agregar con campos `null` y avisar al usuario que faltan datos.
- Mantener el array ordenado por `fecha_agregada` descendente (más reciente primero).
