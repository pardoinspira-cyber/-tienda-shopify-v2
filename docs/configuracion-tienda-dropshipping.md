# Configuración de la tienda para dropshipping — joyroomperu

Esta guía cubre los ajustes de **tienda** (no de tema/código) recomendados para operar bajo el modelo de dropshipping. Estos ajustes viven en el Admin de Shopify (`Configuración`), no en este repositorio, así que se aplican manualmente ahí. Están escritos asumiendo Perú como mercado principal — ajusta lo que no corresponda a tu caso real.

> Nota importante: los textos legales de este documento (políticas, términos) son **plantillas de partida**, no asesoría legal. Antes de publicarlos, revísalos con un contador/abogado familiarizado con el Código de Protección y Defensa del Consumidor de INDECOPI y con tus proveedores reales.

## 1. Moneda y mercado

`Configuración → General` y `Configuración → Mercados`

- [ ] Confirmar moneda de la tienda: **PEN (Sol peruano)** si vendes solo en Perú. Si también vendes internacionalmente, evalúa activar **Shopify Markets** para mostrar precios en la moneda local de cada país (sin cambiar tu moneda base de cobro).
- [ ] Definir el país/región principal en `Configuración → Mercados` para que impuestos, envío y checkout se calculen correctamente.
- [ ] Revisar el redondeo de precios si usas conversión automática de moneda.

## 2. Zonas y tarifas de envío

`Configuración → Envío y entrega`

En dropshipping los tiempos de entrega son más largos (el proveedor envía directo, muchas veces desde el extranjero), así que la configuración debe reflejar eso con honestidad para evitar reclamos.

- [ ] Crear una zona de envío para Perú (o tus mercados objetivo).
- [ ] Definir tarifas:
  - Tarifa plana (ej. S/ 12–20) o envío gratis desde un monto mínimo (común en dropshipping para subir el ticket promedio).
  - Si trabajas con varios proveedores con costos distintos, considera tarifas por rango de peso/precio en vez de una tarifa única.
- [ ] Configurar **tiempos de entrega estimados** realistas (ej. "7–20 días hábiles" si el proveedor envía desde el extranjero) — Shopify permite mostrar un rango de días en el checkout y en la página de producto.
- [ ] Si usas una app de dropshipping (DSers, Zendrop, CJ, Spocket, etc.), verificar que sincronice sus propios tiempos de envío por proveedor/producto.

## 3. Políticas de la tienda

`Configuración → Políticas` (esto genera automáticamente los links en el footer del tema Dawn)

Plantillas de partida (edítalas con tus datos reales: razón social, RUC, correo de soporte, plazos exactos):

### Política de envío
```
Procesamos los pedidos en un plazo de 1 a 3 días hábiles.
El tiempo de entrega estimado es de [X] a [Y] días hábiles, dependiendo del proveedor y la
disponibilidad del producto. Recibirás un correo con el número de seguimiento apenas se despache
tu pedido. Los tiempos pueden variar por factores fuera de nuestro control (aduanas, feriados,
disponibilidad del proveedor).
```

### Política de devoluciones y reembolsos
```
Tienes [15] días calendario desde la recepción del pedido para solicitar un cambio o devolución,
siempre que el producto esté sin uso y en su empaque original. Para iniciar el proceso escríbenos
a [correo de soporte] indicando tu número de pedido. Los gastos de envío de la devolución corren
por cuenta del cliente, salvo error o defecto atribuible a nosotros.
```

### Términos de servicio
```
Al comprar en joyroomperu aceptas estos términos. Los precios están expresados en soles (PEN) e
incluyen IGV cuando corresponda. Nos reservamos el derecho de cancelar pedidos por error de
precio, falta de stock del proveedor o sospecha de fraude, notificando al cliente y reembolsando
el monto pagado.
```

### Política de privacidad
```
Recopilamos los datos necesarios para procesar tu pedido (nombre, dirección, contacto) y no los
compartimos con terceros salvo para el cumplimiento del envío (transportista, proveedor de
dropshipping) o por obligación legal.
```

- [ ] Pegar y adaptar cada texto en `Configuración → Políticas`.
- [ ] Verificar que los links de políticas aparezcan en el footer (Dawn los añade automáticamente si están publicadas).

## 4. Impuestos

`Configuración → Impuestos y aranceles`

- [ ] Confirmar si tu RUC/régimen requiere cobrar IGV (18% en Perú) y activarlo como corresponda.
- [ ] Si importas productos directo de proveedores (dropshipping internacional), consultar con tu contador sobre aranceles/IGV de importación y si se trasladan al cliente o los asumes tú.
- [ ] Revisar si necesitas activar "impuestos incluidos en el precio" (`Configuración → Impuestos → Todos los precios incluyen impuestos`).

## 5. Notificaciones al cliente

`Configuración → Notificaciones`

- [ ] Editar el email de "Confirmación de pedido" para mencionar el plazo de entrega real (evita ansiedad/reclamos por demoras típicas de dropshipping).
- [ ] Activar notificación de "Pedido enviado" con número de seguimiento (clave si usas apps de tracking como AfterShip/Track123).

## 6. Checklist rápido

- [ ] Moneda y mercado confirmados
- [ ] Zona de envío y tarifas creadas
- [ ] Tiempos de entrega configurados y visibles
- [ ] Políticas publicadas (envío, devoluciones, términos, privacidad)
- [ ] Impuestos configurados según régimen tributario
- [ ] Emails de notificación ajustados con expectativas de entrega
- [ ] App de dropshipping (proveedor) conectada y sincronizando stock/precios

## Automatizar esto vía API (opcional)

Todo lo anterior se puede configurar manualmente en el Admin en ~30–45 min. Si prefieres que se automatice por script (por ejemplo, crear la zona de envío o las políticas vía Admin API), se necesita una **app personalizada** con permisos adicionales a los de Theme Access (que solo cubre archivos del tema): como mínimo `write_shipping` para envío y el scope correspondiente a políticas de la tienda. Dime si quieres ese camino y te guío para crear esa app con los permisos exactos.
