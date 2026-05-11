# Cortes · Panel de reportes

Panel diario tipo kanban para gestionar y recordar el envío de reportes (cortes, acumulados, cierres, ad-hoc) por gerencia y canal (WhatsApp / Correo).

## Características

- Tablero con columnas **Pendientes** / **Enviados**, ordenado por hora.
- Alertas sonoras y notificaciones del navegador antes y después del vencimiento.
- Editor para crear, modificar y eliminar reportes.
- Persistencia local (`localStorage`) con reseteo automático cada día.
- Panel de ajustes (tema claro/oscuro, densidad, estilo visual, sonido, ventana de aviso).
- Modo "simular hora" para probar el comportamiento del panel.

## Estructura del proyecto

```
.
├── index.html         Página principal con todo el código de la app (React inline vía Babel)
├── styles.css         Estilos de la interfaz
└── tweaks-panel.jsx   Componentes reutilizables del panel de ajustes
```

El sitio es **100% estático**: HTML + CSS + JS. React, ReactDOM y Babel se cargan desde unpkg.

## Uso local

Como `index.html` carga `tweaks-panel.jsx` con `<script src>`, abrirlo con doble clic puede fallar por restricciones CORS del navegador. Usa un servidor estático:

```bash
# Opción 1: con Python
python -m http.server 8080

# Opción 2: con Node
npx serve .
```

Luego abre `http://localhost:8080`.

## Despliegue en un servidor

Al ser estático, basta con copiar los archivos al directorio público de tu servidor (Nginx, Apache, etc.). Ejemplo con Nginx:

```nginx
server {
    listen 80;
    server_name tu-dominio.com;
    root /var/www/cortes;
    index index.html;
}
```

También funciona en GitHub Pages, Netlify, Vercel o cualquier hosting estático sin configuración adicional.

## Notas técnicas

- Babel Standalone compila JSX en el navegador. Es cómodo pero más lento que precompilar; aceptable para uso interno.
- Los datos se guardan en `localStorage` bajo las claves `cortes.reports.v1` y `cortes.doneDate.v1`.
- Las notificaciones del navegador requieren permiso explícito del usuario.
