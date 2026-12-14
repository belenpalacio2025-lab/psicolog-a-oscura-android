PSICOLOGÍA OSCURA - PROYECTO ANDROID OFFLINE

Este proyecto empaqueta el juego HTML original dentro de una aplicación Android nativa basada en WebView.
No solicita permiso de Internet y abre el archivo local app/src/main/assets/index.html.
El almacenamiento local del WebView está habilitado para conservar perfiles y puntuaciones en el dispositivo.

CÓMO GENERAR EL APK
1. Instala Android Studio en una computadora (Windows, macOS o Linux).
2. Abre Android Studio y selecciona Open / Abrir.
3. Elige la carpeta PsicologiaOscura (la carpeta que contiene settings.gradle).
4. Espera a que Gradle sincronice y descargue las herramientas de compilación.
5. Ve a Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Al terminar, Android Studio mostrará un aviso para localizar el APK.
   Normalmente queda en app/build/outputs/apk/debug/app-debug.apk.
7. Copia ese APK al teléfono Android, ábrelo y autoriza la instalación desde esa fuente si Android lo solicita.

REQUISITOS
- Android Studio reciente.
- JDK 17 o superior (Android Studio puede administrar su propio JDK).
- SDK de Android API 35 instalado desde SDK Manager.
- Conexión a Internet en la computadora solamente durante la primera compilación para descargar Gradle/SDK.

USO SIN INTERNET
Después de instalar, el juego se carga desde el archivo incluido en la APK y no necesita conexión.
La aplicación no declara permiso INTERNET. Perfiles y puntos usan el almacenamiento local del WebView.

NOTA
Este paquete es el proyecto fuente Android listo para compilar; no es todavía un APK compilado.
