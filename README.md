# Gastos del mes

Una app para separar tu sueldo apenas te lo pagan y saber, en todo momento, cuánto te queda.

**Usarla:** https://osvngs.github.io/gastos-del-mes/

## El enfoque

La idea es la de los sobres de plata. Cuando llega el sueldo, separas un monto para cada cosa: bencina, cuentas, salidas, ahorro. Esa plata deja de estar disponible, porque ya tiene un destino. Después, cada gasto se descuenta de su sobre y no del total.

Un ejemplo con un sueldo de $800.000:

| Qué haces | Bencina | Disponible real |
| --- | --- | --- |
| Te pagan el sueldo | $0 | $800.000 |
| Separas $100.000 para bencina | $100.000 | $700.000 |
| Echas $10.000 de bencina | $90.000 | $700.000 |
| Gastas $95.000 más en bencina | te pasaste por $5.000 | $695.000 |

Así la app responde dos preguntas distintas:

- **¿Cuánto me queda para esto?** Lo dice cada categoría, que se dibuja como un compartimento que se vacía al gastar.
- **¿Cuánto tengo libre?** Lo dice el disponible real: tus ingresos menos lo separado. Un gasto solo lo baja si te pasas de lo que habías separado, o si esa categoría no tenía plata separada.

El mes parte el día en que te pagan, aunque sea a fines del mes anterior. Al crear el mes siguiente se separa lo mismo en cada categoría, o lo que gastaste donde te pasaste.

## Cómo se usa

1. Ingresa tu sueldo y la fecha en que te lo pagaron.
2. En cada categoría, toca "Separar plata" y escribe el monto.
3. Cuando pagues algo, toca "Anotar gasto" en su categoría.
4. Cuando te paguen de nuevo, crea el mes siguiente.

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
| `items` | `{mes}_{k}` | `mes`, `k`, `orden`, `nombre`, `presupuesto` (la plata separada), `notas` |
| `movs` | id generado | `mes`, `k`, `monto`, `fecha`, `nota` |

## Diseño

Hecho con [Hallmark](https://github.com/Nutlope/hallmark), tema Dose. Todo el HTML, CSS y JavaScript está en `index.html`, sin paso de compilación.
