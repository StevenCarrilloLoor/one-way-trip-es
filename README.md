# One Way Trip en español (parche no oficial)

Traducción de fans al español latinoamericano de **[One Way Trip](https://veiszstories.itch.io/onewaytrip)**, el mod de Veisz para Snoot Game. Todo el diálogo, la narración y las decisiones, de principio a fin y en los dos finales.

![Reed saluda a Anon, con el diálogo en español](capturas/01-reed.jpg)

> **Solo es el parche.** Aquí no hay ningún archivo del mod ni del juego: únicamente el archivo de traducción y sus instrucciones. El mod se descarga de la página de su autor.

> **Aviso de contenido.** One Way Trip es una historia para adultos: drogas, lenguaje fuerte, terror y sustos. La traducción no suaviza nada.

## Descarga

**[Descargar el parche (última versión)](../../releases/latest)**. Pesa menos de 100 KB.

Necesitas tener ya instalados:

- Snoot Game Patch 14 «Munich Agreement» para Windows.
- [One Way Trip 1.0](https://veiszstories.itch.io/onewaytrip), en la carpeta `game\mods\One Way Trip\`.

## Instalación

**No se reemplaza ni se borra ningún archivo.** El parche solo añade una carpeta nueva, `es`, dentro de la carpeta del mod que ya tienes.

1. Si todavía no tienes el mod, instálalo primero: descomprímelo dentro de `game\mods\`, de modo que exista `game\mods\One Way Trip\`.
2. Cierra el juego.
3. Descomprime el zip del parche (`OneWayTrip-ES-1.1.zip`). Dentro hay una carpeta llamada `One Way Trip`.
4. Copia esa carpeta `One Way Trip` dentro de `game\mods\`. Como ya existe una carpeta con ese nombre, las dos se combinan: si Windows pregunta si quieres combinarlas, di que sí. No te pedirá reemplazar archivos, porque no hay ninguno repetido. **Si ya tenías instalada una versión anterior de este parche**, sí preguntará si reemplazar: acepta. Solo se reemplaza el archivo del propio parche (`es\onewaytrip_es.rpy`), nunca los del mod.
5. Abre el juego. En el menú principal entra en **Options** (en español, **Opciones**) y, en el recuadro **Language** (**Lenguaje**), elige **Español**.
6. Vuelve al menú principal y entra en **Extras** → **Mods** → **One Way Trip**. La primera vez sale un aviso en inglés de que instalar mods es peligroso (*Installing mods is dangerous…*): es del juego, no del parche; acéptalo.

**Cómo saber que funcionó:** desde la primera línea del mod, la narración sale en español.

Así debe quedar:

```
SnootGame-Patch14-MunichAgreement-win\
└── game\
    └── mods\
        └── One Way Trip\              <- la carpeta del mod (ya la tenías)
            ├── assets\
            ├── script\
            ├── OneWayTrip_script.rpy
            ├── OneWayTrip_storyline.rpy
            └── es\                    <- lo único que añade el parche
                └── onewaytrip_es.rpy
```

Si prefieres hacerlo a mano, crea la carpeta `es` dentro de `game\mods\One Way Trip\` y mete ahí el archivo `onewaytrip_es.rpy`. Es lo mismo.

La primera vez que abras el juego aparecerá solo un archivo `onewaytrip_es.rpyc` junto al anterior. Es normal: lo crea el juego.

### Si algo no va

| Qué pasa | Qué hacer |
|---|---|
| Sigue en inglés y el juego estaba abierto cuando copiaste el parche | Ciérralo y vuelve a abrirlo |
| Sigue en inglés y el juego no está en español | **Options** (Opciones) → recuadro **Language** (Lenguaje) → **Español** |
| No encuentras el menú de mods | Está dentro de **Extras**, en el menú principal |
| Al abrir el juego sale una pantalla de error | Cierra el juego, quita el parche (ver «Para quitarlo») y [abre un aviso](../../issues) con una captura del error |
| La carpeta quedó una dentro de otra (`One Way Trip\One Way Trip\es\`) | Sube la carpeta `es` un nivel, como en el esquema |
| Sigue en inglés y la carpeta del mod tiene otro nombre | Debe llamarse exactamente `One Way Trip` |

### Para quitarlo

Cierra el juego y borra la carpeta `game\mods\One Way Trip\es\`. El mod vuelve a verse en inglés y no cambia nada más.

## Así se ve

| | |
|---|---|
| ![La narración del principio, en español](capturas/02-narracion.jpg) | ![Reed hablando de pizza, en español](capturas/03-pizza.jpg) |

Capturas del juego con el parche puesto, del principio de la historia para no destripar nada. El arte de los personajes es de Veisz y los fondos son de Snoot Game (Cavemanon, CC BY-SA 4.0).

## Qué está traducido

| Parte | Estado |
|---|---|
| Diálogo y narración | Las 949 líneas |
| Decisiones | Las 2 |
| Rótulos de los dos finales | Con subtítulo en español |
| Créditos finales | Sin tocar: son un dibujo firmado por el autor. Su traducción está en las notas |

Los términos del universo (carfe, skinnie, «Jesús Raptor»...) siguen a la traducción al español que ya trae Snoot Game, para que el mod suene igual que el juego.

Las [notas del traductor](NOTAS-DEL-TRADUCTOR.md) explican las referencias que el español no puede cargar solo. La segunda parte tiene spoilers y está avisado.

## Hecha con IA, y qué quiere decir eso

Esta traducción la hizo una inteligencia artificial (Claude, de Anthropic), dirigida y publicada por un fan. Va dicho de entrada para que sepas qué estás descargando.

No es una traducción automática frase por frase. Se trabajó así:

- Se leyó el guion entero antes de traducir, para mantener la voz de cada personaje y las frases que vuelven a lo largo de la historia.
- Dos revisiones independientes, también con IA, compararon cada línea con el original. Se aplicaron 47 correcciones.
- Para la versión 1.1 se hizo una pasada de naturalidad: se reescribieron 80 líneas que eran fieles al inglés pero no sonaban a español hablado, sin cambiar lo que dicen.
- Se recorrieron los dos finales dentro del juego real para comprobar que todo sale en español y que ningún texto se sale del cuadro.

Lo que no tiene es una corrección completa hecha por una persona, así que puede quedar alguna frase rara o un matiz perdido. Si encuentras algo, [abre un aviso](../../issues) con la frase y se corrige.

## Versiones

| Versión | Qué cambió |
|---|---|
| 1.1 | Pasada de naturalidad: 80 líneas reescritas para que suenen a español hablado (calcos del inglés, giros que obligaban a releer) y una corrección de sentido. Ninguna decisión ni final cambia. |
| 1.0 | Primera versión: todo el guion y los dos finales. |

## Créditos

- **One Way Trip:** [Veisz](https://veiszstories.itch.io/onewaytrip) (mod, arte, animación, guion y programación), con música de HikariKam y PrKo. Los créditos completos están dentro del mod.
- **Snoot Game:** [Cavemanon](https://git.cavemanon.xyz/Cavemanon/SnootGame).
- **Traducción:** hecha con Claude (Anthropic) y publicada por un fan. Es gratis y no hay donaciones ni nada que comprar: se hizo por gusto, para que el mod se pueda disfrutar en nuestro idioma.

Este parche no es oficial ni tiene relación con los autores. Si eres Veisz y prefieres que se retire, o quieres incluirlo en el mod, basta con decirlo.

## Licencia

El mod y su texto original son de Veisz. Snoot Game comparte su contenido bajo CC BY-SA 4.0, y esta traducción se ofrece en esos mismos términos: puedes copiarla y mejorarla dando crédito y manteniendo la licencia. El texto completo está en [LICENSE](LICENSE).

---

**English:** Unofficial Latin American Spanish fan translation patch for Veisz's *One Way Trip*, a Snoot Game mod. AI-made (Claude), reviewed, polished for natural Spanish and tested in-engine; not human-proofread. It adds a single translation file inside the mod folder and does not include, replace or modify any mod file. All credit for the original work belongs to its authors.
