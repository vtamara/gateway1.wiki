Dado que no es posible desarrollar aplicaciones para Android en OpenBSD/adJ hemos probado Android Studio Cloud que opera en chrome y que se explica en: https://developer.android.com/studio/preview/android-studio-cloud

* Iniciamos el navegador con WASM habilitado
* Corre en un VNC que resulta relativamente rápido y muy usable en el navegador
* La instancia remota es un contenedor Docker corriendo Ubuntu 24.04.2 en Intel(R) Xeon(R) CPU @ 2.20GHz de 8 cores, con 64G en RAM. Un disco de 46G (26G libres) para el sistema y otro de 196G (187G libres) en directorio /home para el proyecto. Usa gnome. `sudo` opera sin clave. Antes de instalar paquetes debe ejecutar  `sudo apt install`
* El Android Studio que empleamos es versión Meerkat (2024.3.1)  Runtime version: 21.0.5+-13047016-b750.29 amd64, OpenJDK 17.0.14
* En la instancia remota tuvimos que autenticarnos con la cuenta de Google mediante un navegador
* Para usar github en la instancia remota tuvimos que autenticarnos mediante el navegador. Tuvimos que dar autorización para que jetbrains tuviera acceso de lectura a todos los repositorios públicos y privados

Lo que si resulta posible es:
1. Hacer pevisualización de de cada componente que se desarrolla siempre que se use @Composable y @Preview
2. Ejecutar en el emulador --que es un poco lento corriendo sobre qemu, pero opera.
3. Depurar el programa que se ejecuta en el emulador
4. Seguir los tutoriales comenzando con https://developer.android.com/get-started/overview
5. Generar APK con `Build`->`Generate Bundles or APKs` el cual queda en `/home/user/proyecto/app/build/outputs/apk/debug/app-debug.apk` y que puede agregarse al git y después descargarse desde el celular.


Conclusiones

* Empleando Android Studio Cloud es posible desarrollar aplicaciones para Android desde adJ/OpenBSD 7.6
* Aunque el IDE facilita agregar librerías y dependencias, esta parte nos ha parecido compleja en general al desarrollar para Android. Nos ha ocurrido que el analizador de sintaxis presenta errores que no existen y que sólo vuelve a operar normal reseteando la instancia virtual.
* Es muy positiva la depuración del proyecto corriendo en el emulador
* La posibilidad de previsualizar componentes a medida que se desarrolla hace más rápido el desarrollo pero opera más que en hardware emulado o real --toca parar a probar en ambos en todo caso.
