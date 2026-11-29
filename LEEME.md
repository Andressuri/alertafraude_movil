# AlertaFraude Móvil — cómo obtener el APK

## Opción A (sin instalar nada): GitHub Actions
1. Crea un repositorio nuevo en github.com y sube TODO el contenido de esta carpeta (arrastrar y soltar en "uploading an existing file" funciona; asegúrate de que se suba la carpeta oculta `.github`).
2. Entra a la pestaña **Actions** → "Generar APK" → espera ~5 minutos.
3. Abre la ejecución terminada, baja a **Artifacts** y descarga **AlertaFraude-apk** (ZIP con `app-debug.apk`).
4. Pasa el APK al teléfono y ábrelo (Android pedirá permitir "orígenes desconocidos").

## Opción B: Android Studio
1. `npm install`
2. `npx cap sync android`
3. `npx cap open android` → Build › Build APK(s).

## Probar sin APK
Abre `www/index.html` en el navegador del computador, o sirve la carpeta `www` con cualquier servidor estático. En el teléfono, el menú del navegador › "Agregar a pantalla de inicio" la instala como app.

## Datos de demostración
- Panel de analistas: analista@cibersegura.cl / alerta2026
- Códigos OTP: se simulan en pantalla (no hay servidor de correo).
- Ejemplos: enlace bancochile-seguro.com/login (fraude), www.bancochile.cl (seguro), teléfono +56 9 5555 0101 (reportado).
