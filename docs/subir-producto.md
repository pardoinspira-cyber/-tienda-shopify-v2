# Subir un producto nuevo a la tienda

> Tu primer producto (la crema ENVISHA) ya está publicado en la tienda — esta guía es para cuando quieras agregar productos adicionales más adelante.

No tengo acceso a la API de administración de la tienda desde este entorno (solo al tema, vía Theme Access/GitHub), así que la forma más simple y segura de publicar un producto es importarlo por CSV — no requiere ningún token adicional.

## 1. Completa la plantilla

Edita [`docs/plantilla-producto-import.csv`](./plantilla-producto-import.csv) y reemplaza todo lo que está entre `[REEMPLAZAR ...]`:

| Columna | Qué poner |
| --- | --- |
| `Handle` | URL del producto (minúsculas, sin espacios ni tildes), ej. `anillo-solitario-plata` |
| `Title` | Nombre real del producto |
| `Body (HTML)` | Descripción (puedes usar HTML simple: `<p>`, `<ul>`, `<b>`) |
| `Type` / `Tags` | Categoría interna y etiquetas para buscar/filtrar |
| `Option1 Name` / `Value` | Si tiene variantes (ej. Talla: Único, S, M, L) — si no tiene, borra `Option1 Name`/`Value` o pon `Título`/`Default Title` |
| `Variant SKU` | Código interno del producto |
| `Variant Grams` | Peso en gramos (afecta el cálculo de envío) |
| `Variant Inventory Qty` | Stock disponible (si el proveedor te da stock ilimitado, pon un número alto como 999) |
| `Variant Price` / `Compare At Price` | Precio de venta y precio tachado (opcional, para mostrar descuento) |
| `Image Src` | URL pública de la imagen del producto (puede ser del proveedor, o subes las imágenes directo en el admin después de importar y borras esta columna) |
| `Status` | Déjalo en `draft` para revisar antes de publicar; cámbialo a `active` cuando esté listo |

Si tienes más de un producto, agrega una fila por producto (o varias filas con el mismo `Handle` si es el mismo producto con distintas variantes).

## 2. Importar en Shopify

1. Ve a **Productos → Importar** en el admin (`https://admin.shopify.com/store/joyroomperu/products?importType=csv`).
2. Sube el archivo CSV editado.
3. Revisa la vista previa y confirma la importación.
4. El producto queda como **borrador** — revísalo, agrega/ajusta imágenes reales si no pusiste `Image Src`, y cuando esté listo cambia el estado a **Activo** y agrégalo a una colección (por ejemplo la colección "all" que ya usa la home).

## Si prefieres automatizarlo por API más adelante

Esto requeriría una app personalizada con permiso `write_products` (distinto del token de Theme Access, que solo cubre el tema) y acceso de red desde este entorno a `joyroomperu.myshopify.com`, que hoy está bloqueado por la política de red de este entorno. El camino CSV de arriba evita ambas limitaciones.
