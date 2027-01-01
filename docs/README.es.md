# RSSrd

[English](../README.md) · [Deutsch](README.de.md) · **Español** · [Français](README.fr.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [فارسی](README.fa.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

**RSSrd 1.1.1** es un lector de noticias y un centro de información integral. Reúne tus suscripciones en un único feed, descarga artículos con imágenes y léelos sin conexión. RSSrd no requiere una cuenta ni un servidor propio.

La aplicación utiliza una interfaz nativa de Android y admite traducción automática sin conexión, almacenamiento local de datos y copias de seguridad automáticas. RSSrd no requiere registro ni un servidor propio.

## Inicio rápido

1. Abre el menú lateral y selecciona **Fuentes → + Añadir fuente**.
2. Selecciona el tipo de fuente:
    1. RSS, Atom y JSON Feed, con detección automática
    2. JSON Feed
    3. Sitio web sin RSS
    4. Seguimiento de cambios de página
    5. Google News
    6. Canales públicos de Telegram
3. Introduce la dirección del sitio web, feed o canal. Opcionalmente, indica un nombre y una carpeta.
4. Elige si deseas descargar el texto completo de los artículos, las imágenes y las traducciones. Guarda la suscripción.
5. Vuelve al feed y pulsa el botón de actualización. La pestaña **Todos** muestra los artículos de todas las fuentes habilitadas. Pulsa el icono de una fuente para abrir su feed individual.

Para transferir suscripciones desde otro lector, importa un archivo OPML en la sección **Fuentes**.

## Fuentes

| Tipo | Ejemplo | Contenido disponible |
| --- | --- | --- |
| RSS y Atom | URL del feed o del sitio web | Noticias, entradas de blogs y enlaces a los artículos originales |
| JSON Feed | `https://www.jsonfeed.org/feed.json` | Publicaciones en los formatos JSON Feed 1 y 1.1 |
| Telegram | `@telegram` o `https://t.me/s/telegram` | Texto y primera imagen disponible de la vista previa pública del canal |
| Sitio web sin RSS | `https://www.python.org/blogs/` | Nuevos artículos localizados mediante enlaces de la página |
| Cambios de página | URL de la página y selector CSS opcional | Capturas de texto con enlaces pulsables |
| Google News | `exploración espacial` o URL de un feed de Google News | Titulares, descripciones y enlaces por tema o región |

### Sitios web sin RSS o seguimiento de cambios de página

Elige **Sitio web sin RSS** si una página contiene regularmente enlaces a nuevos artículos. Por ejemplo, el selector `.news a` limita la búsqueda a los enlaces dentro de un elemento con la clase `news`.

Elige **Cambios de página** si deseas seguir los cambios en una misma URL. En la primera comprobación, RSSrd guarda la versión inicial. En las siguientes, recibirás una nueva tarjeta si cambia el texto o la URL de un enlace. La versión anterior seguirá disponible hasta la limpieza. Pulsa un enlace de la captura para abrirlo en tu navegador predeterminado.

Para seguir el precio de un producto, puedes especificar `#price` o `.product .price` si el sitio web utiliza ese marcado. Para recibir alertas, habilita las notificaciones en los ajustes de la fuente y concede el permiso de notificaciones en Android.

## Capturas de pantalla

| Vista estándar | Vista compacta |
| --- | --- |
| <img src="../images/rssrd.webp" width="270" alt="Vista estándar RSSrd"> | <img src="../images/rssrd_02.webp" width="270" alt="Vista compacta RSSrd"> |

| Vista ampliada | Ajustes de tema e idioma |
| --- | --- |
| <img src="../images/rssrd_03.webp" width="270" alt="Vista ampliada RSSrd"> | <img src="../images/rssrd_04.webp" width="270" alt="Ajustes de tema e idioma RSSrd"> |

| Tema claro |  |
| --- | --- |
| <img src="../images/rssrd_05.webp" width="270" alt="Tema claro RSSrd"> |  |

## Funciones

### Feed y lectura

- Cambia entre fuentes mediante iconos con contadores de artículos no leídos.
- Organiza las suscripciones en carpetas, busca artículos y ordénalos del más reciente al más antiguo o viceversa.
- Configura filtros por palabras clave y excluye artículos duplicados.
- Desliza para pasar de un artículo a otro. Al volver a abrir un artículo, continúa la lectura desde la posición guardada.
- Personaliza el tamaño de fuente, la alineación del texto, el tema y el color de énfasis. La interfaz admite 21 idiomas (inglés, alemán, español, francés, italiano, portugués, neerlandés, polaco, ucraniano, turco, árabe, ruso, persa, hebreo, hindi, indonesio, japonés, coreano, tailandés, vietnamita y chino) y 22 variantes de localización, entre ellas chino simplificado y tradicional.
- Utiliza los marcadores y el historial de lectura y abre los artículos originales en tu navegador.
- Visor nativo de artículos.
- Visualización de imágenes a pantalla completa.

### Lectura sin conexión

Habilita la descarga de textos completos e imágenes antes de actualizar el feed. Una vez finalizadas las descargas, podrás leer el contenido guardado sin conexión. La cantidad de texto disponible depende de lo que el editor permita consultar a los visitantes del sitio web.

Para guardar un artículo individual sin suscribirte a la fuente, ábrelo en tu navegador y selecciona **Compartir → RSSrd**. Encontrarás el contenido guardado en la sección **Artículos individuales**.

### Traducción

En **Ajustes → Traducción**, selecciona el idioma de destino y cuándo debe iniciarse la traducción. Hay tres modos disponibles: bajo demanda, al abrir y al descargar. Puedes elegir un modo de traducción distinto para cada suscripción.

RSSrd utiliza Google ML Kit para detectar el idioma y traducir en el dispositivo. De forma predeterminada, descarga los modelos de idioma por primera vez mediante Wi-Fi. Después, la traducción está disponible sin conexión. Puedes volver al original o mostrar ambas versiones. En la sección **Almacenamiento**, puedes eliminar por separado las traducciones guardadas y los modelos de idioma descargados. Cuando hay conexión a Internet, se utiliza la traducción en línea.

### Actualizaciones y notificaciones

- Actualiza el feed manualmente, según un horario, a intervalos regulares o al abrir la aplicación si ha transcurrido el intervalo especificado.
- Elige Wi-Fi, datos móviles o ambos tipos de conexión para las actualizaciones en segundo plano.
- Habilita las notificaciones solo para las suscripciones que necesites.
- Actualizaciones en paralelo.
- Si una fuente no se actualiza, existen restricciones impuestas por el proveedor.

## Datos y copias de seguridad

RSSrd almacena tu biblioteca localmente en una base de datos SQLite. Los artículos guardados, las imágenes, las traducciones, los marcadores y el historial de lectura están disponibles sin conexión.

| Qué respaldar | Dónde encontrarlo |
| --- | --- |
| Suscripciones y carpetas en formato OPML | Almacenamiento → OPML |
| Ajustes de la aplicación | Almacenamiento → Ajustes |
| Artículos, suscripciones, marcadores e historial de lectura | Almacenamiento → Contenido |
| Copia de seguridad diaria | Almacenamiento → Copia de seguridad diaria |

Antes de reinstalar la aplicación, exporta tus ajustes y contenido a una carpeta externa a la aplicación. Al importar, se sustituyen los datos existentes correspondientes. OPML permite transferir suscripciones, pero no contiene los artículos. Tendrás que volver a descargar los modelos de idioma.

En **Almacenamiento**, puedes comprobar cuánto espacio ocupa el contenido leído y no leído, configurar los plazos de conservación y ver qué artículos cumplen los criterios de limpieza.

## Limitaciones

- Los canales de Telegram deben disponer de una vista previa pública accesible. No se admiten los canales privados ni la autenticación mediante una cuenta de Telegram.
- Para los sitios web sin RSS y el seguimiento de cambios de página, RSSrd procesa el HTML devuelto por el servidor. El contenido que solo aparece tras ejecutar JavaScript puede no estar disponible.
- La integridad de los artículos descargados depende de la disponibilidad del contenido original y de las restricciones del editor.
- Al añadir por primera vez una fuente RSS o Atom, la aplicación descarga hasta 60 artículos. Las actualizaciones posteriores admiten paginación si la fuente proporciona los enlaces correspondientes.
- La disponibilidad de cada fuente depende de la conexión a Internet, las restricciones regionales y los ajustes de VPN.
- La traducción sin conexión requiere descargar previamente los modelos de idioma.
- Android puede aplazar las actualizaciones en segundo plano y las copias de seguridad para ahorrar batería.
- La versión mínima del sistema operativo compatible es Android 8.0.

## Novedades de la versión 1.1.1 respecto a la 1.0.31

- Nuevas fuentes de redes sociales: X, Truth Social
- Plantillas de extracción personalizadas: JSON, selectores CSS
- Descarga centralizada de plantillas desde GitHub
- Se eliminaron los traductores locales por su calidad insuficiente y se mantuvo únicamente Google Translate sin clave de API
- Compatibilidad con vídeos: Telegram y páginas web
- Numerosos cambios estéticos

## Novedades de la versión 1.0.31 respecto a la 1.0.1

### Interfaz y lectura

- Interfaz nativa de Android en Kotlin.
- Eliminación completa de WebView y de la interfaz JavaScript.
- Visor de artículos rediseñado.
- Animaciones fluidas al pasar de un artículo a otro.
- Mejor visualización de encabezados, párrafos, listas, citas, tablas y código fuente.
- Zoom de imágenes mediante gestos.
- Almacenamiento de las imágenes originales para verlas sin conexión.
- Ajuste sincronizado del tamaño de letra de los encabezados y del cuerpo de los artículos.
- Mejores mecanismos para marcar artículos como leídos.
- Rediseño de las secciones Fuentes, Ajustes y Almacenamiento.

### Rendimiento

- Inicio en frío de la aplicación significativamente más rápido.
- Carga paginada de las tarjetas del feed.
- Uso de RecyclerView para mostrar artículos.
- Uso optimizado de la RAM y la memoria gráfica.
- Inicialización diferida de componentes.
- Optimización de la caché y la decodificación de imágenes.
- Menor carga en el hilo principal de la aplicación.

### Red

- Actualizaciones de fuentes en paralelo.
- Tiempos de espera de red adaptativos.
- Mejor funcionamiento al usar una VPN.
- Gestión de errores temporales de TLS.
- Limitación de los reintentos de conexión ineficaces.
- Compatibilidad con la paginación RSS y Atom.
- Mejor gestión de los canales públicos de Telegram.
- Aumento del tamaño máximo de los textos descargados.
- Reducción de las descargas repetidas y del tráfico de Internet.

### Almacenamiento de datos

- Transición al almacenamiento local de la biblioteca en SQLite.
- Búsqueda de texto completo en los artículos guardados.
- Lectura y escritura de datos optimizadas.
- Deduplicación de imágenes.
- Descarga de imágenes en segundo plano para lectura sin conexión.
- Importación y exportación por streaming de bibliotecas grandes.
- Mejor protección de los datos al actualizar la aplicación.
- Protección contra la eliminación masiva de artículos.
- Vista previa de la limpieza automática.
- Gráfico de uso del almacenamiento que incluye imágenes.
- Mejores copias de seguridad diarias.

### Traducción

- Detección optimizada del idioma de los artículos.
- Mejor caché de traducciones.
- Uso optimizado de Google ML Kit.
- Compatibilidad con un traductor en línea adicional.
- Se mantiene la traducción sin conexión.

### Tamaño de la aplicación

- Optimización del código con R8.
- Eliminación de recursos sin utilizar.
- Compresión de bibliotecas nativas.
- Compatibilidad con archivos de instalación separados para ARM64, ARM32, x86 y x86_64.
- Se mantiene el archivo de instalación universal.

### Estabilidad y diagnóstico

- Diagnóstico ampliado de conexiones de red.
- Medición de la velocidad de inicio de la aplicación y de apertura de artículos.
- Supervisión del uso de RAM y memoria gráfica.
- Medición de la fluidez de la interfaz y las animaciones.
- Contabilización separada del tráfico de feeds, textos e imágenes.
- Pruebas de carga con bibliotecas grandes.
- Verificación de la migración de datos y la restauración de copias de seguridad.
- Pruebas automatizadas de compatibilidad con Android 8 y Android 15.

## Verificación del APK

El 1 de enero de 2027, ninguno de los 68 motores marcó el archivo como malicioso (0/68).

- [VirusTotal – 0/68](https://www.virustotal.com/gui/file/11d1ff582bfcd20b4db4020a0b80072a7c68081fc9f62711aff8554446856f91?nocache=1)
- APK: `RSSrd v1.1.1.apk` · 3.712.003 bytes
- SHA-256: `11d1ff582bfcd20b4db4020a0b80072a7c68081fc9f62711aff8554446856f91`


## Novedades

[Versiones de GitHub](https://github.com/ipbatman/RSSrd/releases) · [Informar de un error](https://github.com/ipbatman/RSSrd/issues) · [❤️ Apoyar el proyecto](https://boosty.to/ipbatman/donate)
