# Web-Autovallecas

Landings de captación de AutoVallecas (furgonetas y vehículos comerciales, Madrid) para Meta Ads. HTML y JavaScript, sin compilación. Textos en español.

## Mapa
- `index.html` y `catalogo/index.html`: la misma landing con catálogo; casi solo cambian las rutas de los archivos. Un cambio en una va también en la otra.
- `catalogo/furgonetas.js`: stock copiado de la API pública de autovallecas.com, con su fecha en la cabecera.
- `autovallecas/` y `stock-diciembre/`: landings anteriores. En `autovallecas/`, `FORM_ENDPOINT` está vacío: solo avisa por correo, no guarda en la hoja.

## Reglas
- No cambies `FORM_ENDPOINT` ni `WEB3FORMS_KEYS` sin que lo pidan: de ellos dependen los leads.
- `META_PIXEL_IDS` está vacío: falta el píxel del cliente. No pongas el de otro.
- El guion que guarda los leads (`apps-script-leads.gs`) no está en este repositorio.
- Precio, kilómetros y disponibilidad salen de autovallecas.com. Al actualizar el stock, actualiza su fecha.
- La página lleva `noindex` a propósito.
- El repositorio es público: ningún dato de clientes ni de leads.

## Comprobar
- En local: `python3 -m http.server 8000`. Los envíos del formulario son reales: para probar, vacía `FORM_ENDPOINT` y `WEB3FORMS_KEYS` en local y no subas ese cambio.
- Mira primero a 390 px.
