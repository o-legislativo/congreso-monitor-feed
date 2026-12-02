# Congreso Monitor Feed

Archivo JSON público con el estado de la sesión del Pleno del Congreso de la República de Guatemala que está en curso o, si aún no empieza, la próxima ya convocada, más la lista de sesiones siguientes y el historial de las ya levantadas. Lo actualiza el monitor cada vez que hay un cambio real (apertura, quórum, intervención, votación, moción o cierre) y, durante una transmisión, tras cada bloque de captura.

El archivo canónico de la sesión actual es `resumenes.json`. Las sesiones terminadas se archivan en `historial.json`. Este repositorio es **público**.

## Cómo leerlo

El Observatorio puede leer los archivos en crudo, sin token. GitHub puede cachear la URL raw unos cinco minutos.

```
https://raw.githubusercontent.com/o-legislativo/congreso-monitor-feed/main/resumenes.json
https://raw.githubusercontent.com/o-legislativo/congreso-monitor-feed/main/historial.json
```

También está la API de contenidos (útil si hace falta el SHA o para evitar la caché de raw):

```
https://api.github.com/repos/o-legislativo/congreso-monitor-feed/contents/resumenes.json
https://api.github.com/repos/o-legislativo/congreso-monitor-feed/contents/historial.json
```

Cabecera recomendada: `Accept: application/vnd.github.raw+json`.

## Esquema (versión 2)

El esquema parte de los archivos de ejemplo `ejemplo_en_curso.json` (sesión abierta) y `ejemplo_levantada.json` (sesión cerrada), con los campos añadidos que pide el Observatorio. El objeto principal de `resumenes.json` describe **una** sesión del Pleno; las demás convocadas van en `proximas`.

Campos de primer nivel:

| Campo | Uso |
| --- | --- |
| `version` | Siempre `2`. |
| `actualizado` | Fecha y hora ISO-8601 de Guatemala (`-06:00`) del último cambio al archivo. |
| `sesion` | Identidad y estado de la sesión principal. |
| `punto_actual` | `id` del punto en discusión, o `null` si no hay uno. |
| `inicio_punto` | Hora en que se inició el punto actual, o `null`. |
| `agenda_modificada` | `null` si el orden del día no ha cambiado. Si una moción lo altera: `{ "hora", "motivo" }`. |
| `agenda` | Puntos en el orden vigente (el de la convocatoria, o el modificado por moción). |
| `eventos` | Lista cronológica de lo ocurrido en la sesión. Vacía hasta que la sesión abre. Nunca se borran eventos anteriores. |
| `proximas` | Lista de sesiones convocadas que todavía no han ocurrido, además de la principal. |
| `resumen_cierre` | Solo cuando la sesión está `levantada`: `{ "texto", "puntos_clave" }`. No se incluye antes del cierre. |

### `sesion`

```json
{
  "nombre": "4a. sesión extraordinaria",
  "fecha": "2026-12-03",
  "hora": "10:00",
  "estado": "programada",
  "inicio": null,
  "fin": null,
  "transmision": null,
  "fuente": "https://x.com/CongresoGuate/status/2127844501121360346"
}
```

- `hora` es la hora de la convocatoria (`HH:MM`).
- `inicio` y `fin` son la hora real de apertura y de levantamiento, en ISO-8601 con `-06:00`. Mientras la sesión no ha empezado, ambos son `null`.
- `transmision` es el enlace directo a la transmisión en vivo de esa sesión (publicación de X o, si existe, video de YouTube). El Observatorio incrusta un YouTube; un enlace de X aparece como botón. Si aún no hay transmisión, es `null`.
- `estado` admite `programada`, `en_curso`, `receso`, `suspendida` y `levantada`.

### Puntos de `agenda`

- `tipo: "iniciativa"`: `id`, `iniciativa` (número en texto), `etapa`, `titulo`, `estado`, y de forma opcional `movido` (si una moción cambió su lugar).
- `tipo: "otro"`: `id`, `titulo`, `estado`, `iniciativa` y `etapa` en `null`, y de forma opcional `descripcion`.

