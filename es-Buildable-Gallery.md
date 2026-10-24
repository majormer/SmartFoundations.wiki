[English](Buildable-Gallery) · [Deutsch](de-Buildable-Gallery) · [Español](es-Buildable-Gallery) · [Français](fr-Buildable-Gallery) · [Italiano](it-Buildable-Gallery) · [日本語](ja-Buildable-Gallery) · [한국어](ko-Buildable-Gallery) · [Polski](pl-Buildable-Gallery) · [Português (Brasil)](pt-BR-Buildable-Gallery) · [Русский](ru-Buildable-Gallery) · [Türkçe](tr-Buildable-Gallery) · [简体中文](zh-Hans-Buildable-Gallery) · [繁體中文](zh-Hant-Buildable-Gallery) · [Български](bg-Buildable-Gallery) · [Magyar](hu-Buildable-Gallery) · [Norsk](no-Buildable-Gallery) · [Українська](uk-Buildable-Gallery) · [Tiếng Việt](vi-Buildable-Gallery) · [العربية](ar-Buildable-Gallery) · [فارسی](fa-Buildable-Gallery) · [ไทย](th-Buildable-Gallery)

> Las capturas compartidas muestran la interfaz en inglés.

# Galería de edificios

Estos ejemplos se centran en construcciones con un comportamiento de colocación o de estado seleccionado distinto. Las fábricas ordinarias que comparten los mismos controles no necesitan un ejemplo separado para cada máquina o nivel. Consulta [Edificios compatibles](es-Supported-Buildings) para ver el alcance y [Galería de funciones](es-Feature-Gallery) para ver los flujos de trabajo completos.

## Cintas elevadoras

Las [Cuadrículas de cintas elevadoras](es-Conveyor-Lift-Grids) repiten la altura y dirección nativas elegidas.

![Las cintas elevadoras conservan la altura y dirección seleccionadas en la cuadrícula.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-grid.png)

Las cintas elevadoras conservan la altura y dirección seleccionadas en la cuadrícula.

## Soportes de pared

Los soportes de pared nativos para Tubería y Hipertubo exponen incrementos de rotación de 45°. La cuadrícula Y sigue la rotación del padre seleccionada, incluidas las rutas verticales. Los ejes del panel permanecen en X/Y/Z absolutos; los controles Relativos al jugador asignan la rueda y las teclas a esos ejes. Consulta [Controles](es-Controls) y [Conexión automática](es-Auto-Connect).

![Soportes de pared para tubería a 45°, con la tubería de conexión siguiendo su orientación.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/pipe-wall-rotation.png)

Soportes de pared para tubería a 45°, con la tubería de conexión siguiendo su orientación.

![Soportes de pared para hipertubo y su vista previa de conexión a 45°.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/hypertube-wall-rotation.png)

Soportes de pared para hipertubo y su vista previa de conexión a 45°.

## Vigas, escaleras y Plataformas de salto

Selecciona primero la longitud, altura o ángulo de lanzamiento nativos. Las copias conservan ese estado elegido.

![La longitud de viga seleccionada se repite a través de la cuadrícula.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/beam-length.png)

La longitud de viga seleccionada se repite a través de la cuadrícula.

![La altura de escalera seleccionada se repite, en lugar de restablecerse para cada copia.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/ladder-height.png)

La altura de escalera seleccionada se repite, en lugar de restablecerse para cada copia.

![Las copias de Plataformas de salto conservan el ángulo de lanzamiento elegido; la vista previa de la trayectoria permanece visible.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/jump-pad-angle.png)

Las copias de Plataformas de salto conservan el ángulo de lanzamiento elegido; la vista previa de la trayectoria permanece visible.

## Carteles

La misma matriz X/Z se ve de frente en ambas imágenes. El ajuste de soportes de cartel cambia los soportes nativos aplicables sin cambiar la cuadrícula.

![La misma cuadrícula de carteles plana X/Z con los soportes de cartel ajustados a Auto.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/sign-supports-auto.png)

La misma cuadrícula de carteles plana X/Z con los soportes de cartel ajustados a Auto.

![La misma cuadrícula de carteles y punto de vista con los soportes de cartel ajustados a Ninguno.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/sign-supports-none.png)

La misma cuadrícula de carteles y punto de vista con los soportes de cartel ajustados a Ninguno.

