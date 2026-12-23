# Aprende Fonemas · Caso de estudio

Caso práctico sobre **Aprende Fonemas**, una app Android de conciencia fonológica para niños de 3 a 7 años, publicada en [Google Play](https://play.google.com/store/apps/details?id=com.davidspr81.aprendefonemas), con su web de producto en [aprendefonemas.netlify.app](https://aprendefonemas.netlify.app/).

> **El código fuente es privado.** Este repositorio no contiene código, ilustraciones ni audios de la app. Documenta el producto y las decisiones técnicas que se tomaron para construirlo y publicarlo. Todos los datos que aparecen se pueden contrastar con la ficha de Google Play, la web o el repositorio privado.

![Inicio de escritorio de aprendefonemas.netlify.app: cabecera con Cómo funciona, Novedades, Así es la app, Niveles, Premium, Más y botón Descargar en Google Play; eyebrow Aprende Fonemas, titular Aprende a leer jugando, botones Disponible en Google Play y Contactar, chips Sin anuncios / Offline / 3–7 años / 7 ejercicios / sesión y un móvil con la mascota estrella](web-portada.png)

---

## Contenido

1. [El producto](#el-producto)
2. [Punto de partida](#punto-de-partida)
3. [Enfoque pedagógico](#enfoque-pedagógico)
4. [Decisiones técnicas](#decisiones-técnicas)
5. [La web](#la-web)
6. [Stack](#stack)
7. [Resultados verificables](#resultados-verificables)
8. [Versión 1.1: que vuelvan](#versión-11-que-vuelvan)
9. [Lo aprendido](#lo-aprendido)
10. [Autor](#autor)

---

## El producto

Aprende Fonemas ayuda a niños de 3 a 7 años a trabajar la conciencia fonológica antes de leer: escuchar sonidos, relacionar letras e imágenes, contar sílabas, rimar, unir fonemas y leer primeras frases.

- **Para quién:** familias, docentes de educación infantil y logopedas (como apoyo lúdico, sin sustituir la intervención profesional).
- **Cómo se usa:** sesiones de unos 5 minutos (7 ejercicios), consignas habladas, tarjetas grandes y hasta 3 estrellas por nivel. Hay una pantalla de progreso pensada para el adulto.
- **Idioma:** español de España, con sus particularidades fonéticas: /θ/ (ceceo), B y V con el mismo sonido y H muda.
- **Modelo:** freemium. Niveles 1–4 gratis con 10 letras (A, E, I, O, U, P, M, L, S, T). Una compra única de 3,99 € desbloquea las 27 letras del abecedario (RAE) y los niveles 5–12. Sin suscripción y sin anuncios.

---

## Punto de partida

Las apps infantiles de lectura suelen compartir varios problemas:

- **Publicidad y compras insistentes** dentro de la experiencia del niño.
- **Registro de cuentas y datos en la nube**, algo delicado cuando el usuario es menor.
- **Necesidad de conexión** para jugar, lo que complica su uso en el aula.
- **Contenido pensado para otras variantes del español**, que no respeta la pronunciación peninsular.

El objetivo fue una app que funcione sin conexión, no recoja datos, tenga un precio claro y trabaje la fonología del español de España de forma progresiva.

---

## Enfoque pedagógico

Los 12 niveles van del sonido aislado a la frase, aumentando la dificultad paso a paso:

| Nivel | Ejercicio | Acceso |
|------:|-----------|--------|
| 1 | Escucha y elige la letra | Gratis |
| 2 | Escucha y elige el dibujo | Gratis |
| 3 | Escucha y elige la palabra | Gratis |
| 4 | ¿Con qué letra empieza? | Gratis |
| 5 | ¿Cuántas sílabas tiene? | Premium |
| 6 | ¿Con qué sílaba empieza? | Premium |
| 7 | ¿Con qué letra termina? | Premium |
| 8 | Palabras que riman | Premium |
| 9 | Junta los sonidos | Premium |
| 10 | ¿Qué letra falta al final? | Premium |
| 11 | ¿Qué letra falta en medio? | Premium |
| 12 | Lee la frase y elige el dibujo | Premium |

En resumen: primero se reconocen sonidos y letras (1–4), luego se trabaja la sílaba y la rima (5–8), después la fusión y la posición de los fonemas dentro de la palabra (9–11) y, al final, la lectura de frases sencillas (12). El mecanismo es siempre el mismo: **escucha, elige y gana estrellas**, así el niño no tiene que aprender reglas nuevas en cada nivel.

---

## Decisiones técnicas

### Offline y privacidad infantil

- Todo el contenido y el audio van dentro de la app: se juega sin conexión. Solo hace falta internet para comprar Premium.
- Sin registro, sin perfiles en la nube, sin publicidad y sin analítica. El progreso se guarda en el dispositivo (y en la copia de seguridad de Android, si está activada).
- En la sección de seguridad de datos de Google Play figura «No se recogen datos» y «No se comparten datos con terceros».

### Compra única y control parental

- Un único producto de compra (`premium_unlock`), sin suscripciones, integrado con Google Play Billing.
- Antes de iniciar la compra aparece una **puerta para adultos**, para que el niño no llegue al pago por accidente.
- En la versión 1.0 la integración de pagos usaba `react-native-iap` 12 con un parche propio y un plugin de configuración de Expo para el permiso de facturación de Play. En la 1.1 se sustituye por `expo-iap` 6.1.1 (Google Play Billing 9.1), sin parches.
- La lógica de Premium y la distribución de las pantallas Premium tienen pruebas automatizadas propias.

### Cumplimiento de la Política de Familias de Google Play

- La ficha de Google Play muestra el **compromiso con el cumplimiento de la Política de Familias de Play**.
- Las decisiones anteriores (sin anuncios, sin datos, puerta para adultos) son las que hacen posible ese encaje en una app dirigida a menores.

### Calidad del contenido con tests

- Los tests con Jest no solo comprueban código: revisan la **calidad del contenido pedagógico** (que los ejercicios de cada nivel estén bien formados y sean coherentes con lo que pide el nivel).
- Hay además pruebas del núcleo de la app, del servicio de Premium, de la disposición de las pantallas Premium y de la migración del progreso guardado entre versiones, para que una actualización no borre los avances del niño.

### Audio

- La app se basa en escuchar antes de tocar: un botón grande reproduce el sonido, la palabra o la frase, y después el niño elige.
- Los fonemas aislados están pensados para el español de España (/θ/, B=V, H muda).
- Los audios y las ilustraciones son contenido propio del producto y no se publican.

### Builds y publicación

- Builds de Android generadas con **EAS Build** (Expo Application Services).
- Publicada en Google Play con soporte para móvil y tablet, en vertical y horizontal.
- Política de privacidad pública, enlazada desde la ficha de la tienda.

---

## La web

[aprendefonemas.netlify.app](https://aprendefonemas.netlify.app/) es una web estática alojada en Netlify que:

- explica qué es la app, cómo funciona (escucha, elige, gana estrellas) y para quién es (familias, docentes, logopedas);
- presenta las novedades de la versión 1.1 en la sección «Novedades»;
- muestra la app con capturas («Así es la app») y un vídeo demo («Mírala en acción»);
- muestra los 12 niveles y qué incluye Premium, con el precio claro;
- responde preguntas frecuentes (conexión, datos del niño, edad);
- aloja la [política de privacidad](https://aprendefonemas.netlify.app/privacidad) que exige Google Play;
- enlaza a la ficha de Google Play, al contacto (aprendefonemas@gmail.com) y a las redes sociales de la marca.

En diciembre de 2026 se revisó su posicionamiento: título y descripción, URL canónica, tarjetas para compartir en redes, datos estructurados que relacionan la web con la app de Google Play y con sus redes, sitemap con sus dos páginas y robots.txt. También se pasaron las imágenes a WebP y se cargan las fuentes sin bloquear el contenido. La web está dada de alta en Google Search Console con su sitemap.

<p align="center"><img src="web-movil.png" alt="Mismo hero en móvil de aprendefonemas.netlify.app: eyebrow Aprende Fonemas, titular Aprende a leer jugando, botones Disponible en Google Play y Contactar, chips Sin anuncios / Offline / 3–7 años / 7 ejercicios / sesión y móvil con la mascota estrella" width="280"></p>

> Las capturas de esta página corresponden al diseño actual de la web (24 de diciembre de 2026).

---

## Stack

| Área | Tecnología |
|---|---|
| App | v1.0: React Native 0.81.5, React 19.1, Expo SDK 54 · v1.1: React Native 0.86.3 (Nueva Arquitectura), React 19.2, Expo SDK 57 |
| Plataforma | Android (móvil y tablet) |
| Audio | v1.0: `expo-av` · v1.1: `expo-audio` con caché local de los MP3 |
| Pagos | v1.0: Google Play Billing con `react-native-iap` 12 (parcheado) · v1.1: `expo-iap` 6.1.1 (Billing 9.1) |
| Recordatorio (v1.1) | Módulo nativo propio (Kotlin y Swift), notificación local, sin Firebase |
| Datos | Almacenamiento local en el dispositivo, sin backend |
| Calidad | Jest (tests de lógica y de contenido pedagógico; 971 tests en la v1.1) |
| Builds | EAS Build · R8 activado en la v1.1 |
| Web | HTML y CSS estáticos en Netlify, con datos estructurados JSON-LD |

---

## Resultados verificables

- **Publicada en Google Play** como app con compras integradas; la versión 1.1 salió a producción el 5 de noviembre de 2026.
- **Seguridad de datos en Google Play:** no se recogen datos y no se comparten con terceros.
- **Compromiso con la Política de Familias de Play** visible en la ficha.
- **12 niveles** completos, 4 gratuitos y 8 Premium, con una compra única de 3,99 €.
- **Web de producto** rediseñada en noviembre de 2026, con las novedades de la 1.1, y revisada para buscadores en diciembre de 2026.
- **Web de producto y política de privacidad** públicas en Netlify.
- **Batería de tests** con Jest que incluye la validación del contenido pedagógico.
- Según el historial de git, la versión pública de revisión del código se preparó el 10 de septiembre de 2026; el desarrollo anterior está en un repositorio privado.

---

## Versión 1.1: que vuelvan

> **Estado (diciembre de 2026): en producción en Google Play la versión 1.1.0 (versionCode 23), publicada el 5 de noviembre de 2026.**

### El problema, con datos: antes y ahora

**Antes.** Datos de Play Console de los 90 días anteriores al 12 de octubre de 2026 (versión 1.0):

| Dato | Valor |
|---|---|
| Impresiones en la ficha | 2.240 |
| Instalaciones | 96 (50,86 % de quienes ven la ficha) |
| Primeras aperturas | 58 (**el 40 % instala y no abre la app**) |
| Usuarios activos al mes | 56 |
| Retención a 7 días | **1 dispositivo** |

La ficha convertía bien. Lo que fallaba era **la primera apertura** y, sobre todo, **la vuelta**: casi nadie jugaba una segunda semana.

**Ahora.** Datos de Play Console, sección «Tu rendimiento en Play», de los últimos 6 meses a 23 de diciembre de 2026 (versión 1.1.0 en producción):

| Dato | Valor |
|---|---|
| Impresiones de dispositivos | 6,95 mil |
| Adquisiciones de dispositivos | 384 |
| Primeros accesos de dispositivos | 274 |
| Dispositivos activos al mes | 142 |
| Retención de dispositivos a 7 días | 26 |

**Evolución:**

| Indicador | Antes (versión 1.0, oct 2026) | Ahora (6 meses a 23 dic 2026) |
|---|---|---|
| Instalaciones que llegan a abrir la app | 58 de 96 · **60,4 %** | 274 de 384 · **71,4 %** |
| Instalan y no abren la app | 38 de 96 · 39,6 % | 110 de 384 · 28,6 % |
| Usuarios activos al mes | 56 | **142** |
| Retención a 7 días | **1 dispositivo** | **26 dispositivos** |

- **La primera apertura mejora:** ahora abren la app 7 de cada 10 dispositivos que la instalan, frente a 6 de cada 10 en octubre.
- **La vuelta mejora con claridad:** la retención a 7 días pasa de 1 a 26 dispositivos, y los dispositivos activos al mes pasan de 56 a 142 (unas 2,5 veces más).
- **Todavía hay margen:** casi 3 de cada 10 instalaciones siguen sin llegar a abrir la app, y la retención a 7 días sigue siendo baja respecto a las adquisiciones.

> **Cómo leer estas cifras.** Los datos actuales de Play Console cuentan **dispositivos**. Las «impresiones en la ficha» de octubre y las «impresiones de dispositivos» actuales no son la misma métrica, así que no se comparan entre sí ni se calcula con ellas una conversión. La ventana actual de 6 meses se solapa con la línea base de 90 días de octubre (incluye julio–octubre), así que la comparación es indicativa. Por eso la comparación se limita a proporciones dentro de cada periodo (primeros accesos sobre adquisiciones) y a los valores de uso y retención.

### Decisiones

Las decisiones de partida de la versión 1.1 siguen vigentes, y después de octubre se llevaron a la práctica en la app, en la web y en las redes.

- **Retención antes que captación.** En octubre la ficha convertía bien y el problema estaba en la primera apertura y en la vuelta. Por eso la 1.1 se centró en abrir la app, empezar rápido y volver al día siguiente, en lugar de buscar más instalaciones.
- **Sin anuncios y sin datos, también ahora.** Nada de analítica ni de SDK de terceros para medir: las métricas salen solo de Play Console. La sección de seguridad de datos sigue en «no se recogen datos».
- **Recordatorio local sin Firebase.** Un aviso push habitual necesita Firebase Cloud Messaging y un servicio externo, que encaja mal con la Política de Familias y con «no se recogen datos». Se hizo un módulo nativo propio que programa el aviso en el propio móvil: sin servidores, sin internet y sin alarmas exactas. Es opcional, viene apagado y lo activa un adulto; los únicos permisos nuevos son `POST_NOTIFICATIONS` y `RECEIVE_BOOT_COMPLETED`.
- **Motivar sin castigar.** La racha se cuenta como «semana de la estrella»: un día sin jugar no muestra nada negativo.
- **Una web a la altura de la app.** En noviembre de 2026 se rediseñó la web con un aspecto más cercano al de la app y se añadieron las novedades de la 1.1, capturas de la app y un vídeo demo, para que familias y docentes vean cómo se juega antes de instalarla.
- **Que la web y las redes se encuentren.** En diciembre de 2026 se revisó el posicionamiento de la web (metadatos, datos estructurados que la relacionan con la app de Google Play y con sus redes, sitemap) y se añadieron en el pie los enlaces a Facebook, Instagram, TikTok y YouTube. Así la web lleva a las redes y las redes pueden llevar a la web.

### Lo implementado

- **Empezar con un toque:** Inicio con «Continuar · Nivel X», o «¡A repasar!» cuando no queda ningún nivel por hacer; pantalla de carga más corta.
- **Partida de hoy:** repaso corto de 7 retos que mezcla los niveles completados.
- **La semana de la estrella** (de lunes a domingo, en Progreso) y celebraciones a los 3, 5 y 7 días seguidos.
- **Tutorial nuevo** de 5 pasos con dibujos y **primer ejercicio guiado** con una mano que señala.
- **Guía para familias** en Ajustes y, al terminar una partida, una frase para el adulto con las letras practicadas.
- **Álbum de letras** en Progreso y **prueba gratis del nivel 5** (una partida) para mostrar qué incluye Premium.
- **Más variedad:** mezcla justa (Fisher-Yates) y memoria de lo ya visto de 30 elementos por nivel durante 7 días.
- **Petición de valoración** solo detrás de la puerta para adultos.
- **Niveles Premium que se van abriendo** según avanza el niño: con Premium, cada nivel que aún no toca muestra «Completa el nivel N».
- **Premium se recupera al reinstalar:** la app consulta a Google Play las compras de la cuenta del dispositivo.
- **Mejor orden de sonidos y celebraciones.**
- **Técnica:** Expo SDK 57 y React Native 0.86 (Nueva Arquitectura), `expo-audio` con caché, `expo-iap` 6.1.1, R8, pantalla completa de Android 15 (edge-to-edge) y 971 tests.

### Seguimiento de métricas

Los datos de «El problema, con datos: antes y ahora» son la primera comparación tras la versión 1.1. El seguimiento continúa en Play Console:

- porcentaje de instalaciones que llegan a abrir la app;
- retención a 7 días;
- dispositivos activos al mes;
- compras de Premium (todavía sin datos publicados en este caso de estudio).

---

## Lo aprendido

- **La privacidad infantil se diseña desde el principio.** Sin cuentas, sin red y sin analítica, la seguridad de datos de la tienda queda en «no se recogen datos» sin tener que justificar excepciones.
- **Una compra de un solo pago también tiene complejidad.** En la 1.0, integrar Play Billing en Expo pidió un plugin de configuración y un parche de la librería, además de la puerta para adultos. En la 1.1, con `expo-iap`, ya no hace falta el parche.
- **El contenido también se testea.** En una app educativa, un ejercicio mal formado es un fallo tan grave como un error de código; por eso hay tests que revisan los niveles.
- **Las actualizaciones no pueden borrar el progreso.** Migrar los datos guardados entre versiones es necesario aunque todo viva en el dispositivo.
- **La variante del idioma importa.** Respetar la fonética del español de España condiciona el audio y la elección de las palabras.
- **La web es parte del producto.** Explica el modelo con claridad y cumple el requisito de política de privacidad de la tienda.
- **Publicar no es el final.** Los datos de Play Console mostraron que el problema no era la ficha sino la vuelta; la 1.1 nace de ahí.
- **Respetar la privacidad también limita las herramientas.** Un recordatorio sin Firebase obligó a escribir un módulo nativo pequeño, pero mantiene la app sin datos y sin servicios externos.

---

## Autor

**David Pérez Rodríguez** · Full Stack Developer Junior

- Portfolio: [david-miportfolio.netlify.app](https://david-miportfolio.netlify.app/)
- LinkedIn: [perezrodriguezdavid](https://es.linkedin.com/in/perezrodriguezdavid)
- GitHub: [DavidsPR81](https://github.com/DavidsPR81)
- Contacto de la app: [aprendefonemas@gmail.com](mailto:aprendefonemas@gmail.com)
- Web de la app: [aprendefonemas.netlify.app](https://aprendefonemas.netlify.app/)
- Google Play: [Aprende Fonemas](https://play.google.com/store/apps/details?id=com.davidspr81.aprendefonemas)
- Redes: [Facebook](https://www.facebook.com/profile.php?id=61593973256807) · [Instagram](https://www.instagram.com/aprendefonemas/) · [TikTok](https://www.tiktok.com/@aprendefonemas) · [YouTube](https://www.youtube.com/@AprendeFonemas)

© Aprende Fonemas. Documentación publicada con fines de portfolio; el código, los audios y las ilustraciones del proyecto no se distribuyen.
