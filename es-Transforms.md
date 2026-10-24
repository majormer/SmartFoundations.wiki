[English](Transforms) · [Deutsch](de-Transforms) · [Español](es-Transforms) · [Français](fr-Transforms) · [Italiano](it-Transforms) · [日本語](ja-Transforms) · [한국어](ko-Transforms) · [Polski](pl-Transforms) · [Português (Brasil)](pt-BR-Transforms) · [Русский](ru-Transforms) · [Türkçe](tr-Transforms) · [简体中文](zh-Hans-Transforms) · [繁體中文](zh-Hant-Transforms) · [Български](bg-Transforms) · [Magyar](hu-Transforms) · [Norsk](no-Transforms) · [Українська](uk-Transforms) · [Tiếng Việt](vi-Transforms) · [العربية](ar-Transforms) · [فارسی](fa-Transforms) · [ไทย](th-Transforms)

> Las capturas compartidas muestran la interfaz en inglés.

# Transformaciones

Las transformaciones cambian la forma de una cuadrícula escalada. Son lo que convierte una fila o rectángulo simple en algo con huecos, cambios de altura, desplazamientos o arcos.

![Valores de Espaciado, Incrementos y Escalonado junto a la cuadrícula transformada](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/transforms.png)

## Elige cómo ajustar las transformaciones

Abre **K → Escalado → Colocación** para introducir directamente **Espaciado (m)**, **Incrementos (m)**, **Escalonado (m)** y **Escalonado Z (m)** en el Panel de Smart. Utiliza la fila **Rotación** de abajo para el ángulo por copia y su selector de progresión X/Y. El Panel mantiene los ejes X/Y/Z de la cuadrícula incluso con los controles Relativos al jugador activados.

Alternativamente, utiliza las teclas modificadoras con la rueda del ratón o el teclado numérico descritos a continuación. La interfaz HUD muestra la transformación activa, el eje objetivo y el valor mientras lo ajustas; no es un panel de entrada de valores separado. Con **Aplicar colocación inmediatamente** desactivado, las ediciones de geometría del Panel esperan a **Aplicar**. Aplicar actualiza la vista previa; disparar la Pistola de construcción FICSIT la construye.

## Espaciado

El Espaciado añade distancia extra entre cada copia.

Úsalo para:

- Filas de máquinas que necesitan espacio para cintas.
- Cimientos con huecos deliberados.
- Diseños de producción más limpios.

Controles:

- Mantén pulsado `;`.
- Utiliza `Num 8`, `Num 5` o la rueda del ratón.
- Pulsa `Num 0` para alternar entre el espaciado X, Y y Z.

## Incrementos

Los Incrementos suben o bajan cada fila o columna.

Úsalo para:

- Diseños de cimientos escalonados.
- Fábricas en terrazas.
- Trabajo con rampas y estructuras decorativas.

Controles:

- Mantén pulsado `I`.
- Utiliza `Num 8`, `Num 5` o la rueda del ratón.
- Pulsa `Num 0` para alternar entre el incremento X e Y.

## Escalonado

El escalonado desplaza filas o capas.

Úsalo para:

- Patrones de aspecto diagonal.
- Filas de máquinas desplazadas.
- Diseños de varias capas inclinados o angulados.

Controles:

- Mantén pulsado `Y`.
- Usa `Num 8`, `Num 5` o la rueda del ratón.
- Pulsa `Num 0` para alternar entre las familias de escalonado **Apilado** y **Plano**; vuelve a pulsar `Y` para cambiar la dirección dentro de una familia (`Num 9` / `Num 3` saltan directamente a Apilado o Plano).

## Rotación

La rotación coloca copias alrededor de un arco horizontal: cada copia tiene un poco más de guiñada que la anterior.

Úsalo para:

- Paredes curvas.
- Patrones de cimientos circulares.
- Arcos decorativos.

Controles:

- Mantén pulsado `,`.
- Usa `Num 8`, `Num 5` o la rueda del ratón para establecer el ángulo por copia.
- Pulsa `Num 0` (o usa el **selector X/Y en la fila de Rotación del panel Smart!**) para elegir a lo largo de qué eje de la cuadrícula se construye la rotación:
  - **X** (predeterminado) — la rotación se acumula a lo largo de las columnas, por lo que la **ruta** se curva a medida que se extiende.
  - **Y** — la rotación se acumula a lo largo de las filas, por lo que las **filas** se abren en abanico alrededor del eje vertical en su lugar.

La Rotación de cuadrícula crea un arco de guiñada horizontal; no añade una herramienta de arco vertical. La **rotación de pared** en los soportes de pared para tuberías/hipertubos es un control nativo separado de 45° que gira el propio soporte, incluidas las rutas verticales. Los pilares inclinados nativos también conservan su marco padre seleccionado cuando se repiten.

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
