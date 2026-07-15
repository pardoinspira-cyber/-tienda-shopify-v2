# Tienda Shopify v2

Repositorio del tema personalizado para la tienda Shopify. La base del tema parte de [Dawn](https://github.com/Shopify/dawn), el tema de referencia de Shopify (Online Store 2.0), sobre el cual se irá personalizando el diseño y las funcionalidades de la tienda.

## Estructura del proyecto

```
assets/      Archivos estáticos (CSS, JS, imágenes, iconos)
config/      Configuración del tema y ajustes del editor de temas
layout/      Plantillas de layout (theme.liquid, password.liquid)
locales/     Traducciones (i18n)
sections/    Secciones reutilizables del tema
snippets/    Fragmentos de código Liquid reutilizables
templates/   Plantillas de página (product, collection, cart, etc.)
```

## Tienda conectada

- **Dominio:** `joyroomperu.myshopify.com`
- **Admin:** https://admin.shopify.com/store/joyroomperu
- **Sincronización:** el tema está conectado vía *Connect from GitHub* a la rama `claude/shopify-project-setup-qd0smn` de este repo — cada push a esa rama actualiza el tema en la tienda automáticamente, sin necesidad de `theme push` manual.

## Requisitos previos

- [Node.js](https://nodejs.org/) 18.20 o superior
- [Shopify CLI](https://shopify.dev/docs/api/shopify-cli) (se instala como dependencia de desarrollo del proyecto)
- Acceso de administrador a la tienda Shopify (o permisos de colaborador para temas)

## Configuración inicial

1. Instalar dependencias:

   ```sh
   npm install
   ```

2. Autenticar sin navegador con un token de **Theme Access** (recomendado para CI/entornos remotos como este):

   1. En el admin de la tienda, ve a [Configuración → Apps y canales de venta](https://admin.shopify.com/store/joyroomperu/settings/apps) e instala la app gratuita **Theme Access**.
   2. Dentro de la app, genera un token (empieza con `shptka_...`).
   3. Copia `.env.example` a `.env` y pega el token en `SHOPIFY_CLI_THEME_TOKEN` (el archivo `.env` está en `.gitignore`, nunca se sube al repo). En un entorno remoto (Claude Code on the web, CI, etc.), configura `SHOPIFY_CLI_THEME_TOKEN` como variable de entorno/secreto de la plataforma en lugar de un archivo `.env`.
   4. Con la variable exportada en la sesión, los comandos de tema (`dev`, `push`, `pull`, `list`, `open`) funcionan sin pedir login interactivo.

   Alternativa: si prefieres autenticar de forma interactiva desde tu máquina local, corre `npx shopify auth login` (abre el navegador) — no funciona en este entorno remoto sin navegador.

3. Arrancar el servidor de desarrollo (sincroniza cambios en vivo y crea una vista previa sobre un tema de desarrollo, sin afectar el tema publicado):

   ```sh
   npm run dev
   ```

## Scripts disponibles

| Script              | Descripción                                                   |
| ------------------- | -------------------------------------------------------------- |
| `npm run dev`        | Levanta el entorno de desarrollo con sincronización en vivo     |
| `npm run push`       | Sube los cambios locales del tema a la tienda                   |
| `npm run pull`       | Descarga los cambios del tema desde la tienda                   |
| `npm run check`      | Ejecuta Theme Check (linter de Liquid) sobre el tema             |
| `npm run check:fix`  | Ejecuta Theme Check y corrige automáticamente lo que pueda        |
| `npm run format`     | Formatea el código con Prettier (incluye archivos `.liquid`)     |
| `npm run list`       | Lista los temas disponibles en la tienda conectada                |
| `npm run open`       | Abre el tema activo en el navegador                               |

## Flujo de trabajo recomendado

1. Crear una rama para cada cambio o funcionalidad.
2. Ejecutar `npm run dev` para desarrollar con vista previa en vivo contra un tema de desarrollo (no afecta el tema publicado).
3. Ejecutar `npm run check` antes de subir cambios para detectar errores de Liquid.
4. Usar `npm run push` (o publicar desde el admin de Shopify) cuando el cambio esté listo.

## Dropshipping

- La checklist de configuración de la tienda para el modelo de dropshipping (envío, políticas, impuestos, moneda) está en [`docs/configuracion-tienda-dropshipping.md`](./docs/configuracion-tienda-dropshipping.md). Son ajustes del Admin de Shopify, no del código del tema.
- Para publicar un producto adicional más adelante, sigue [`docs/subir-producto.md`](./docs/subir-producto.md) (importación por CSV, sin necesidad de tokens adicionales). El primer producto (Crema Facial ENVISHA Retinol + Colágeno) ya está publicado directamente en el Admin.

## Diseño de la tienda

El producto de la tienda es la **Crema Facial ENVISHA Retinol + Colágeno** (cuidado de la piel/belleza), así que la identidad visual y el copy de la home y de la página de producto están alineados a eso — no a joyería ni a un producto de bienestar/fitness genérico.

`templates/index.json` y la paleta/tipografía (`config/settings_data.json`) usan una identidad de "belleza clínica": fondo blanco/azul hielo, texto azul marino, acentos en azul marino profundo (`#1B3A5C`) y blush (`#D98E9E`), tipografía Poppins (títulos) + Assistant (cuerpo). Secciones de la home:

1. Hero con mensaje de marca y CTA de compra
2. Producto destacado (la crema ENVISHA, con su beneficio principal)
3. Barra de confianza (envío, pago contra entrega, cambios, WhatsApp)
4. Colección destacada ("Los favoritos")
5. Historia de marca
6. Preguntas frecuentes (incluye una sobre tipo de piel)
7. Captura de newsletter con descuento

`templates/product.json` (página de producto) agrega sobre la base de Dawn:
- Fila de íconos de confianza bajo el botón de compra (sin químicos agresivos, apta para todo tipo de piel, envío a todo el Perú)
- Pestañas desplegables: Modo de uso, Beneficios clave, Ficha técnica (50 ml, envase 10x10x10 cm), Envío y devoluciones

El logo y las imágenes de producto/íconos son reemplazables desde el editor de temas (Shopify no permite subir archivos de imagen por API/CLI de tema) — mientras tanto se muestra el nombre de la tienda como texto con la tipografía elegida.

**Pendiente:** no tengo el handle/URL exacto del producto ya publicado, así que los botones "Comprar ahora" de la home enlazan de forma segura a `shopify://collections/all` en vez de al producto directo — pásame el handle (o la URL del producto en el admin) para enlazarlo directo.

## Licencia

Este proyecto reutiliza como base el código de Dawn, distribuido por Shopify bajo una licencia que permite su uso para desarrollar temas que integren con Shopify (ver [`LICENSE.md`](./LICENSE.md)).
