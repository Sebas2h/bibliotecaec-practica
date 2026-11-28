# BibliotecaEC

Práctica de control de renovaciones de préstamos.

## Regla de negocio

El préstamo permite una sola renovación. Si ya existe una renovación previa, se rechaza una segunda.

## Archivos

- `prestamo.js`: implementa `puedeRenovar(renovacionesPrevias)`.
- `prestamo.test.js`: comprueba los casos 0 y 1.

## Historial de cambios

### Versión inicial de BibliotecaEC

La condición original `renovacionesPrevias <= 1` permitía renovar cuando ya había una renovación previa. La prueba de rechazo detectó el defecto: 1 prueba aprobada y 1 fallida.

### Impide una segunda renovación

Se cambió la condición a `renovacionesPrevias < 1`. Así, 0 permite renovar y 1 la rechaza. Verificación local con `node --test prestamo.test.js`: 2 pruebas aprobadas y 0 fallidas.

## Ejecutar pruebas

```bash
node --test prestamo.test.js
```
