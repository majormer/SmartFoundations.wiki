[English](Controller-and-Steam-Deck) · [Deutsch](de-Controller-and-Steam-Deck) · [Español](es-Controller-and-Steam-Deck) · [Français](fr-Controller-and-Steam-Deck) · [Italiano](it-Controller-and-Steam-Deck) · [日本語](ja-Controller-and-Steam-Deck) · [한국어](ko-Controller-and-Steam-Deck) · [Polski](pl-Controller-and-Steam-Deck) · [Português (Brasil)](pt-BR-Controller-and-Steam-Deck) · [Русский](ru-Controller-and-Steam-Deck) · [Türkçe](tr-Controller-and-Steam-Deck) · [简体中文](zh-Hans-Controller-and-Steam-Deck) · [繁體中文](zh-Hant-Controller-and-Steam-Deck) · [Български](bg-Controller-and-Steam-Deck) · [Magyar](hu-Controller-and-Steam-Deck) · [Norsk](no-Controller-and-Steam-Deck) · [Українська](uk-Controller-and-Steam-Deck) · [Tiếng Việt](vi-Controller-and-Steam-Deck) · [العربية](ar-Controller-and-Steam-Deck) · [فارسی](fa-Controller-and-Steam-Deck) · [ไทย](th-Controller-and-Steam-Deck)

# Controlador y Steam Deck (Experimental)

> ⚠️ **Experimental / contribución de la comunidad.** Smart! se creó para teclado + ratón y
> no tiene *asignaciones* de controlador oficiales — asignas sus teclas con **Steam Input** (el editor
> de diseño de controlador por juego de Steam). Desde la versión **34.2.0**, el mod incluye
> una configuración hecha para controladores: **Tocar para alternar modos de transformación** (ver abajo), que hace
> que un menú radial de Steam Input controle los modos de Smart! de forma nativa.
> Los comentarios y mejores diseños son muy bienvenidos en el canal #help de [Discord](https://discord.gg/SgXY4CwXYw).

## Por qué esto funciona sin conflictos

El modo de construcción del juego base de Satisfactory solo usa los **botones frontales, gatillos, cruceta y palancas analógicas**.
Deja las superficies más útiles de Steam Deck **completamente libres**: ambos **trackpads**, los cuatro
**paddles traseros** (L4/L5/R4/R5) y el **giroscopio**. Pon cada asignación de Smart! en esas superficies no utilizadas y
deja los botones nativos en paz, y Smart! añade **cero conflictos** con la construcción y el movimiento normales.

> Si alguna vez ves que las acciones nativas del controlador se "rompen" después de configurar esto, casi siempre es
> porque un botón *nativo* se remapeó en Steam Input — no el mod. Mantén ABXY / gatillos / cruceta
> en sus valores predeterminados y solo añade asignaciones de Smart! a los trackpads, paddles y giroscopio.

## La asignación más importante: el Panel de Smart

Lo de mayor impacto que puedes hacer es asignar **un botón al Panel de Smart** (tecla predeterminada `K`).
El Panel es un formulario completo en pantalla que navegas con la palanca + `A`, y expone **cada** función de Smart!
— todos los ejes de escalado, espaciado, incrementos, escalonado, rotación, receta, restauración e interruptores — con
**ninguna necesidad de mantener pulsadas las teclas**. Si no haces nada más, esto solo hace que Smart! sea usable con un controlador.

## Navegación de tareas de Smart! 35

La misma asignación de `K` ahora abre la ventana compartida de Escalado / Recorrido / Mejorar / Restaurar. Las tareas disponibles dependen del edificio seleccionado. Mantén disponible una asignación de puntero para las pestañas de tareas, controles numéricos y los pequeños botones de ayuda. Asigna `F8` si quieres el editor de diseño HUD/Cámara. Estas adiciones no reemplazan tu diseño existente de Steam Input; el uso del controlador sigue siendo experimental.

## Diseño recomendado para Steam Deck

| Superficie | Vinculación de Smart! |
|---|---|
| **R5** (paleta trasera) | **Panel Smart** — teclado `K` (acceso completo a funciones) |
| **L4** (mantener) | Modificador de eje X — mantener teclado `X` |
| **L5** (mantener) | Modificador de eje Y — mantener teclado `Z` |
| **L4 + L5** (mantener ambos) | Eje Z — `X` + `Z` juntos |
| **R4** (mantener) | Desmontaje masivo — mantener `Left Ctrl` |
| **Trackpad derecho — deslizar** | Emulación de rueda del ratón → ajusta el eje seleccionado / modo activo (y rotación nativa cuando no hay modo activo) |
| **Trackpad izquierdo — radial** | El teclado numérico: `Num 8`/`Num 5` (X ±), `Num 6`/`Num 4` (Y ±), `Num 9`/`Num 3` (Z ±), `Num 0` (cambiar eje), `Num 1` (alternar flechas) |
| **Trackpad derecho — clic** | Radial de "Modos Smart": `;` `I` `Y` `,` `U` — activa **Alternar modos de transformación con toque** y cada selección fija su modo (ver abajo) |
| **Giroscopio** *(opcional)* | Apuntado con ratón para una puntería fina de la Pistola de construcción FICSIT |