## Pilares nativos

La cuadrícula sigue el marco de pilar nativo seleccionado. Los ejes del panel son el marco de la construcción; la retroalimentación de la rueda/teclas debe coincidir con él. Los contenidos de planos inclinados externamente son un caso aparte.

![Las copias de pilares nativos conservan el marco compuesto seleccionado. Esto no implica una pendiente longitudinal.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/native-pillar-frame.png)

Las copias de pilares nativos conservan el marco compuesto seleccionado. Esto no implica una pendiente longitudinal.

## Ventiladores, rejillas de ventilación y esquinas de techo

Un punto de vista elevado hace visibles la geometría del suelo y la repetición. Las restricciones de montaje nativas siguen vigentes.

![Una vista elevada hace visibles los cuatro Ventiladores montados en el suelo.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/fan-grid.png)

Una vista elevada hace visibles los cuatro Ventiladores montados en el suelo.

![Cuatro rejillas de ventilación nativas vistas desde arriba junto a los controles de colocación.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vent-grid.png)

Cuatro rejillas de ventilación nativas vistas desde arriba junto a los controles de colocación.

![Esquinas interiores de techo repetidas con su forma nativa seleccionada.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/roof-corners.png)

Esquinas interiores de techo repetidas con su forma nativa seleccionada.

### Ventiladores y rejillas de ventilación en paredes

Selecciona primero una posición válida en la pared y después ajusta la cuadrícula y la separación en **K → Escalado** o con la rueda/el teclado numérico. El HUD muestra las mismas cantidades y separaciones.

![Dos vistas previas de Ventilador grande montadas en una pared, con 1 m de separación adicional en Y. Smart! repite la orientación de montaje seleccionada.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/fan-wall-grid.png)

Dos vistas previas de Ventilador grande montadas en una pared, con 1 m de separación adicional en Y. Smart! repite la orientación de montaje seleccionada.

![Dos vistas previas de Rejilla de ventilación grande montadas en una pared, con la misma separación de 1 m. Siguen aplicándose las restricciones de colocación del juego.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vent-wall-grid.png)

Dos vistas previas de Rejilla de ventilación grande montadas en una pared, con la misma separación de 1 m. Siguen aplicándose las restricciones de colocación del juego.

## Agujeros de suelo

Coloca un Agujero de suelo para cinta elevadora sobre una superficie válida de cimiento y repítelo con **K → Escalado** o los controles habituales de cuadrícula. Examina los agujeros desde arriba para ver las posiciones de destino. Esto repite los agujeros del suelo; no crea un elevador conectado a través de ellos.

![Dos vistas previas de Agujero de suelo para cinta elevadora se repiten sobre el cimiento. El HUD muestra una cuadrícula de 2×1×1; los agujeros aún no están construidos.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/floor-hole-grid.png)

Dos vistas previas de Agujero de suelo para cinta elevadora se repiten sobre el cimiento. El HUD muestra una cuadrícula de 2×1×1; los agujeros aún no están construidos.

## Ascensor

Smart! puede repetir un nuevo ensamblaje de Ascensor usando su altura seleccionada y la disposición de paradas de planta, por lo que no tienes que configurar cada copia por separado. Cuando posteriormente alargues un hueco de ascensor existente construido con Smart usando los controles normales del juego, permanece en su grupo original de Smart Desmontar, incluso después de guardar y cargar.

Las paradas de planta son parte del ensamblaje; no se pueden escalar de forma independiente. Usa los controles nativos para alargar un hueco de ascensor. Se aplican las reglas de colocación, costes de materiales y requisitos de energía normales.

![Una vista previa de Ascensor de 2×1×1 repite el conjunto seleccionado de 5 m. El Panel de escalado controla la cuadrícula y la separación.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/elevator-selected-height.png)

Una vista previa de Ascensor de 2×1×1 repite el conjunto seleccionado de 5 m. El Panel de escalado controla la cuadrícula y la separación.

## Extractores de agua

Consulta [Extractores de agua](es-Water-Extractors) para el escalado horizontal, Extensión y Restauración. Cada elemento hijo debe superar las comprobaciones de profundidad del agua y terreno; las copias preservan la geometría conectada capturada.

