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

La checklist de configuración de la tienda para el modelo de dropshipping (envío, políticas, impuestos, moneda) está en [`docs/configuracion-tienda-dropshipping.md`](./docs/configuracion-tienda-dropshipping.md). Son ajustes del Admin de Shopify, no del código del tema.

## Licencia

Este proyecto reutiliza como base el código de Dawn, distribuido por Shopify bajo una licencia que permite su uso para desarrollar temas que integren con Shopify (ver [`LICENSE.md`](./LICENSE.md)).
