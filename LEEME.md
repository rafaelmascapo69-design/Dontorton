# Don Tortón → APK (Android)

No necesitas instalar nada en tu computadora. GitHub compila el APK gratis.

## Pasos
1. Crea una cuenta en https://github.com (gratis) y un repositorio nuevo (público o privado).
2. Sube TODO el contenido de esta carpeta al repositorio:
   - Botón "Add file" → "Upload files" y arrastra todo.
   - OJO: la carpeta oculta `.github` debe subirse también. Si no aparece,
     crea el archivo a mano: "Add file" → "Create new file", escribe como nombre
     `.github/workflows/build.yml` y pega el contenido de `build.yml.txt`.
3. Ve a la pestaña **Actions** → "Compilar APK" → **Run workflow**.
4. Espera unos 5-10 minutos. Al terminar, abre la ejecución y descarga **DonTorton-APK** (un .zip con `app-debug.apk` dentro).
5. Pasa el APK al teléfono e instálalo (Android te pedirá permitir "instalar apps de orígenes desconocidos").

## Notas
- El juego queda dentro de la app y funciona sin internet. El multijugador en línea sí necesita internet.
- La app se abre en horizontal y a pantalla completa.
- El icono es el predeterminado de Capacitor. Se puede cambiar después.
- Para actualizar el juego, reemplaza `www/index.html` por la versión nueva y vuelve a ejecutar el workflow.
- Es un APK de pruebas (firma "debug"): sirve para instalar en tu teléfono, pero no para subir a Google Play.
