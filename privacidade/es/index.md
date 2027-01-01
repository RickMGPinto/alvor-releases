---
title: "Política de privacidad de Alvor"
---

[Português](../) · [English](../en/) · **Español** · [Français](../fr/) · [Deutsch](../de/) · [Italiano](../it/) · [한국어](../ko/) · [日本語](../ja/) · [繁體中文](../zh-TW/)

# Política de privacidad de Alvor

Última revisión: 28 de diciembre de 2026.

Alvor es una app de widgets para la pantalla de inicio: muestra la hora, el tiempo y los eventos del calendario. No tiene cuentas, publicidad ni herramientas de estadística o seguimiento.

## Qué se queda solo en tu dispositivo

- Calendario: si das permiso, Alvor lee los eventos de los próximos días para mostrarlos en el widget. Los eventos nunca salen del dispositivo.
- Música en reproducción (opcional): si das acceso a notificaciones, Alvor pregunta a Android qué app está sonando, el título de la canción, el artista y la carátula para mostrarlos en el widget con controles. No lee, recibe ni guarda tus notificaciones, y nada de esto sale del dispositivo.
- Ajustes de los widgets: temas, colores y opciones se guardan solo en el dispositivo y no entran en copias en la nube. Si quieres, puedes guardar una copia en un archivo en la carpeta que elijas; incluye la localidad elegida manualmente, pero no los eventos ni los calendarios.
- Última posición conocida: la posición y el nombre de la localidad se guardan en el dispositivo para que el widget muestre el tiempo con la app cerrada.

## Qué se envía y adónde

Para mostrar la previsión del tiempo, Alvor envía coordenadas redondeadas a dos decimales (unos 1 km) a estos servicios, incluso cuando la ubicación es precisa:

- Open-Meteo (open-meteo.com): previsión del tiempo y búsqueda de localidades. Recibe coordenadas aproximadas o el nombre que escribiste.
- MET Norway (api.met.no): previsión de respaldo si falla Open-Meteo. Recibe coordenadas aproximadas.
- IPMA (api.ipma.pt): avisos meteorológicos en Portugal. No recibe nada sobre ti: la lista de avisos es pública e igual para todos.
- AEMET (aemet.es): avisos meteorológicos en España, solo si el tiempo que muestras es de allí. También es una lista pública e igual para todos.
- INMET (apiprevmet3.inmet.gov.br): avisos meteorológicos en Brasil, solo si el tiempo que muestras es de allí. También es una lista pública e igual para todos.
- NWS (api.weather.gov) en Estados Unidos, ECCC (api.weather.gc.ca) en Canadá, DWD (maps.dwd.de) en Alemania, GeoSphere Austria (warnungen.zamg.at) en Austria y MET Norway (api.met.no) en Noruega: avisos meteorológicos, solo si el tiempo que muestras es de ese país. Reciben coordenadas aproximadas, para responder solo con los avisos de ese lugar.
- GitHub (github.com): solo en la versión instalada desde GitHub, para buscar y descargar actualizaciones. No recibe nada sobre ti: la lista de versiones es pública e igual para todos.

Alvor solicita la ubicación y Android te deja elegir entre precisa y aproximada. La precisa sirve para acertar el nombre de tu localidad (con la aproximada, Android desplaza la posición 2 o 3 km); para la previsión, las coordenadas siempre se redondean como arriba. Alvor usa sobre todo la posición que ya tiene el móvil. Si necesita una más reciente, se la pide a Android, que puede encender el GPS unos segundos; nunca lo deja encendido. Si prefieres, elige una localidad manualmente y la app dejará de usar la ubicación del dispositivo.

Para mostrar el nombre de la localidad, Alvor usa el servicio de geocodificación del propio Android, que puede ser proporcionado por Google y recibe la posición tal como la dio Android. También puedes fijar el nombre que aparece en el widget.

Como en cualquier conexión a internet, estos servicios ven la dirección IP del dispositivo. Alvor no les envía ningún identificador tuyo ni del dispositivo.

## Lo que no hacemos

- No vendemos ni compartimos datos con terceros para publicidad.
- No creamos perfiles ni guardamos historial de ubicaciones en servidores.
- No tenemos servidores propios: no guardamos nada por nuestra parte.

## Permisos

- Ubicación (precisa o aproximada, a tu elección): para mostrar el tiempo donde estás y el nombre exacto de la localidad. Si la rechazas, eliges la localidad manualmente.
- Calendario: para mostrar tus eventos en el widget. Si lo rechazas, el widget muestra solo la hora y el tiempo.
- Acceso a notificaciones (opcional): para el reproductor de música. Android solo indica qué está sonando a las apps con este acceso. Alvor pide a Android que no le entregue ninguna notificación. Si lo rechazas, el widget no muestra el reproductor.
- Alarmas exactas: para actualizar el reloj del widget al minuto. Si las rechazas, el reloj puede retrasarse un poco.
- Internet: para obtener la previsión. Sin ella, la previsión no aparece.

## Borrar los datos

Al desinstalar la app, todo lo que guardó en el dispositivo se borra. También puedes borrar los datos en Ajustes › Aplicaciones › Alvor › Almacenamiento.

## Menores

Alvor no está dirigido específicamente a menores y no recopila datos personales de nadie.

## Cambios y contacto

Si esta política cambia, la nueva versión se publica aquí con la fecha actualizada.

Contacto: rickpintodev@gmail.com