Con solo las paletas + dos trackpads, obtienes: todo el escalado discreto (radial del pad izquierdo), escalado
continuo (paleta + rueda del pad derecho), cambio de eje, alternar flechas, desmontaje masivo, y — a través del Panel
en R5 — literalmente todo lo demás. Los controles nativos de movimiento/construcción permanecen en los botones normales.

## Configuración paso a paso (Steam Input)

1. En Steam, selecciona Satisfactory → **⚙ (Configuración del mando)** → **Editar diseño**.
2. Comienza desde la plantilla integrada **Mando** para preservar los controles de construcción nativos.
3. Activa los **Botones de agarre traseros** para el conjunto de acciones de construcción.
4. Asigna las paletas: **R5** → `K`; **L4** → `X` (mantener); **L5** → `Z` (mantener); **R4** → `Left Ctrl`
   (mantener). (L4 + L5 pulsados juntos envían naturalmente `X` + `Z` = el eje Z.)
5. **Trackpad izquierdo** → añade un **Menú radial**, 8 elementos, vinculados a `Num 8`, `Num 5`, `Num 6`, `Num 4`,
   `Num 9`, `Num 3`, `Num 0`, `Num 1`. Etiqueta como X+, X−, Y+, Y−, Z+, Z−, Cambiar eje, Flechas.
6. **Trackpad derecho** → establece el comportamiento de **toque** en **Rueda del ratón** (esto controla el escalado en vivo y
   los cambios de valor). Opcionalmente, establece el comportamiento de **clic** en un segundo radial para modos (ver abajo).
7. *(Opcional)* establece el **Giroscopio** en "Como ratón", activado tras un botón o toque de trackpad, para puntería fina.
8. **Guarda**, y si lo deseas, **Exporta/Publica** como diseño comunitario para que otros puedan usarlo.

## Modos de transformación en mando: Alternar con toque