`estado` de un punto:

- `pendiente`
- `en_discusion`
- `aprobado`
- `no_aprobado`
- `conocido`
- `pospuesto`
- `retirado`

`etapa` de cada iniciativa, copiada del sentido de la agenda publicada, con uno de estos valores (en Guatemala se dice "lectura", no "debate"):

- `presentación al Pleno`
- `primera lectura`
- `segunda lectura`
- `tercera lectura`
- `tercera lectura por artículos y redacción final`
- `discusión por artículos y redacción final`
- `urgencia nacional`

El punto en curso se marca con `punto_actual` (su `id`) y, en la agenda, con `estado: "en_discusion"`.

### `proximas`

Cada elemento:

```json
{
  "nombre": "5a. sesión extraordinaria",
  "fecha": "2026-12-04",
  "hora": "10:00",
  "transmision": null,
  "agenda": [
    {
      "id": "s5-p1",
      "tipo": "otro",
      "iniciativa": null,
      "titulo": "Aprobación del acta de la sesión anterior.",
      "etapa": null
    }
  ]
}
```

Los `id` de esas agendas son estables y distintos de los de la sesión principal. Cuando una sesión de `proximas` llega a su día, pasa a `sesion` y `agenda` y se quita de esta lista.

### `eventos`

Cada evento tiene al menos `id` (`e1`, `e2`, …), `hora` (ISO-8601 con `-06:00`) y `tipo`. Campos adicionales según el tipo:

| `tipo` | Campos habituales |
| --- | --- |
| `inicio` | `texto`, opcional `fuente` |
| `quorum` | `texto`, `presentes` (número de diputados) |
| `debate` | `punto` (id del punto), `texto` (el texto dice "lectura", no "debate") |
| `intervencion` | `punto`, `orador` (`nombre`, `bancada`, `postura` = `a_favor`, `en_contra` o `neutral`, a veces `cargo`), `texto`, opcional `fuente` |
| `mocion` | `texto`, `orador` (`nombre`, `bancada`) |
| `votacion` | `texto`, `votos` (`favor`, `contra`, `ausentes`), `resultado`; `punto` si la votación es de un punto de la agenda |
| `receso` / `reanudacion` | `texto` |
| `cierre` | `texto` |
| `nota` | `texto` (por ejemplo, una sesión `suspendida`) |

No se publican eventos de muestra ni hechos que no hayan ocurrido en la sesión.

### `resumen_cierre` (solo sesión `levantada`)

- `texto`: un párrafo de 3 a 5 oraciones con lo más importante (qué se aprobó, si cambió la agenda, qué quedó pendiente). Solo hechos de la sesión.
- `puntos_clave`: de 3 a 5 frases cortas con esos hechos.

### `historial.json`

Lista de sesiones ya levantadas, la más reciente primero. Cada entrada es una copia de `resumenes.json` en el momento del cierre (`sesion`, `agenda` con los estados finales, `eventos` y `resumen_cierre`). No se borran ni se editan entradas anteriores. Si todavía no hay sesiones archivadas, el archivo es `[]`. El Observatorio lo usa en el tablero "Resúmenes de sesiones anteriores".

```
https://raw.githubusercontent.com/o-legislativo/congreso-monitor-feed/main/historial.json
```

## Contenido actual

La sesión principal es la **4a. sesión extraordinaria**, convocada para el jueves 3 de diciembre de 2026 a las 10:00 (hora de Guatemala), con el orden del día de la Circular 42-2026, publicado por [@CongresoGuate](https://x.com/CongresoGuate/status/2127844501121360346). La agenda está completa y todos los puntos figuran como `pendiente`. `eventos` está vacío. `sesion.transmision` es `null` hasta que exista el enlace de la transmisión en vivo.

En `proximas` está la **5a. sesión extraordinaria** del viernes 4 de diciembre de 2026 a las 10:00, con su propio orden del día (ids `s5-p1` en adelante). El día de esa sesión pasará a ser la sesión principal y saldrá de `proximas`.
