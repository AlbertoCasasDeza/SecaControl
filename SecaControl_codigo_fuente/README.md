# SecaControl

Aplicación web industrial para la gestión de secaderos: cámaras, procesos y fases, planificación, stock diario, lotes, incidencias, calendario, informes y auditoría.

## Ejecutar en el ordenador

1. Instala Node.js 20 o superior.
2. Abre una terminal dentro de esta carpeta.
3. Ejecuta `npm install`.
4. Ejecuta `npm run dev`.
5. Abre la dirección que muestra la terminal.

## Publicar

Sube el contenido completo a un repositorio GitHub. Para una publicación estática ejecuta `npm run build` y publica la carpeta `dist` en Vercel, Netlify o Cloudflare Pages.

## Datos

Esta copia conservable guarda los datos en el navegador mediante `localStorage`. Esto permite probar toda la interfaz sin servidor, pero los datos no se comparten entre ordenadores. Para uso multiusuario compartido debe conectarse a una base de datos y autenticación (por ejemplo, Supabase/PostgreSQL).

La importación de stock admite Excel/CSV con las columnas `CAMARA` y `STOCK` o `CANTIDAD`.
