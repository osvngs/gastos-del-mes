# Gastos del mes

App web de una sola página para presupuestar el mes por categorías, registrar gastos y ver cuánto queda.

## Qué hace

- Ingresos del mes: sueldo líquido, otros ingresos y fecha de pago. Los gastos del mes se cuentan desde esa fecha.
- Categorías con presupuesto y notas. Cada una se dibuja como un compartimento que se vacía al gastar.
- Registro de gastos con monto, categoría, fecha y detalle.
- Creación del mes siguiente: cada presupuesto parte con lo gastado, o se mantiene si no hubo gastos.
- Modo claro y oscuro, para teléfono y computador.

## Dónde funciona

La app está hecha para correr como artifact de Claude, porque guarda los datos con `claude.use("db")`. Si abres `index.html` directamente o lo publicas en otro sitio (por ejemplo, GitHub Pages), la página carga pero no puede leer ni guardar datos. Para usarla fuera de Claude hay que reemplazar esa capa de almacenamiento.

El artifact necesita declarar esta capacidad:

```json
{ "db": { "rules": [{ "path": "", "read": "admin", "write": "admin" }] } }
```

## Datos

Los datos no están en este repositorio. La app usa tres colecciones:

| Colección | Documento | Campos |
| --- | --- | --- |
| `months` | `AAAA-MM` | `sueldo`, `otros`, `desde` |
| `items` | `{mes}_{k}` | `mes`, `k`, `orden`, `nombre`, `presupuesto`, `notas` |
| `movs` | id generado | `mes`, `k`, `monto`, `fecha`, `nota` |

## Diseño

Hecho con [Hallmark](https://github.com/Nutlope/hallmark), tema Dose. Todo el HTML, CSS y JavaScript está en `index.html`, sin paso de compilación.
