Dado que no es posible desarrollar aplicaciones para android de manera nativa en OpenBSD/adJ hemos probado Android Studio Cloud que se explica en: https://developer.android.com/studio/preview/android-studio-cloud

* Iniciamos el navegador con WASM habilitado
* En la instancia remota tuvimos que autenticarnos con la cuenta de google
* Para poder compartir código entre la nube y el equipo local lo que hemos encontrado hasta el momento es mediant github. En la instancia remota tuvimos que dar autorización para qu jetbrains tuviera acceso de lectura a todos los repositorios públicos y privados

Lo que si resulta posible es:
1. Hacer preview de lo que se está desarrollando siempre que se use @Composable y @Preview
2. Ejecutar en el emulador --que es lento
3. Seguir los tutoriales comenzando con https://developer.android.com/get-started/overview

La posibilidad de hacer preview de kotlin y compose hace muy rápido el desarroll