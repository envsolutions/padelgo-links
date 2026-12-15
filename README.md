# padelgo-links

Sitio puente público y archivos de verificación del sistema operativo (`.well-known`) para **PádelGo**, completamente independiente del panel Super Admin (`padelgo-admin`).

- **Dominio activo en Netlify:** `https://padelgo-links.netlify.app`
- **Package Android:** `com.padelgo.app`

---

## 1. Obtener el SHA-256 de Android desde EAS Credentials

Cuando todavía no se publicó en Google Play o se quiere verificar un APK/AAB compilado con EAS:

1. Desde la raíz de `padelgo-app`, ejecutá:
   ```bash
   eas credentials
   ```
2. Seleccioná:
   - Plataforma: **Android**
   - Perfil: **production** (o **preview** para pruebas internas)
   - Opción: **Keystore** -> visualizar detalles de la clave activa
3. Copiá el valor **SHA-256 Fingerprint** (formato `AA:BB:CC:...`) y reemplazá `TODO_SHA256_EAS_ANDROID_KEYSTORE` en `public/.well-known/assetlinks.json`.
4. Cuando la app esté publicada con **Play App Signing** en Google Play Console (`Setup -> App integrity -> App signing`), agregá también su SHA-256 en `TODO_SHA256_GOOGLE_PLAY_APP_SIGNING`.

---

## 2. Placeholders pendientes para iOS / App Store

Cuando dispongas de Apple Developer Team ID y App Store Connect ID:
- En `public/.well-known/apple-app-site-association`: reemplazar `TODO_APPLE_TEAM_ID` por el Team ID real de 10 caracteres.
- En `public/index.html`: reemplazar `TODO_APPLE_APP_ID` por el ID numérico oficial en App Store.

---

## 3. Despliegue en Netlify (`https://padelgo-links.netlify.app`)

1. Sitio en Netlify conectado a este repositorio (`envsolutions/padelgo-links`).
2. Configuración de build (ya definida en `netlify.toml`):
   - **Base directory:** *(vacío)*
   - **Build command:** *(vacío — sitio estático)*
   - **Publish directory:** `public`
3. Verificá que ambos archivos respondan `200 OK` con `Content-Type: application/json` y sin redirecciones:
   ```bash
   curl -i https://padelgo-links.netlify.app/.well-known/assetlinks.json
   curl -i https://padelgo-links.netlify.app/.well-known/apple-app-site-association
   ```
4. En un dispositivo Android conectado por ADB, validá la verificación automática de App Links:
   ```bash
   adb shell pm get-app-links com.padelgo.app
   ```

> **Nota sobre `padelgo-app`:** Si el dominio final de `padelgo-links` cambia en `padelgo-app/app.json` (`ios.associatedDomains` / `android.intentFilters`), es obligatorio generar un **nuevo build nativo** con `eas build` (no aplica por OTA `eas update`).

---

## 4. Trabajo con Git y SSH

Repositorio remoto configurado:
```text
origin  git@github.com:envsolutions/padelgo-links.git
```

Comandos habituales dentro de `padelgo-links/`:
```bash
git status
git add .
git commit -m "chore: update .well-known fingerprints"
git push origin main
```
