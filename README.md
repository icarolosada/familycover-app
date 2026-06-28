# FamilyCover

FamilyCover es una PWA para familias que necesitan encajar vacaciones escolares, festivos laborales y soluciones de cuidado. Nació de una necesidad real: ver rápidamente qué días los niños no tienen colegio o guardería, si alguno de los padres puede cubrirlos y qué queda pendiente.

## Funcionalidades

- Dashboard con días con necesidad, cubiertos, pendientes y soluciones.
- Vista mensual y vista anual del periodo configurado.
- Agenda móvil con los próximos días que conviene revisar.
- Edición por día y por rango.
- Gestión separada de periodos de Leo, Iria, Icaro, Rebeca y soluciones.
- Guardado local en el navegador con `localStorage`.
- Exportación e importación de copias JSON.
- PWA instalable con manifest, icono y service worker básico para uso offline.

## Demo

La app incluye datos ficticios desde el botón **Restaurar prueba agosto 2026**.

También hay una copia JSON en:

```text
demo/familycover-demo.json
```

## Ejecutar En Local

Puedes abrir `index.html` directamente, aunque para probar la PWA y el service worker conviene servir la carpeta:

```powershell
python -m http.server 8765
```

Después abre:

```text
http://127.0.0.1:8765
```

## Instalar Como App

En móvil o escritorio, abre la URL publicada y usa la opción del navegador:

- Android/Chrome: **Añadir a pantalla de inicio** o **Instalar app**.
- iPhone/Safari: **Compartir** -> **Añadir a pantalla de inicio**.
- Escritorio/Chrome/Edge: icono de instalación en la barra de direcciones.

## Despliegue

Es una app estática. Se puede publicar en GitHub Pages, Netlify o Vercel sin backend.

Archivos principales:

- `index.html`: aplicación completa.
- `manifest.webmanifest`: configuración PWA.
- `service-worker.js`: cache offline básico.
- `assets/icon.svg`, `assets/icon-192.png`, `assets/icon-512.png`: iconos de la app.
- `demo/familycover-demo.json`: datos ficticios para demostración.

## Próximos Pasos

- Separar la lógica de cálculo de la UI para facilitar tests.
- Añadir pruebas unitarias para estados pendiente, cubierto y solución manual.
- Mejorar capturas y documentación para portfolio.
- Evaluar Capacitor para empaquetar Android si la PWA queda sólida.
