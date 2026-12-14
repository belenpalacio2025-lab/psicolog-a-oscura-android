COMPILAR LA APK USANDO SOLAMENTE EL CELULAR

Este proyecto incluye un flujo de GitHub Actions para que GitHub compile la APK en la nube. No hace falta instalar Android Studio en el celular.

1) En Chrome del celular entra a https://github.com y crea una cuenta o inicia sesión.
2) Crea un repositorio nuevo, por ejemplo: psicologia-oscura-android. Puedes dejarlo privado.
3) Descomprime este ZIP con el administrador de archivos del teléfono.
4) En GitHub, dentro del repositorio, usa Add file > Upload files y sube TODO el contenido de la carpeta PsicologiaOscuraAndroid (incluida la carpeta oculta .github y su workflow). Si la web móvil no permite subir carpetas, activa “Sitio para computadora” en Chrome o usa la opción de subir archivos y selecciona los archivos/carpetas disponibles.
5) Confirma con Commit changes en la rama main.
6) Abre la pestaña Actions del repositorio. Selecciona “Crear APK de Psicologia Oscura”. Si no aparece, recarga la página.
7) Entra al flujo y pulsa Run workflow. Espera a que termine con una marca verde.
8) Abre la ejecución terminada, baja hasta Artifacts y descarga “Psicologia-Oscura-APK”.
9) Extrae el ZIP descargado. Encontrarás app-debug.apk. Tócala para instalarla. Android puede pedir permiso para instalar aplicaciones desde Chrome o Archivos; autorízalo solo para esa app si confías en el archivo que compilaste.

La compilación ocurre en los servidores de GitHub; el celular solo se usa para subir el proyecto y descargar el APK. La APK abre el juego desde archivos locales y no necesita Internet para jugar.
