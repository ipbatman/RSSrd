# RSSrd

[English](../README.md) · [Deutsch](README.de.md) · **Español** · [Français](README.fr.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [فارسی](README.fa.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

**RSSrd 1.0.1** es un lector de noticias y un centro de información integral. Reúne tus suscripciones en un único feed, descarga artículos con imágenes y léelos sin conexión. RSSrd no requiere una cuenta ni un servidor propio.

## Inicio rápido

1. Abre el menú lateral y selecciona **Fuentes → + Añadir fuente**.
2. Selecciona el tipo de fuente:
    1. RSS, Atom y JSON Feed, con detección automática
    2. JSON Feed
    3. Sitio web sin RSS
    4. Seguimiento de cambios de página
    5. Google News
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

### Lectura sin conexión

Habilita la descarga de textos completos e imágenes antes de actualizar el feed. Una vez finalizadas las descargas, podrás leer el contenido guardado sin conexión. La cantidad de texto disponible depende de lo que el editor permita consultar a los visitantes del sitio web.

Para guardar un artículo individual sin suscribirte a la fuente, ábrelo en tu navegador y selecciona **Compartir → RSSrd**. Encontrarás el contenido guardado en la sección **Artículos individuales**.

### Traducción

En **Ajustes → Traducción**, selecciona el idioma de destino y cuándo debe iniciarse la traducción. Hay tres modos disponibles: bajo demanda, al abrir y al descargar. Puedes elegir un modo de traducción distinto para cada suscripción.

RSSrd utiliza Google ML Kit para detectar el idioma y traducir en el dispositivo. De forma predeterminada, descarga los modelos de idioma por primera vez mediante Wi-Fi. Después, la traducción está disponible sin conexión. Puedes volver al original o mostrar ambas versiones. En la sección **Almacenamiento**, puedes eliminar por separado las traducciones guardadas y los modelos de idioma descargados.

### Actualizaciones y notificaciones

- Actualiza el feed manualmente, según un horario, a intervalos regulares o al abrir la aplicación si ha transcurrido el intervalo especificado.
- Elige Wi-Fi, datos móviles o ambos tipos de conexión para las actualizaciones en segundo plano.
- Habilita las notificaciones solo para las suscripciones que necesites.
- Si una fuente no se actualiza, es posible que tu proveedor de servicios de Internet haya impuesto restricciones.

## Datos y copias de seguridad

RSSrd almacena tu biblioteca localmente. Al actualizar, la aplicación se conecta a los sitios web y servidores de imágenes seleccionados. La descarga de modelos de idioma requiere acceso a los servicios de Google.

| Qué respaldar | Dónde encontrarlo |
| --- | --- |
| Suscripciones y carpetas en formato OPML | Fuentes |
| Ajustes de la aplicación | Ajustes → Copia de seguridad de ajustes |
| Artículos, suscripciones, marcadores e historial de lectura | Almacenamiento → Exportar contenido |
| Copia de seguridad diaria | Ajustes → Copia de seguridad diaria |

Antes de reinstalar la aplicación, exporta tus ajustes y contenido a una carpeta externa a la aplicación. Al importar, se sustituyen los datos existentes correspondientes. OPML permite transferir suscripciones, pero no contiene los artículos. Tendrás que volver a descargar los modelos de idioma.

En **Almacenamiento**, puedes comprobar cuánto espacio ocupa el contenido leído y no leído, configurar los plazos de conservación y ver qué artículos cumplen los criterios de limpieza.

## Limitaciones

- Los canales de Telegram deben ser públicos. No se admiten canales privados ni el inicio de sesión con una cuenta.
- Para los sitios web sin RSS y el seguimiento de cambios de página, RSSrd procesa el HTML devuelto por el servidor. El contenido que solo aparece tras ejecutar JavaScript puede no estar disponible.
- El seguimiento de cambios de página admite selectores CSS sencillos. Los contadores, relojes y bloques publicitarios pueden provocar actualizaciones innecesarias. Limita el área supervisada al elemento pertinente.
- RSSrd obtiene hasta 60 entradas de un único feed por solicitud.

## Verificación del APK

El 20 de diciembre de 2026, ninguno de los 67 motores marcó el archivo como malicioso (0/67).

- [VirusTotal – 0/67](https://www.virustotal.com/gui/file/d28fbe5f337a09344f691375c60fd35eb85ad56f6d7cfbfdce0d92d411b15c3a?nocache=1)
- APK: `RSSrd v1.0.1.apk` · 71.053.011 bytes
- SHA-256: `d28fbe5f337a09344f691375c60fd35eb85ad56f6d7cfbfdce0d92d411b15c3a`


## Novedades

[Versiones de GitHub](https://github.com/ipbatman/RSSrd/releases) · [Informar de un error](https://github.com/ipbatman/RSSrd/issues) · [❤️ Apoyar el proyecto](https://boosty.to/ipbatman/donate)
