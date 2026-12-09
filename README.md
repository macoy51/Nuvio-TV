# Addon de TV en directo para Nuvio

Addon con el protocolo de Stremio (Nuvio lo soporta) que publica **tus propios canales** desde listas M3U y/o IDs de Acestream, con **EPG XMLTV** (programa actual y próximos en la ficha del canal). Sin dependencias: solo Node 18+.

## Arranque

```bash
cp config.example.json config.json     # edítalo con tus listas
npm run sample-epg                     # opcional: EPG de prueba (epg.sample.xml)
npm start
```

Abre `http://IP-DEL-SERVIDOR:7000/` para ver el estado y la URL del addon. En Nuvio: **Ajustes → Addons → pegar** `http://IP-DEL-SERVIDOR:7000/manifest.json`.

## config.json

| Clave | Descripción |
|---|---|
| `playlists` | Lista de `{ "name", "url" }` o `{ "name", "path" }` (M3U/M3U8 remota o local). `group` opcional para forzar el grupo. |
| `acestream` | Canales sueltos: `{ "name", "id" (40 hex), "group", "logo", "epgId" }`. Para varias opciones del mismo canal usa `"ids": [ "id1", { "id": "id2", "label": "Calidad alta" } ]`. |
| `epg` | Rutas o URLs de XMLTV (`.xml` o `.xml.gz`). Se pueden poner varias. |
| `aceEngine` | URL del motor Ace Stream que sirve el HTTP API (por defecto `http://127.0.0.1:6878`). |
| `aceExternalLink` | `true` añade una segunda opción `acestream://ID` para abrir en la app Ace Stream. |
| `contentType` | Tipo de contenido (`tv` por defecto). Si Nuvio no mostrara el catálogo, prueba otro valor. |
| `timezone`, `locale` | Para formatear las horas de la EPG. |
| `refreshMinutes` | Cada cuánto se recargan listas y EPG (también en `/refresh`). |

## Cómo funciona

- **M3U**: lee `tvg-id`, `tvg-name`, `tvg-logo`, `group-title` y `#EXTVLCOPT` (user-agent y referrer se envían como `proxyHeaders`).
- **Acestream**: `acestream://ID` (o el ID suelto) se convierte en `aceEngine/ace/getstream?id=ID`. Necesitas un motor Ace Stream accesible desde el dispositivo que reproduce (en tu red, en Docker, etc.).
- **Canales duplicados**: entradas con el mismo `tvg-id` (o mismo nombre sin "HD/SD/4K") se fusionan en un canal con varias opciones de stream.
- **EPG**: se cruza por `tvg-id` y, si no hay, por el nombre del canal con los `display-name` del XMLTV. La programación (6 h atrás, 72 h adelante) aparece en la descripción.

## Notas

- Si el addon corre fuera de tu red, ponlo detrás de HTTPS (reverse proxy o túnel): algunos clientes rechazan addons remotos por HTTP.
- Los streams de Acestream dependen de que el motor tenga acceso a la red de Ace Stream; el addon solo enlaza.
- Usa solo fuentes a las que tengas derecho a acceder.
