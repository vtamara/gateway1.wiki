Dado que no es posible desarrollar aplicaciones para Android de manera nativa en OpenBSD/adJ hemos probado Android Studio Cloud que opera en chrome y que se explica en: https://developer.android.com/studio/preview/android-studio-cloud

* Iniciamos el navegador con WASM habilitado
* Corre en un VNC que resulta relativamente rápido y muy usable en el navegador
* La instancia remota es un contenedor Docker corriendo Ubuntu 24.04.2 en Intel(R) Xeon(R) CPU @ 2.20GHz de 8 cores, con 64G en RAM. Un disco de 46G (26G libres) para el sistema y otro de 196G (187G libres) en directorio /home para el proyecto. Usa gnome. `sudo` opera sin clave. Antes de instalar paquetes debe ejecutar  `sudo apt install`
* En la instancia remota tuvimos que autenticarnos con la cuenta de google mediante un navegador
* Para usar github en la instancia remota tuvimos que autenticarnos mediante el navegador. Tuvimos que dar autorización para que jetbrains tuviera acceso de lectura a todos los repositorios públicos y privados

Lo que si resulta posible es:
1. Hacer preview de lo que se está desarrollando siempre que se use @Composable y @Preview
2. Ejecutar en el emulador --que es un poco lento corriendo sobre qemu, pero opera.
3. Seguir los tutoriales comenzando con https://developer.android.com/get-started/overview
4. Generar APK con `Build`->`Generate Bundles or APKs` el cual queda en 

La posibilidad de hacer preview de kotlin y compose hace muy rápido el desarroll