# Cómo colaborar en RYNK

## Avisar de un fallo
Abre un *Issue* con el código `.rk` que falla, lo que esperabas, el mensaje completo y la salida de `rynk doctor`.

## Proponer cambios
1. Haz un *fork* y crea una rama.
2. Haz el cambio y añade una prueba en `tests/`.
3. Ejecuta `npm test` (necesita Node.js 20 o superior).
4. Abre un *Pull Request* explicando qué cambia.

El intérprete y el compilador deben comportarse igual. No rompas programas antiguos ni añadas dependencias sin necesidad.
