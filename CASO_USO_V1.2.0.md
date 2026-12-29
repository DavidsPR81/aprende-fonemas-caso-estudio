# Caso de uso — Aprende Fonemas 1.2.0

**Estado documentado:** versión 1.2.0 subida a Play Console, Android `versionCode 25`. Este caso describe la funcionalidad incluida; las recomendaciones técnicas que Play Console aún muestra para Android se registran como trabajo obligatorio de la versión siguiente (`versionCode 26`) en [guía de mejoras del repositorio privado](https://github.com/DavidsPR81/aprende-fonemas/blob/feature/v1.2.0-extras/AprendeFonemasApp/docs/GUIA_MEJORAS.md).

## Objetivo

Un niño de 3 a 7 años practica sonidos, letras y palabras con partidas cortas. Una persona adulta
acompaña cuando hace falta, observa el progreso y puede proponer actividades fuera de la pantalla.

## Actores

- **Niño o niña:** escucha, elige, juega y practica trazos.
- **Adulto acompañante:** ayuda con el primer uso y gestiona funciones de adulto, como Premium.

## Recorrido principal

1. **Abrir y orientarse.** El niño llega a Inicio. El tutorial ilustrado explica cómo escuchar y
   responder; el primer ejercicio puede hacerse guiado.
2. **Elegir una partida.** Puede continuar con un nivel disponible o iniciar la Partida de hoy, un
   repaso de siete retos basado en niveles ya completados.
3. **Practicar.** En cada reto escucha un sonido, una palabra o una consigna y toca una respuesta.
   La app da feedback amable y, al terminar el nivel, muestra estrellas y letras practicadas.
4. **Explorar Minijuegos.** Puede jugar al Memory de letras, que empareja letras con dibujos, o
   usar la pizarra para trazar las 27 letras.
5. **Llevar el juego a casa.** En Letra del día escucha una letra, conoce una palabra y recibe una
   idea para buscar algo que empiece por ella. El reto sin pantalla invita a jugar oralmente en
   familia sin usar el dispositivo durante la actividad.
6. **Consultar el progreso.** En Progreso, el adulto puede ver niveles y estrellas. El álbum
   muestra las 27 letras y colorea las ya practicadas.

## Acceso y compra

- Los niveles 1–4 son gratuitos. El nivel 5 tiene una partida de prueba gratuita si no hay Premium.
- Los niveles 5–12 y el contenido Premium se desbloquean con una compra única de 2,99 € en Google
  Play.
- Antes de comprar o restaurar una compra, la app presenta una puerta para adultos.
- El uso normal funciona sin conexión y no requiere registro ni publicidad.

## Resultado esperado

El niño completa una actividad breve y comprensible, puede repetir o cambiar de formato y ve su
progreso sin penalizaciones por faltar un día. El adulto dispone de una forma clara de acompañar y
de propuestas sencillas para continuar la práctica en casa.

## Recorridos de minijuegos

Los cuatro accesos que aparecen en la pantalla Minijuegos son actividades separadas:

| Minijuego | Qué hace el niño | Propósito de uso |
|---|---|---|
| **Abecedario (27 letras)** | Explora letras, escucha sus sonidos y relaciona cada una con dibujos y palabras con sílabas de colores. | Familiarizarse con letras y sonidos a su ritmo. |
| **Pizarra de trazo** | Traza las letras mayúsculas y minúsculas con el dedo. | Practicar el recorrido gráfico sin puntuación. |
| **Memoria de letras** | Encuentra parejas de letra y dibujo y escucha el sonido asociado. | Reforzar la asociación entre grafía, imagen y sonido. |
| **Letra del día** | Escucha la letra del día, conoce una palabra y recibe una propuesta para buscar en casa otra que empiece por ella. | Conectar la práctica breve de la app con el entorno cotidiano. |

El **Reto sin pantalla** es una propuesta integrada en **Letra del día**, no un quinto minijuego ni un acceso independiente. La **Partida de hoy** es un repaso de niveles completados, no forma parte del hub de Minijuegos.

### Capturas de la app

Capturas reales de la app, guardadas a **1080 × 1920 px**. La vista se ajusta al mismo ancho; al abrir cada imagen se conserva el PNG original.

<table>
  <tr>
    <td align="center" valign="top">
      <a href="capturas/08_inicio_minijuegos_v1.2.png"><img src="capturas/08_inicio_minijuegos_v1.2.png" alt="Inicio con el nuevo acceso a Minijuegos" width="260"></a>
      <br><sub><strong>Inicio</strong><br>Acceso nuevo a Minijuegos</sub>
    </td>
    <td align="center" valign="top">
      <a href="capturas/09_hub_minijuegos_v1.2.png"><img src="capturas/09_hub_minijuegos_v1.2.png" alt="Hub con cuatro minijuegos" width="260"></a>
      <br><sub><strong>Minijuegos</strong><br>Abecedario · Pizarra · Memoria · Letra del día</sub>
    </td>
  </tr>
</table>

## Alcance funcional documentado

Este caso de uso refleja las funciones presentes en el código de la versión 1.2.0 subida a Play Console como
`app.json` (`versionCode` Android 25). No describe un estado de publicación en Google Play.
