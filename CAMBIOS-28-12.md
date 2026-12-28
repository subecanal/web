# Mapa de los muñecos (28/12/2026)

## Qué cambia
- Página nueva `munecos.html`: mapa interactivo con los 19 muñecos inscriptos.
- En la Home, el cuadrado de «Próxima parada» muestra el banner del mapa, que lo abre en otra pestaña. El viernes 1/1 a las 3:00 se oculta solo y vuelve «Próxima parada».

## Cómo subirlo
Subir todo el contenido del zip a la raíz de `subecanal/web`, respetando las carpetas. Está hecho sobre la versión publicada el 13/12: si después se tocó `build_site.py`, `style.css` o `assets/banners.js`, hay que unir los cambios en lugar de pisarlos.

## Cómo corregir la lista
En `munecos.html`, buscar «LISTA DE MUÑECOS». Cada renglón es un muñeco: nombre, esquina y coordenadas. Cuando se confirme una hora, sumar `<em>1:30</em>` al final del renglón y `data-f="quién la informó"`: aparecen la hora y el filtro «Con horario». Para sacar uno, borrar su renglón. Al terminar, cambiar la fecha de «Actualizado el» al pie de la página.
Para apagar el banner antes: `MUNECOS_ACTIVO = False` en `build_site.py`.

## Archivos
Nuevos: `munecos.html`, `assets/banners/munecos/`. Cambiados: `build_site.py`, `style.css`, `assets/banners.js`, `index.html`.

## Pruebas
Home en 1096, 820 y 375 px; el banner abre el mapa en otra pestaña; con la fecha simulada 1/1 3:05 vuelve «Próxima parada»; `build_site.py --revisar` sin errores.
Sin probar: la web publicada y la ubicación en un celular real.

## Pendiente
Revisar la lista el miércoles 30, cuando la Municipalidad entrega los permisos.
- Sumar las horas de quema cuando estén confirmadas (hoy la página no muestra ninguna).
- No borrar `munecos.html` después del 1/1: conviene conservar la misma dirección para el año que viene.
