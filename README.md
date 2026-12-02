# Mis horas

App web para registrar horas trabajadas: marcas entrada y salida, y ves el total del día, la semana y el mes. Funciona sin internet y se instala en el teléfono como app (PWA).

Los datos se guardan **solo en el teléfono** (almacenamiento local del navegador). No hay servidor ni cuentas. Usa **Respaldo → Exportar** de vez en cuando y guarda el archivo `.json` en Drive, correo o WhatsApp.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa (HTML, CSS y JS en un solo archivo) |
| `manifest.webmanifest` | Nombre, colores, íconos y capturas para instalarla como app |
| `sw.js` | Service worker: guarda la app en el teléfono para que abra sin señal |
| `icons/` | Íconos normales, "maskable" (Android), apple-touch-icon (iPhone) y favicon |
| `screenshots/` | Capturas que muestra el instalador en Android y PWABuilder |
| `.nojekyll` | Le dice a GitHub Pages que publique los archivos tal cual (sin Jekyll) |

## Publicar en GitHub Pages

1. Sube todo el contenido de esta carpeta a la raíz del repositorio (incluido `.nojekyll`).
2. En el repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)`** → Save.
3. Espera 1–2 minutos. La app queda en `https://TU-USUARIO.github.io/NOMBRE-REPO/`.

## Instalar en el teléfono (sin PWABuilder)

- **Android (Chrome):** abre la URL → menú ⋮ → *Instalar app*.
- **iPhone (Safari):** abre la URL → botón Compartir → *Agregar a inicio*.

## Generar la app con PWABuilder

1. Entra a https://www.pwabuilder.com y pega la URL de GitHub Pages (no la del repo).
2. Revisa el puntaje: manifest, service worker e íconos deberían salir en verde.
3. **Package for stores → Android** → descarga el zip.
4. El zip trae un `.apk`/`.aab` para instalar y un archivo `assetlinks.json`. **Guarda también el `signing.keystore` y las claves que vienen en el zip**: sin ellos no puedes publicar actualizaciones de la app.

### Quitar la barra del navegador en la app Android

Android solo oculta la barra de URL si encuentra `assetlinks.json` en la **raíz del dominio**: `https://TU-USUARIO.github.io/.well-known/assetlinks.json`.

- Si la app está en un repo de proyecto (`TU-USUARIO.github.io/NOMBRE-REPO/`), el archivo tiene que ir en otro repo llamado exactamente `TU-USUARIO.github.io`, dentro de `.well-known/assetlinks.json`, y ese repo también necesita un `.nojekyll`.
- Si no lo haces, la app funciona igual, pero muestra una barra con la URL arriba.

### iPhone

El paquete iOS de PWABuilder necesita un Mac con Xcode y una cuenta de Apple Developer pagada. Para uso personal basta con *Agregar a inicio* desde Safari.

## Publicar cambios

Cada vez que modifiques `index.html` o los íconos, sube el número de `VERSION` en `sw.js` (por ejemplo `'v1'` → `'v2'`). Así los teléfonos descargan la versión nueva.

## Notas

- En iPhone, la app instalada guarda sus datos aparte de Safari: lo que marques en la pestaña de Safari no aparece en la app instalada.
- Los feriados de Chile están cargados para 2026 y 2027 (constante `FER` en `index.html`). Hay que agregar los de 2028 antes de esa fecha.
