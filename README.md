# Casa-faby

Página web de **La Casa de Doña Fabi — El Hogar del Sazón** (menú, combos, horario, pagos y contacto). Está pensada primero para el celular, porque la mayoría de los clientes entra escaneando el código QR.

## Archivos

- `index.html`: la página completa.
- `img/`: el logo en tamaños ligeros para que la página cargue rápido, el ícono de la pestaña y la imagen que aparece al compartir el enlace.

## Cómo cambiar precios, platillos u horario

- **Precios y platillos:** en `index.html`, cada platillo es un bloque `<article class="item" ...>`. Cambia el nombre, la descripción, el precio que se ve (`<span class="precio">`) y también `data-precio`, que es el número que se usa para sumar el pedido.
- **Horario:** cambia la tabla de la sección "Horario" y la línea `const HORARIO = { 5: [16, 23], 6: [13, 18] };` del final del archivo (5 = viernes, 6 = sábado; las horas van de 0 a 23).
