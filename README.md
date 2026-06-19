# ALIEN INVADERS — Guía para convertir a APK

## Archivos incluidos
- `index.html` — El juego completo (optimizado para móvil)
- `manifest.json` — Manifiesto PWA requerido para APK
- `sw.js` — Service Worker (permite uso offline)
- `icon-192.png` y `icon-512.png` — Íconos de la app

---

## MÉTODO 1: PWA Builder (más fácil, ~15 min)

### Paso 1 — Sube a GitHub Pages (gratis)
1. Ve a https://github.com y crea una cuenta si no tienes
2. Crea un nuevo repositorio público (ej: `alien-invaders`)
3. Sube TODOS los archivos de esta carpeta
4. Ve a Settings → Pages → Source: Deploy from branch → main → Save
5. Espera 2 min, obtendrás una URL: `https://TUUSUARIO.github.io/alien-invaders`

### Paso 2 — Genera la APK
1. Ve a https://www.pwabuilder.com
2. Ingresa tu URL de GitHub Pages
3. Haz clic en "Package for stores"
4. Selecciona Android → Generate Package
5. Descarga el `.apk`

### Paso 3 — Instala en tu Android
1. Transfiere el `.apk` a tu teléfono (por USB, email o Google Drive)
2. En tu Android: Ajustes → Seguridad → Instalar apps desconocidas → Activar
3. Abre el archivo `.apk` y toca "Instalar"

---

## MÉTODO 2: Capacitor JS (APK nativa, ~1-2 h)

Requiere: Node.js, Android Studio, Java 17

```bash
# 1. Crea proyecto Capacitor
npm init @capacitor/app
# Nombre: AlienInvaders | ID: com.tuusuario.alieninvaders | Dir: www

# 2. Copia index.html a la carpeta www/
cp index.html www/

# 3. Agrega Android
npm install @capacitor/android
npx cap add android
npx cap sync

# 4. Abre en Android Studio
npx cap open android

# 5. En Android Studio: Build → Build Bundle/APK → Build APK
# El APK queda en: android/app/build/outputs/apk/debug/app-debug.apk

# 6. Instala con ADB
adb install android/app/build/outputs/apk/debug/app-debug.apk
```

---

## Para publicar en Google Play Store
1. Genera un `.aab` (Android App Bundle) en lugar de `.apk`
2. Crea cuenta de desarrollador en play.google.com/console ($25 USD único)
3. Sube el `.aab`, completa la ficha de la app y envía a revisión (1-3 días)

---

## Créditos del juego
- Motor: HTML5 Canvas + Web Audio API
- Controles táctiles multi-touch
- 5 niveles con boss en niveles 4 y 5
- Login con cuenta Gmail / usuario-contraseña
- Progreso guardado por usuario
