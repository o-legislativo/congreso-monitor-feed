# Congreso Monitor Feed

Archivo JSON público con el estado de la sesión del Pleno del Congreso de la República de Guatemala que está en curso o, si aún no empieza, la próxima ya convocada, y el historial de las ya levantadas. Lo actualiza el bot 2 (Sesión en vivo y resúmenes) cada vez que hay un cambio real (apertura, quórum, intervención, votación, moción o cierre) y, durante una transmisión, tras cada bloque de captura.

El archivo canónico de la sesión actual es `resumenes.json`. Las sesiones terminadas se archivan en `historial.json`. Las convocatorias y sus órdenes del día los publica el bot 1 en `convocatorias.json`; este bot los lee y no los modifica. Este repositorio es **público**.

## Cómo leerlo

El Observatorio puede leer los archivos en crudo, sin token. GitHub puede cachear la URL raw unos cinco minutos.

```
https://raw.githubusercontent.com/o-legislativo/congreso-monitor-feed/main/resumenes.json
https://raw.githubusercontent.com/o-legislativo/congreso-monitor-feed/main/historial.json
https://raw.githubusercontent.com/o-legislativo/congreso-monitor-feed/main/convocatorias.json
```

También está la API de contenidos (útil si hace falta el SHA o para evitar la caché de raw):

```
https://api.github.com/repos/o-legislativo/congreso-monitor-feed/contents/resumenes.json
https://api.github.com/repos/o-legislativo/congreso-monitor-feed/contents/historial.json
```

Cabecera recomendada: `Accept: application/vnd.github.raw+json`.

## Esquema (versión 2)

El esquema parte de los archivos de ejemplo `ejemplo-sesion.json` (sesión abierta) y `ejemplo-cierre.json` (sesión cerrada). En esta copia de trabajo quedan como `ejemplo_en_curso.json` y `ejemplo_levantada.json`. El objeto principal de `resumenes.json` describe **una** sesión del Pleno; las demás convocadas van en `proximas`. El campo `puntos_oficiales` sigue la forma del ejemplo de convocatorias (`ejemplo-convocatorias.json`): un entero con el número de puntos del orden del día oficial.

Campos de primer nivel:

| Campo | Uso |
| --- | --- |
| `version` | Siempre `2`. |
| `actualizado` | Fecha y hora ISO-8601 de Guatemala (`-06:00`) del último cambio de datos. Solo se actualiza si cambia algún dato. |
| `sesion` | Identidad y estado de la sesión principal. |
| `punto_actual` | `id` del punto en discusión, o `null` si no hay uno. |
| `inicio_punto` | Hora en que se inició el punto actual, o `null`. |
| `agenda_modificada` | `null` si el orden del día no ha cambiado. Si una moción lo altera: `{ "hora", "motivo" }`. |
| `agenda` | Puntos en el orden vigente (el copiado de `convocatorias.json` al iniciar, o el modificado por moción). |
| `eventos` | Lista cronológica de lo ocurrido en la sesión. Vacía hasta que la sesión abre. Nunca se borran eventos anteriores. |
| `proximas` | Lista de sesiones convocadas que todavía no han ocurrido, además de la principal. |
| `pendientes` | Lista de textos con lo no confirmado (qué falta y por qué). Se omite si no hay pendientes. |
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
  "orden_del_dia_pdf": null,
  "puntos_oficiales": 12,
  "fuente": "https://x.com/CongresoGuate/status/2127844501121360346"
}
```

- `hora` es la hora de la convocatoria (`HH:MM`).
- `inicio` y `fin` son la hora real de apertura y de levantamiento, en ISO-8601 con `-06:00`. Mientras la sesión no ha empezado, ambos son `null`.
- `transmision` es el enlace directo a la transmisión en vivo de esa sesión (publicación de X o, si existe, video de YouTube). El Observatorio incrusta un YouTube; un enlace de X aparece como botón. Si aún no hay transmisión, es `null`.
- `orden_del_dia_pdf` es el enlace al PDF oficial del orden del día en congreso.gob.gt. Si no se ha confirmado, es `null` y la razón va en `pendientes`.
- `puntos_oficiales` es un entero: el número de puntos del orden del día oficial, tomado de `convocatorias.json`. No es una lista. Puede ser menor que la longitud de `agenda` si un punto oficial tiene varios incisos.
- `estado` admite `programada`, `en_curso`, `receso`, `suspendida` y `levantada`.

### Puntos de `agenda`

Al iniciar una sesión, la agenda se copia de `convocatorias.json`. A partir de ahí se actualiza el estado de cada punto.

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
  "puntos_oficiales": 9,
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

Lista de sesiones ya levantadas, la más reciente primero. Cada entrada es una copia completa de `resumenes.json` en el momento del cierre (`sesion`, `agenda` con los estados finales, `eventos` y `resumen_cierre`). No se borran ni se editan entradas anteriores. Si todavía no hay sesiones archivadas, el archivo es `[]`. El Observatorio lo usa en el tablero "Resúmenes de sesiones anteriores".

```
https://raw.githubusercontent.com/o-legislativo/congreso-monitor-feed/main/historial.json
```

## Contenido actual

La sesión principal es la **4a. sesión extraordinaria**, convocada para el jueves 3 de diciembre de 2026 a las 10:00 (hora de Guatemala). La agenda de 23 puntos coincide, en el orden, las iniciativas y las etapas, con la de `convocatorias.json` (bot 1). Todos los puntos figuran como `pendiente`. `eventos` está vacío. `sesion.puntos_oficiales` es 12. `sesion.transmision` y `sesion.orden_del_dia_pdf` son `null` hasta que existan los enlaces confirmados: el PDF oficial en congreso.gob.gt no se pudo obtener de forma automática, y el campo `orden_del_dia_pdf` de `convocatorias.json` apunta a una foto en X, no a ese PDF.

En `pendientes` consta esa falta del PDF y que la Circular 42-2026 solo se vio como imagen en la [publicación de @CongresoGuate](https://x.com/CongresoGuate/status/2127844501121360346). En `proximas` está la **5a. sesión extraordinaria** del viernes 4 de diciembre de 2026 a las 10:00, con `puntos_oficiales` 9 y 18 elementos de agenda (ids `s5-p1` en adelante). El día de esa sesión pasará a ser la sesión principal y saldrá de `proximas`.
