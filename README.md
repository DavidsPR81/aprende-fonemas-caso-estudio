# Aprende Fonemas · Caso de estudio

Hice **Aprende Fonemas** para que niños de 3 a 7 años practiquen los sonidos del español antes de aprender a leer. Quería que pudieran jugar con consignas habladas y dibujos claros, sin anuncios ni cuentas, y que una partida corta también tuviera sentido para la familia o el aula.

[Google Play](https://play.google.com/store/apps/details?id=com.davidspr81.aprendefonemas) · [Web](https://aprendefonemas.netlify.app/) · [Política de privacidad](https://aprendefonemas.netlify.app/privacidad) · [Caso de uso de 1.2.0](CASO_USO_V1.2.0.md)

El código de la app está en mi [repositorio privado](https://github.com/DavidsPR81/aprende-fonemas). Aquí cuento cómo fui construyendo el producto y qué aprendí; no publico el código, los audios ni las ilustraciones.

## Qué hice

La app tiene doce niveles que van desde reconocer sonidos y letras hasta leer frases sencillas. Cada partida dura unos cinco minutos y reúne siete ejercicios. El niño escucha, elige y recibe una respuesta amable; no necesita aprender una mecánica distinta en cada nivel.

| Niveles | Contenido | Acceso |
|---|---|---|
| 1–4 | Sonidos, letras, dibujos, palabras y sonido inicial | Gratis |
| 5–8 | Sílabas, letra final y rimas | Premium; el nivel 5 se puede probar una vez gratis |
| 9–12 | Unir sonidos, completar letras y leer frases | Premium |

Elegí el español de España desde el principio: trabajo /θ/, B y V como el mismo sonido y H muda. Quería que los ejemplos y audios encajaran con la pronunciación que oye el niño.

## Más formas de practicar en la versión 1.2

En la 1.2 añadí cuatro accesos independientes a Minijuegos. La idea era que el niño pudiera practicar a su ritmo además de seguir los niveles:

- **Abecedario:** 27 letras, sus sonidos, dibujos y palabras con sílabas de colores.
- **Pizarra de trazo:** letras mayúsculas y minúsculas para recorrer con el dedo, sin puntuación.
- **Memoria de letras:** parejas de letra y dibujo, con el sonido asociado.
- **Letra del día:** una letra, una palabra y una invitación a buscar otro ejemplo en casa. Dentro de esta actividad está el **Reto sin pantalla**, para jugar con objetos cotidianos sin usar el móvil. No es un quinto acceso del menú.

También incorporé el Álbum explorable con las 27 letras. El progreso marca cuáles ha practicado el niño. En la 1.1 había añadido Partida de hoy, semana de la estrella, tutorial con dibujos, primer ejercicio guiado, guía para familias, prueba del nivel 5 y recordatorio local opcional.

## Capturas de la app

Estas dos capturas muestran los cambios de 1.2.0. Los PNG se conservan a **1080 × 1920 px**; los presento al mismo ancho para que se compare Inicio con el hub de Minijuegos.

<table>
  <tr>
    <td align="center" valign="top">
      <a href="capturas/08_inicio_minijuegos_v1.2.png"><img src="capturas/08_inicio_minijuegos_v1.2.png" alt="Inicio con el nuevo acceso a Minijuegos" width="260"></a>
      <br><sub><strong>Inicio</strong><br>El nuevo acceso a Minijuegos</sub>
    </td>
    <td align="center" valign="top">
      <a href="capturas/09_hub_minijuegos_v1.2.png"><img src="capturas/09_hub_minijuegos_v1.2.png" alt="Hub con cuatro minijuegos" width="260"></a>
      <br><sub><strong>Minijuegos</strong><br>Abecedario · Pizarra · Memoria · Letra del día</sub>
    </td>
  </tr>
</table>

El [caso de uso de la 1.2.0](CASO_USO_V1.2.0.md) describe el recorrido completo y qué hace cada actividad.

## Por qué tomé estas decisiones

### Para que el niño pueda empezar y volver

Al mirar Play Console en octubre de 2026 vi que muchas personas instalaban la app, pero una parte no llegaba a abrirla y casi nadie volvía a la semana. No quise responder a eso con más avisos ni con una racha que castigara los descansos. En la 1.1 puse el botón de continuar en Inicio, añadí un repaso corto y convertí los días jugados en una semana de estrellas.

### Para que la persona adulta entienda la app

Añadí una guía para familias y una puerta para adultos antes de comprar, restaurar Premium o acceder a ciertas acciones. Así el niño puede centrarse en la actividad y el adulto encuentra la información y los controles donde los necesita.

### Para cuidar los datos

No quería que jugar dependiera de una cuenta o de un servidor. El contenido y el audio están en la app; el progreso se guarda localmente. No añadí anuncios ni analítica. El recordatorio de la 1.1 también se programa en el propio dispositivo y lo activa un adulto desde Ajustes.

## Qué dicen los datos

Esta fue la comparación que hice con Play Console. Los periodos no son idénticos y las ventanas se solapan; por eso la tomo como orientación y no como prueba de que una función concreta causara el cambio.

| Indicador | Base · 90 días a 12 oct 2026, v1.0 | Seguimiento · 6 meses a 23 dic 2026, v1.1 |
|---|---:|---:|
| Instalaciones / adquisiciones de dispositivos | 96 | 384 |
| Primeros accesos | 58 (60,4 %) | 274 (71,4 %) |
| Dispositivos activos al mes | 56 | 142 |
| Retención a 7 días | 1 | 26 |

Dentro de cada periodo aumentó la proporción de instalaciones que llegaron a abrir la app. También subieron los dispositivos activos al mes y la retención a siete días. Las métricas de impresiones de ambos informes no son equivalentes, así que no las comparo entre sí.

## Cómo está hecha

| Parte | Tecnología o decisión |
|---|---|
| App | React Native 0.86.3 · Expo SDK 57 · React 19.2 · Nueva Arquitectura |
| Audio | `expo-audio` con caché local de MP3 |
| Compras | `expo-iap` 6.1.1 · Google Play Billing 9.1 |
| Recordatorio | Módulo nativo Kotlin / Swift y notificaciones locales, sin Firebase |
| Datos | Guardado local; sin backend |
| Pruebas | Jest para lógica, compras, progreso y estructura del contenido |
| Web | HTML, CSS y JavaScript estáticos en Netlify |
| Distribución | EAS Build para Android |

En la 1.0 tuve que mantener un parche para la integración de Play Billing. En la 1.1 pasé a `expo-iap`; también cambié `expo-av` por `expo-audio` y añadí caché para que el audio estuviera listo con más rapidez.

## Lo que queda para la siguiente versión

La 1.2.0 está subida a Play Console como Android `versionCode 25`. Play todavía muestra dos recomendaciones: llamadas obsoletas de barras del sistema dentro de React Native y Material, y optimización R8 asociada a AGP 9. Aunque la configuración activa minificación y reducción de recursos, el aviso sigue ahí; edge-to-edge tampoco elimina las llamadas de las dependencias.

Dejé esas dos tareas como requisito para cerrar `versionCode 26`. La guía está en el [repositorio privado](https://github.com/DavidsPR81/aprende-fonemas/blob/feature/v1.2.0-extras/AprendeFonemasApp/docs/GUIA_MEJORAS.md). Daré el trabajo por cerrado cuando el AAB de prueba ya no muestre esos avisos en Play Console.

## La web

También actualicé la [web del producto](https://aprendefonemas.netlify.app/) para explicar cómo se juega, presentar los niveles y los cuatro minijuegos, mostrar capturas y una demo, y enlazar la política de privacidad y Google Play. Revisé sus metadatos, sitemap y datos estructurados.

<p align="center"><a href="web-portada.png"><img src="web-portada.png" alt="Captura de la web de Aprende Fonemas en escritorio" width="760"></a></p>
<p align="center"><sub>Portada en escritorio · <a href="web-movil.png">captura en móvil</a></sub></p>

## Lo que aprendí

- En una app infantil, la primera partida y la explicación para las familias importan tanto como el contenido.
- Para hablar de retención tengo que comparar periodos con cuidado y no atribuir un cambio a una sola función.
- Subir Expo o activar una opción de Gradle no demuestra que Play haya dejado de detectar una API: tengo que revisar el AAB que se sube.
- En una app educativa también hay que probar los ejercicios y los ejemplos, no solo el código que los muestra.

## Enlaces

- [Google Play](https://play.google.com/store/apps/details?id=com.davidspr81.aprendefonemas)
- [Web](https://aprendefonemas.netlify.app/)
- [Política de privacidad](https://aprendefonemas.netlify.app/privacidad)
- [Repositorio privado](https://github.com/DavidsPR81/aprende-fonemas)
- [Caso de uso 1.2.0](CASO_USO_V1.2.0.md)

## Autor

**David Pérez Rodríguez** · Full Stack Developer Junior

[Portfolio](https://david-miportfolio.netlify.app/) · [LinkedIn](https://es.linkedin.com/in/perezrodriguezdavid) · [GitHub](https://github.com/DavidsPR81) · [Contacto](mailto:aprendefonemas@gmail.com)