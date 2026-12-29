# Gastos del mes

App web de una sola página para presupuestar el mes por categorías, registrar gastos y ver cuánto queda.

## Qué hace

- Ingresos del mes: sueldo líquido, otros ingresos y fecha de pago. Los gastos del mes se cuentan desde esa fecha.
- Categorías con presupuesto y notas. Cada una se dibuja como un compartimento que se vacía al gastar.
- Registro de gastos con monto, categoría, fecha y detalle.
- Creación del mes siguiente: cada presupuesto parte con lo gastado, o se mantiene si no hubo gastos.
- Modo claro y oscuro, para teléfono y computador.

## Dónde funciona

- **GitHub Pages o cualquier sitio estático:** los datos se guardan en el `localStorage` del navegador. No se envían a ningún servidor ni se sincronizan entre equipos. Al pie de la página se puede descargar un respaldo y cargarlo en otro navegador.
- **Artifact de Claude:** los datos se guardan con `claude.use("db")` y siguen a la cuenta. Necesita declarar `{ "db": { "rules": [{ "path": "", "read": "admin", "write": "admin" }] } }`.

Las dos versiones no comparten datos entre sí.

Para activar GitHub Pages: Settings, Pages, "Deploy from a branch", rama `main`, carpeta `/ (root)`.

## Datos

Los datos no están en este repositorio. La app usa tres colecciones, y un respaldo es un JSON con esos documentos por ruta. No subas tus respaldos aquí; `.gitignore` ya los excluye.

| Colección | Documento | Campos |
| --- | --- | --- |
| `months` | `AAAA-MM` | `sueldo`, `otros`, `desde` |
| `items` | `{mes}_{k}` | `mes`, `k`, `orden`, `nombre`, `presupuesto`, `notas` |
| `movs` | id generado | `mes`, `k`, `monto`, `fecha`, `nota` |

## Diseño

Hecho con [Hallmark](https://github.com/Nutlope/hallmark), tema Dose. Todo el HTML, CSS y JavaScript está en `index.html`, sin paso de compilación.