Los **modos** de transformación de Smart! — Espaciado (`;`), Incrementos (`I`), Escalonado (`Y`), Rotación (`,`),
Receta (`U` en una fábrica) — normalmente se **activan manteniendo**: mantienes la tecla mientras desplazas.
Una selección radial de Steam Input es un *toque* momentáneo, por lo que un radial no puede mantener una tecla por ti. Eso es
para lo que sirve la configuración **Alternar modos de transformación con toque** *(Mods → Smart! →
Comportamiento de construcción, desactivado por defecto; añadido en 34.2.0 —
[issue #482](https://github.com/majormer/SmartFoundations/issues/482))*.

Con la configuración **activada**:

- **Toca una tecla de modo una vez** → el modo se **activa** y permanece activo. Desplaza el trackpad derecho
  (rueda del ratón) para ajustar; el `Num 0` del radial del teclado numérico sigue cambiando el eje/objetivo del modo.
- **Toca la misma tecla de nuevo** → el modo se **desactiva** y se libera el holograma.
- **Toca una tecla de modo diferente** → **cambia** directamente de modo — exactamente lo que un radial de "Modos Smart"
  quiere. Un radial con `;` `I` `Y` `,` `U` te da toda la superficie modal, toque a toque.
- El HUD muestra el modo activo de la misma manera que lo hace para una tecla mantenida, por lo que siempre ves qué
  cambiará un desplazamiento.

Cosas que siempre liberan un modo fijado (para que no te quedes atrapado en uno): guardar la Pistola de construcción FICSIT,
salir del modo construcción, cambiar a un **edificio diferente**, o abrir cualquier panel de Smart!.
Colocar un edificio y continuar con el *mismo* edificio mantiene el modo activo — igual que si mantuvieras
la tecla durante la colocación.

Algunos límites a conocer:

- `U` se fija solo en **fábricas** (Modo Receta). En divisores/uniones, uniones, soportes y
  postes de electricidad, `U` abre el asistente de configuración de Auto-Conexión y permanece como mantener-para-usar — vincúlalo a una
  paleta que puedas mantener si usas mucho esa superficie (o usa el Panel Smart, que lo cubre todo).
- Con la configuración **desactivada**, todo se comporta exactamente como siempre — mantenimientos, más el
  gesto rápido de volver a tocar una tecla mantenida que cambia el objetivo. (En alternar con toque, volver a tocar sale
  del modo en su lugar; usa `Num 0` en el radial del pad izquierdo para cambiar objetivos.)
- **Si algo parece incorrecto, simplemente desactiva la configuración** — es totalmente autónoma, y
  el comportamiento clásico de mantener regresa instantáneamente. Luego, por favor, dinos en #help qué pasó.

El **Panel Smart** (R5 → `K`) sigue siendo la alternativa sin configuración: cada modo y valor en un
formulario, sin mantener, sin fijar, funciona independientemente de esta configuración.

## Variante de Steam Controller (original)

El Steam Controller original solo tiene **dos** paddles de agarre, una palanca y dos trackpads (el izquierdo
clicable), por lo que depende más del Panel:

- **Grip izquierdo** → `X` (modificador de eje)  •  **Grip derecho** → `K` (Panel Smart)
- **Trackpad izquierdo (clic radial)** → el radial de números del teclado numérico (como arriba)
- **Trackpad derecho** → rueda del ratón (ajuste en vivo) — ya es el pad de "ratón"
- Usa un **Cambio de modo** (mantén el grip izquierdo) para exponer un segundo radial para las teclas de modo + `Left Ctrl`
  Desmontar

## Curiosidades conocidas

- **Las indicaciones de entrada pueden parpadear** entre iconos de mando y teclado/ratón: las asignaciones de Smart! son
  teclas de teclado enviadas por Steam Input, por lo que Satisfactory ve una entrada "mixta". Solo es cosmético.
- **El desplazamiento del trackpad puede sentirse brusco** (giros arriba/abajo) dependiendo de tu configuración de la Rueda del ratón —
  intenta bajar la sensibilidad de la rueda o cambiar el pad a una *región* de rueda de desplazamiento en lugar de
  deslizar. Se está considerando una alternativa de deslizamiento direccional.
- ¿Encontraste algo más? Cuéntanoslo en #help — esta página evoluciona con tus informes.

## Créditos

La comunidad fue pionera en esto — un gran agradecimiento a **BartekS**, cuyo diseño de Steam `Smart! combos` y
experimentación dieron forma al mapeo anterior, y a **The teacher** por impulsar el uso de Deck en fábricas grandes.
Si creas un mejor diseño, compártelo en #help.

---

_Última actualización: 2026-10-20 · Smart! v35.0.0 / Smart Camera v2.0.0 (borrador de lanzamiento)_

---

<!-- localized-navigation -->

**Smart!**

[Inicio](es-Home) · [Inicio rápido](es-Quick-Start) · [Vídeos y tutoriales](es-Videos-and-Tutorials) · [Controles](es-Controls) · [Mando y Steam Deck](es-Controller-and-Steam-Deck) · [Panel de Smart y HUD](es-Smart-Panel-and-HUD) · [Preguntas frecuentes](es-FAQ) · [Galería de funciones](es-Feature-Gallery) · [Galería de construcciones](es-Buildable-Gallery)

**Funciones**

[Asistencia de Smart](es-Smart-Assistance) · [Escalado de cuadrícula](es-Grid-Scaling) · [Transformaciones](es-Transforms) · [Autoconexión](es-Auto-Connect) · [Autoconexión asistida por elevación](es-Lift-Assisted-Auto-Connect) · [Cuadrículas de cinta elevadora](es-Conveyor-Lift-Grids) · [Extractores de agua](es-Water-Extractors) · [Planos](es-Blueprints) · [Extensión](es-Extend) · [Recorrido de Smart](es-Smart-Walking) · [Restaurar Smart](es-Smart-Restore) · [Mejorar Smart](es-Smart-Upgrade) · [Desmontar Smart](es-Smart-Dismantle) · [Smart Camera](es-Smart-Camera) · [Integración de cámara para autores de mods](es-Smart-Camera-Integration)

**Referencia**

[Glosario](es-Glossary) · [Edificios compatibles](es-Supported-Buildings) · [Referencia de ajustes](es-Settings-Reference) · [Compatibilidad y multijugador](es-Compatibility-and-Multiplayer) · [Preguntas frecuentes](es-FAQ) · [Historial y créditos](es-History-and-Credits) · [Apoyar el desarrollo](es-Support-Development) · [Solución de problemas](es-Troubleshooting) · [Lista de comprobación de capturas](es-Screenshot-Checklist)
