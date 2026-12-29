# Aprende Fonemas · Caso de estudio

**Producto Android para practicar conciencia fonológica jugando.** Diseñado y desarrollado por David Pérez Rodríguez para niños de 3 a 7 años y las personas adultas que los acompañan.

[Google Play](https://play.google.com/store/apps/details?id=com.davidspr81.aprendefonemas) · [Web del producto](https://aprendefonemas.netlify.app/) · [Política de privacidad](https://aprendefonemas.netlify.app/privacidad) · [Caso de uso 1.2.0](CASO_USO_V1.2.0.md)

> El código, los audios y las ilustraciones de la app se mantienen en el [repositorio privado](https://github.com/DavidsPR81/aprende-fonemas). Este repositorio público documenta el producto, las decisiones de diseño y su evolución.

## Ficha del producto

| | |
|---|---|
| **Público** | Niños de 3–7 años; familias, docentes y logopedas como apoyo lúdico |
| **Plataforma** | Android · móvil y tablet · orientación vertical y horizontal |
| **Recorrido** | 12 niveles progresivos · 7 ejercicios por sesión · unos 5 minutos |
| **Idiomas y pronunciación** | Español de España: /θ/, B y V con el mismo sonido, H muda |
| **Privacidad** | Sin cuenta, anuncios, analítica ni conexión necesaria para jugar |
| **Modelo** | Niveles 1–4 y minijuegos gratis; niveles 5–12 mediante compra única Premium |
| **Estado de 1.2.0** | Subida a Play Console como Android `versionCode 25` |

## La experiencia

### Recorrido por niveles

| Niveles | Aprendizaje | Acceso |
|---|---|---|
| 1–4 | Reconocer letras, dibujos y palabras; identificar el sonido inicial | Gratis |
| 5–8 | Contar sílabas, encontrar la sílaba inicial, identificar la letra final y rimar | Premium; el nivel 5 ofrece una partida de prueba |
| 9–12 | Unir sonidos, completar letras y leer frases sencillas | Premium |

La mecánica se mantiene estable: el niño escucha una consigna, elige una respuesta y recibe feedback positivo. Las actividades de práctica libre amplían ese recorrido sin sustituir los niveles.

### Cuatro minijuegos

- **Abecedario:** explora las 27 letras, sus sonidos, dibujos y palabras con sílabas de colores.
- **Pizarra de trazo:** practica letras mayúsculas y minúsculas con el dedo, sin puntuación.
- **Memoria de letras:** empareja letras con dibujos y escucha el sonido asociado.
- **Letra del día:** escucha una letra, conoce una palabra y busca otra que empiece por ella. Dentro de esta actividad hay un **Reto sin pantalla** para jugar en familia; no es un quinto acceso del menú.

La app también incorpora Partida de hoy, semana de la estrella, tutorial ilustrado, primer ejercicio guiado, guía para familias, álbum de letras y recordatorio local opcional.

## Capturas de la versión 1.2.0

Las capturas originales tienen **1080 × 1920 px**. Se muestran al mismo ancho para facilitar la comparación; al abrir cada imagen se conserva el PNG original.

<table>
  <tr>
    <td align="center" valign="top">
      <a href="capturas/08_inicio_minijuegos_v1.2.png"><img src="capturas/08_inicio_minijuegos_v1.2.png" alt="Inicio de la app con el nuevo acceso a Minijuegos" width="260"></a>
      <br><sub><strong>Inicio</strong><br>Acceso visible a Minijuegos</sub>
    </td>
    <td align="center" valign="top">
      <a href="capturas/09_hub_minijuegos_v1.2.png"><img src="capturas/09_hub_minijuegos_v1.2.png" alt="Pantalla Minijuegos con los cuatro accesos" width="260"></a>
      <br><sub><strong>Minijuegos</strong><br>Abecedario · Pizarra · Memoria · Letra del día</sub>
    </td>
  </tr>
</table>

La [web de producto](https://aprendefonemas.netlify.app/) también incluye capturas y una demo de la app.

## Decisiones de producto y privacidad

### Una partida corta y predecible

Los doce niveles avanzan desde el reconocimiento de sonidos hasta la lectura inicial. Siete ejercicios por sesión hacen que cada partida tenga un principio y un final claros. Tutorial y primer reto guiado acompañan la primera entrada; la guía para familias explica qué practica cada nivel.

### Repetir y volver sin penalizar

La Partida de hoy mezcla siete retos de los niveles ya completados. La semana de la estrella celebra los días jugados, pero no penaliza los descansos. El progreso y el álbum se guardan en el dispositivo.

### Diseñada para menores

- El juego no requiere cuenta y funciona sin conexión.
- No hay anuncios ni SDK de analítica.
- La compra y la restauración de Premium están detrás de una puerta para adultos.
- El recordatorio es opcional, local y se configura desde Ajustes por un adulto.
- La app tiene política de privacidad pública enlazada desde Google Play.

## Evolución del producto

### Versión 1.1 · facilitar el inicio y la vuelta

La primera apertura y la retención eran los principales problemas detectados en los datos de Play Console. La 1.1 añadió un inicio con continuación directa, Partida de hoy, semana de la estrella, tutorial con dibujos, guía para familias, prueba del nivel 5 y recordatorio local.

**Datos históricos de Play Console** (periodos indicados en la tabla; son dispositivos y no deben leerse como una prueba causal de que una función concreta produjo el cambio):

| Indicador | Base · 90 días a 12 oct 2026, v1.0 | Seguimiento · 6 meses a 23 dic 2026, v1.1 |
|---|---:|---:|
| Adquisiciones / instalaciones de dispositivos | 96 | 384 |
| Primeros accesos | 58 (60,4 % de 96) | 274 (71,4 % de 384) |
| Dispositivos activos al mes | 56 | 142 |
| Retención a 7 días | 1 | 26 |

La ventana de seis meses se solapa con la base de octubre y los nombres de algunas métricas de Play Console difieren. La comparación es orientativa: se contrastan proporciones dentro de cada periodo y valores de uso, no impresiones entre periodos.

### Versión 1.2 · más formas de practicar

La 1.2 amplía la práctica con cuatro minijuegos independientes y una propuesta cotidiana dentro de Letra del día. Añade el Álbum explorable con las 27 letras y sus dibujos, y mantiene una partida de prueba del nivel 5.

El detalle de actores, recorridos, acceso, compra y resultados esperados está en el [caso de uso 1.2.0](CASO_USO_V1.2.0.md).

## Implementación

| Área | Decisión |
|---|---|
| App | React Native 0.86.3 · Expo SDK 57 · React 19.2 · Nueva Arquitectura |
| Audio | `expo-audio` y caché local de MP3 |
| Compras | `expo-iap` 6.1.1 · Google Play Billing 9.1 |
| Recordatorio | Módulo nativo Kotlin / Swift y notificaciones locales; sin Firebase |
| Datos | Almacenamiento en el dispositivo; sin backend |
| Calidad | Jest; pruebas de dominio, compras, progreso y estructura del contenido |
| Web | HTML, CSS y JavaScript estáticos desplegados en Netlify |
| Builds | EAS Build para Android |

### Estado técnico de Android

El AAB `versionCode 25` subido a Play Console todavía muestra dos recomendaciones: llamadas obsoletas de barras del sistema dentro de React Native y Material; y optimización R8 que Play asocia con AGP 9. La configuración actual activa minificación y reducción de recursos, pero eso no ha cerrado el aviso de optimización. Edge-to-edge tampoco elimina las llamadas de las dependencias.

Ambos puntos están registrados como requisito obligatorio de salida para `versionCode 26` en la [guía del repositorio privado](https://github.com/DavidsPR81/aprende-fonemas/blob/feature/v1.2.0-extras/AprendeFonemasApp/docs/GUIA_MEJORAS.md). La resolución queda pendiente hasta comprobar el análisis de Play del AAB de la siguiente versión.

## Web del producto

La web explica cómo funciona el juego, quién puede usarlo, los niveles, los minijuegos y la privacidad; incluye capturas, demo y acceso a Google Play. Se publicó en Netlify y se revisaron metadatos, datos estructurados, sitemap y enlaces a redes.

<p align="center"><a href="web-portada.png"><img src="web-portada.png" alt="Vista de escritorio de la web de Aprende Fonemas" width="760"></a></p>
<p align="center"><sub>Portada de la web del producto · <a href="web-movil.png">ver captura móvil</a></sub></p>

## Aprendizajes

- En productos infantiles, reducir fricción y dar contexto a las personas adultas forma parte del diseño del producto.
- Los cambios de retención deben medirse con ventanas y definiciones de métricas comparables.
- Una actualización de SDK no basta para declarar resueltas las recomendaciones de Play: hay que inspeccionar el AAB y confirmar el análisis de la tienda.
- Las pruebas de contenido pedagógico protegen la experiencia tanto como las pruebas del código.

## Enlaces

- [Google Play](https://play.google.com/store/apps/details?id=com.davidspr81.aprendefonemas)
- [Web](https://aprendefonemas.netlify.app/)
- [Política de privacidad](https://aprendefonemas.netlify.app/privacidad)
- [Repositorio privado de la app](https://github.com/DavidsPR81/aprende-fonemas)
- [Caso de uso 1.2.0](CASO_USO_V1.2.0.md)

## Autor

**David Pérez Rodríguez** · Full Stack Developer Junior

[Portfolio](https://david-miportfolio.netlify.app/) · [LinkedIn](https://es.linkedin.com/in/perezrodriguezdavid) · [GitHub](https://github.com/DavidsPR81) · [Contacto](mailto:aprendefonemas@gmail.com)

© Aprende Fonemas · Caso de estudio de portfolio. El código y los recursos de la app no se distribuyen en este repositorio.