![Una vista previa horizontal de Smart con dos Extractores de agua junto a sus controles de Escalado, con la repetición vertical desactivada.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-horizontal-grid.png)

Esta vista previa **2×1×1** repite dos Extractores de agua horizontalmente en agua real. Ambos destinos pasaron la validación de colocación; **Cuadrícula Z** y **Espaciado Z** están desactivados. Las vistas previas azules no están construidas y no se muestra ningún colector de tuberías. La conexión en cadena de energía está activada en este ejemplo.

![Dos Extractores de agua repetidos horizontalmente con ramales cortos de Auto-Connect hacia una tubería común.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-connected-manifold.png)

Dos Extractores de agua repetidos horizontalmente con ramales cortos de Auto-Connect hacia una tubería común.

## FICSIVIDAD

Estas familias requieren sus recetas estacionales nativas normales. Smart no hace que el evento esté disponible todo el año. Los ejemplos muestran Bastones de caramelo, Coronas, Muñecos de nieve, Dispensadores de nieve, Árboles gigantes y Cañones de nieve; las formas nativas seleccionadas, los costes de materiales y las restricciones de colocación siguen aplicándose.

![Vistas previas de Bastones de caramelo estacionales.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/candy-canes.png)

Vistas previas de Bastones de caramelo estacionales.

![Vistas previas de Coronas vistas desde arriba para que su geometría de anillo sea visible.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/wreath-grid.png)

Vistas previas de Coronas vistas desde arriba para que su geometría de anillo sea visible.

![Vistas previas de Muñecos de nieve estacionales.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/snowmen.png)

Vistas previas de Muñecos de nieve estacionales.

![Una vista elevada de vistas previas de Dispensadores de nieve estacionales.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/snow-dispenser-grid.png)

Una vista elevada de vistas previas de Dispensadores de nieve estacionales.

![El árbol estacional nativo completo. El amarillo es una advertencia nativa de espacio libre, no una variante diferente del árbol.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/giant-tree.png)

El árbol estacional nativo completo. El amarillo es una advertencia nativa de espacio libre, no una variante diferente del árbol.

![Vistas previas de Cañones de nieve estacionales.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/snow-cannons.png)

Vistas previas de Cañones de nieve estacionales.

---

_Última actualización: 2026-10-22 · Smart! v35.0.0 / Smart Camera v2.0.0 (borrador de lanzamiento)_

---

<!-- localized-navigation -->

**Smart!**

[Inicio](es-Home) · [Inicio rápido](es-Quick-Start) · [Vídeos y tutoriales](es-Videos-and-Tutorials) · [Controles](es-Controls) · [Mando y Steam Deck](es-Controller-and-Steam-Deck) · [Panel de Smart y HUD](es-Smart-Panel-and-HUD) · [Preguntas frecuentes](es-FAQ) · [Galería de funciones](es-Feature-Gallery) · [Galería de construcciones](es-Buildable-Gallery)

**Funciones**

[Asistencia de Smart](es-Smart-Assistance) · [Escalado de cuadrícula](es-Grid-Scaling) · [Transformaciones](es-Transforms) · [Autoconexión](es-Auto-Connect) · [Autoconexión asistida por elevación](es-Lift-Assisted-Auto-Connect) · [Cuadrículas de cinta elevadora](es-Conveyor-Lift-Grids) · [Extractores de agua](es-Water-Extractors) · [Planos](es-Blueprints) · [Extensión](es-Extend) · [Recorrido de Smart](es-Smart-Walking) · [Restaurar Smart](es-Smart-Restore) · [Mejorar Smart](es-Smart-Upgrade) · [Desmontar Smart](es-Smart-Dismantle) · [Smart Camera](es-Smart-Camera) · [Integración de cámara para autores de mods](es-Smart-Camera-Integration)

**Referencia**

[Glosario](es-Glossary) · [Edificios compatibles](es-Supported-Buildings) · [Referencia de ajustes](es-Settings-Reference) · [Compatibilidad y multijugador](es-Compatibility-and-Multiplayer) · [Preguntas frecuentes](es-FAQ) · [Historial y créditos](es-History-and-Credits) · [Apoyar el desarrollo](es-Support-Development) · [Solución de problemas](es-Troubleshooting) · [Lista de comprobación de capturas](es-Screenshot-Checklist)
