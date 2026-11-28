# BibliotecaEC

Práctica de control de renovaciones de préstamos.

## Regla de negocio

El préstamo permite una renovación. Si ya existe una renovación previa, no debe permitirse una segunda.

## Archivos

- `prestamo.js`: función `puedeRenovar(renovacionesPrevias)`.
- `prestamo.test.js`: pruebas para cero y una renovación previa.

## Pruebas

```bash
node --test prestamo.test.js
```

La versión inicial contiene el defecto que permite renovar cuando `renovacionesPrevias` vale 1. La corrección se documentará en el cambio de la rama `fix/limite-renovacion`.
