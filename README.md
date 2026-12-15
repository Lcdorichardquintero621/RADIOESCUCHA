# RADIO ESCUCHA – una sola base de código para todas las plataformas

Archivos: index.html (toda la app), manifest.json + sw.js + icon-192.png / icon-512.png / favicon.png / logo.png / banner.png (PWA), config.xml (Samsung Tizen).
Pestañas: Nacionales, Locales, AM, World, Podcasts y Favoritos.
Emisoras: directorio Radio Browser (gratis, sin clave). Podcasts: iTunes Search + rss2json.

## Web y PC
Sube la carpeta a cualquier hosting con HTTPS (Netlify, Vercel, GitHub Pages, Firebase).
En Chrome/Edge: menú > "Instalar app" y queda como programa de escritorio.
Prueba local: `npx serve .`  (no abras el archivo con doble clic: el service worker y el audio necesitan http).

## Android (celular/tablet)
Opción rápida: abre la web en Chrome > "Añadir a pantalla de inicio" (PWA).
APK/Play Store: `npm i -g @bubblewrap/cli && bubblewrap init --manifest https://TU-DOMINIO/manifest.json && bubblewrap build`
(o Capacitor: `npm i @capacitor/core @capacitor/cli @capacitor/android && npx cap init && npx cap add android`, copiando esta carpeta a `www`).

## Android TV
Usa el mismo proyecto Capacitor/Bubblewrap y en AndroidManifest.xml añade:
  <uses-feature android:name="android.software.leanback" android:required="false"/>
  <uses-feature android:name="android.hardware.touchscreen" android:required="false"/>
  y en la activity principal: <category android:name="android.intent.category.LEANBACK_LAUNCHER"/>
Usa banner.png (320x180, ya incluido) como android:banner. La app ya se maneja con el control remoto (flechas, OK, Atrás).

## Samsung Tizen (Smart TV)
1. Instala Tizen Studio + TV Extensions. 2. File > New > Tizen Project > Template > Web Application (TV).
3. Copia aquí index.html, icon-192.png / icon-512.png / favicon.png / logo.png / banner.png (icon.png 117x117 ya incluido), config.xml. 4. Crea el certificado Samsung y ejecuta en el emulador o en tu TV (Modo desarrollador).

## Notas
- Ecualizador: usa Web Audio. Algunas emisoras no envían cabeceras CORS; en ese caso suenan igual, pero sin ecualizar (la app lo avisa).
- La frecuencia (ej. 106.3 FM) se detecta del nombre de la emisora; si no aparece, muestra "Online".
- Favoritos y ajustes del ecualizador se guardan en el dispositivo.
