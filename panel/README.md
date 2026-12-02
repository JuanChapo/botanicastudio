# Panel de pedidos (proyecto aparte en Vercel)

Este es el panel de administración de Botanica Studio. Vive en su propio proyecto de Vercel, separado de la tienda, y se publica en `panel.botanicastudio.mx`.

## Configuración en Vercel (proyecto del panel)

1. Crear un proyecto nuevo, importando el mismo repositorio `JuanChapo/botanicastudio`.
2. En **Root Directory** poner `panel`.
3. En **Environment Variables** (entorno Production) agregar:
   - `ADMIN_PASSWORD`: contraseña para entrar al panel.
   - `MERCADOPAGO_ACCESS_TOKEN`: el mismo Access Token de producción que usa la tienda.
4. En **Settings → Domains** agregar `panel.botanicastudio.mx`.

La tienda (`botanicastudio.mx`) no incluye este panel: su proyecto no necesita ninguna de estas variables.
