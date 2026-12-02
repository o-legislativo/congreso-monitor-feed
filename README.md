# Congreso Monitor Feed

Archivo JSON privado con el estado de la sesión del Pleno del Congreso de la República de Guatemala que está en curso o, si aún no empieza, la próxima ya convocada. Lo actualiza el monitor cada vez que hay un cambio real (apertura, quórum, intervención, votación, moción o cierre).

El archivo canónico es `resumenes.json`. Este repositorio debe permanecer **privado**.

## Cómo leerlo (solo desde su servidor)

No lea este archivo desde el navegador del visitante: un token en una página web queda expuesto. La lectura debe hacerla el servidor del Observatorio, con un token de acceso personal de GitHub de grano fino (*fine-grained personal access token*), limitado a este repositorio y con permiso **Contents: Read-only**.

Dirección de la API:

```
https://api.github.com/repos/o-legislativo/congreso-monitor-feed/contents/resumenes.json
```

Cabeceras:

```
Accept: application/vnd.github.raw+json
Authorization: Bearer <token>
```

Ejemplo:

```bash
curl -sS \
  -H "Accept: application/vnd.github.raw+json" \
  -H "Authorization: Bearer $GITHUB_TOKEN" \
  "https://api.github.com/repos/o-legislativo/congreso-monitor-feed/contents/resumenes.json"
```

Cómo crear el token (en la cuenta @o-legislativo): Settings → Developer settings → Personal access tokens → Fine-grained tokens. Repositorio: solo `congreso-monitor-feed`. Permiso: Contents = Read-only. Guarde el token en el servidor, no en el código de la página.

## Esquema (versión 2)

El esquema copia el de los archivos de ejemplo `ejemplo_en_curso.json` (sesión abierta) y `ejemplo_levantada.json` (sesión cerrada). Un solo objeto describe **una** sesión del Pleno.

Campos de primer nivel:

| Campo | Uso |
| --- | --- |
| `version` | Siempre `2`. |
| `actualizado` | Fecha y hora ISO-8601 de Guatemala (`-06:00`) del último cambio real al archivo. |
| `sesion` | Identidad y estado de la sesión. |
| `punto_actual` | `id` del punto en discusión, o `null` si no hay uno. |
| `inicio_punto` | Solo en una sesión `en_curso` cuando ya empezó un punto: hora en que se inició ese punto. Se omite si la sesión está `convocada` o `levantada`. |
| `agenda_modificada` | `null` si el orden del día no ha cambiado. Si una moción lo altera: `{ "hora", "motivo" }`. |
| `agenda` | Puntos en el orden vigente (el de la convocatoria, o el modificado por moción). |
| `eventos` | Lista cronológica de lo ocurrido en la sesión. Vacía hasta que la sesión abre. |
| `resumen_cierre` | Solo cuando la sesión está `levantada`: `{ "texto", "puntos_clave" }`. No se incluye antes del cierre. |

### `sesion`

```json
{
  "nombre": "4a. sesión extraordinaria",
  "fecha": "2026-12-03",
  "estado": "convocada",
  "inicio": null,
  "fin": null
}
```

- `inicio` y `fin` son la hora real de apertura y de levantamiento, no la hora convocada. Mientras la sesión no ha empezado, ambos son `null`.
- `estado` en los ejemplos de referencia solo admite `en_curso` y `levantada`. Esos dos valores no describen una sesión que aún no comienza. Por eso, **antes de la apertura** este archivo usa el valor adicional `convocada`. No se usan `en_curso` ni `levantada` de forma anticipada. Cuando el Pleno abra, `estado` pasará a `en_curso` y, al levantarse, a `levantada`.

### Puntos de `agenda`

Dos tipos, como en los ejemplos:

- `tipo: "iniciativa"`: `id`, `iniciativa` (número en texto), `etapa`, `estado`, y de forma opcional `movido` (si una moción cambió su lugar). Este feed añade el campo opcional `titulo`, tomado del orden del día oficial, para que se pueda mostrar el nombre de la iniciativa y no solo el número.
- `tipo: "otro"`: `id`, `titulo`, `estado`, y de forma opcional `descripcion`.

`estado` de un punto, según los ejemplos:

- `pendiente`
- `en_discusion`
- `conocido`
- `aprobado`

Otros desenlaces reales (rechazado, devuelto a comisión, etc.) se registrarán con el término que corresponda en la sesión, sin inventar resultados.

`etapa` reproduce la etapa del orden del día, por ejemplo `presentación al Pleno`, `primer debate`, `segundo debate`, `tercer debate`, `tercer debate por artículos y redacción final`, `discusión por artículos y redacción final`.

El punto en curso se marca con `punto_actual` (su `id`) y, en la agenda, con `estado: "en_discusion"`.

### `eventos`

Cada evento tiene al menos `id` (`e1`, `e2`, …), `hora` (ISO-8601 con `-06:00`) y `tipo`. Campos adicionales según el tipo, igual que en los ejemplos:

| `tipo` | Campos habituales |
| --- | --- |
| `inicio` | `texto`, opcional `fuente` |
| `quorum` | `texto`, `presentes` (número de diputados) |
| `debate` | `punto` (id del punto), `texto` |
| `intervencion` | `punto`, `orador` (`nombre`, `bancada`, `postura` = `a_favor` o `en_contra`, a veces `cargo`), `texto`, opcional `fuente` |
| `mocion` | `texto`, `orador` (`nombre`, `bancada`) |
| `votacion` | `texto`, `votos` (`favor`, `contra`, `ausentes`), `resultado`; `punto` si la votación es de un punto de la agenda |
| `cierre` | `texto` |

No se publican eventos de muestra ni hechos que no hayan ocurrido en la sesión.

### `resumen_cierre` (solo sesión `levantada`)

- `texto`: un párrafo de 3 a 5 oraciones con lo más importante (qué se aprobó, si cambió la agenda, qué quedó pendiente). Solo hechos de la sesión.
- `puntos_clave`: lista breve de esos hechos.

## Contenido inicial de este archivo

Hoy no hay plenaria. El archivo describe la **4a. sesión extraordinaria** convocada para el jueves 3 de diciembre de 2026 a las 10:00 (hora de Guatemala), con el orden del día publicado por [@CongresoGuate](https://x.com/CongresoGuate/status/2127844501121360346). La agenda está completa y todos los puntos figuran como `pendiente`. `eventos` está vacío. La 5a. sesión extraordinaria (viernes 4 de diciembre, 10:00) se publicará en este mismo archivo cuando corresponda, después de la del jueves o en su lugar si la del jueves ya se levantó.
