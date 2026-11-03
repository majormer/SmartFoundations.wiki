[English](Extend) · [Deutsch](de-Extend) · [Español](es-Extend) · [Français](fr-Extend) · [Italiano](it-Extend) · [日本語](ja-Extend) · [한국어](ko-Extend) · [Polski](pl-Extend) · [Português (Brasil)](pt-BR-Extend) · [Русский](ru-Extend) · [Türkçe](tr-Extend) · [简体中文](zh-Hans-Extend) · [繁體中文](zh-Hant-Extend) · [Български](bg-Extend) · [Magyar](hu-Extend) · [Norsk](no-Extend) · [Українська](uk-Extend) · [Tiếng Việt](vi-Extend) · [العربية](ar-Extend) · [فارسی](fa-Extend) · [ไทย](th-Extend)

> Las capturas compartidas muestran la interfaz en inglés.

# Extensión

La Extensión es para copiar algo que ya funciona.

En lugar de construir otra fila en blanco, apuntas a un módulo de fábrica existente y Smart! previsualiza la siguiente copia de ese módulo.

## Cuándo usar la Extensión

Usa Extensión cuando ya hayas construido:

- Un constructor con cintas y electricidad.
- Un segmento de línea de horno.
- Un módulo de colector.
- Un bloque de producción conectado por tuberías.

Deja que Smart! continúe el patrón.

## Uso básico

1. Construye un módulo funcional manualmente y equipa el mismo tipo de edificio en la Pistola de construcción FICSIT.
2. Abre **K → Extensión** y pulsa **Seleccionar fuente**.
3. Haz clic en el edificio fuente existente en el mundo fuera del Panel. Las fuentes compatibles se resaltan durante la selección. **Escape** cancela la selección; los clics dentro del Panel permanecen en la interfaz.
4. Comprueba el nombre de la fuente, los objetos asociados capturados y los recuentos de repetición. Usa **Cambiar dirección** y los controles de colocación para dar forma a la vista previa.
5. Cierra el Panel, inspecciona las copias propuestas y el coste de materiales, y luego dispara la Pistola de construcción FICSIT para construir normalmente.

Seleccionar una fuente no construye nada. Un fallo mantiene la vista previa anterior. Reemplazar una fuente o una colocación no construida no trivial pide confirmación antes de descartarla. La fuente seleccionada permanece fijada para su inspección hasta que se cancele la colocación, se construya o cambie la receta.

**Atajo al pasar el cursor:** con el edificio coincidente seleccionado, apunta directamente a una fuente existente para activar Extensión automáticamente. El HUD identifica la fuente y muestra la tecla actual del Panel para **Extensión**. Puedes seguir usando este atajo sin abrir la pestaña.

La pestaña está disponible para edificios de fábrica compatibles y Extractores de agua. Si no está disponible, equipa primero el edificio fuente coincidente.

![La pestaña Extensión identifica su fuente seleccionada y los objetos asociados capturados junto a los controles de colocación compartidos.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-panel.png)

La pestaña **Extensión** muestra el Horno seleccionado y sus objetos asociados capturados. **Seleccionar fuente** elige otro edificio coincidente; **Cambiar dirección** cambia el lado de continuación. Los controles de cuadrícula y transformación existentes dan forma a las copias propuestas. La fuente sólida permanece en su lugar.

## Ejemplo de Extensión regular

![Un módulo de Extensión activo junto a su fuente de Horno existente, con cintas y soportes para cintas copiados.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-regular.png)

El Horno sólido es la fuente existente. El Horno cian, las cintas y los soportes son la copia propuesta; el HUD muestra **Extensión 1×1**. Esta es una vista previa no construida.

## Cambiar dirección

Cuando Extensión está activa, la rueda del ratón cambia la dirección de extensión siempre que no se mantenga pulsada ninguna otra tecla de modo Smart.

## Controles del Panel, rueda y teclado

Inicia explícitamente a través de **K → Extensión → Seleccionar fuente**, o usa el atajo al pasar el cursor. La pestaña Extensión reutiliza los controles de colocación para recuentos de cuadrícula, espaciado y transformaciones compatibles. También puedes usar los mismos controles de rueda/teclado numérico que en [Escalado de cuadrícula](es-Grid-Scaling). Sin mantener pulsado ningún modificador, la rueda selecciona la dirección de Extensión. El HUD en tiempo de ejecución identifica la ruta/filas y el ajuste activo para que puedas comprobar qué cambiará antes de construir.

## Extensión escalada

La Extensión escalada combina Extensión con controles de cuadrícula. Úsala cuando quieras varias copias o varias filas del mismo módulo.

Usa X para la ruta, Y para filas adicionales y **Z para capas verticales**. El espaciado Z ajusta la distancia entre pisos. Cada piso repite la disposición horizontal de fábrica y logística capturada; Smart! no conecta automáticamente cintas ni tuberías entre pisos.

El espaciado, los incrementos y la rotación horizontal pueden dar forma al resultado. Comprueba cada capa antes de construir.

### Ejemplo de Extensión escalada

![Tres módulos de Extensión escalada activos junto a la misma fuente de Horno existente.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-scaled.png)

La misma fuente ahora produce tres copias de módulo cian, incluidas sus rutas de cintas y soportes. El HUD muestra **Extensión 3×1** y el coste de materiales aumenta con las copias. La fuente sólida permanece en su lugar.

## Extractores de agua

Los [Extractores de agua](es-Water-Extractors) admiten Extensión y Restauración horizontales. Cada elemento hijo debe pasar las mismas comprobaciones de profundidad de agua y terreno utilizadas por el escalado. Esto no habilita cuadrículas verticales de Extractores de agua ni la colocación libre de otros extractores de recursos.

## Qué copia Extensión

Dependiendo del módulo fuente y el soporte actual, Extensión puede copiar:

- Edificios.
- Cintas y cintas elevadoras.
- Divisores y uniones de cintas transportadoras.
- Tuberías y uniones de tuberías.
- Soportes de suelo, apilables, de pared y de techo para cintas transportadoras asociados, y soportes de suelo, apilables y de pared para tuberías.
- Recetas.
- Conexiones eléctricas.

Comprueba siempre la vista previa antes de construir. Solo se copian las partes conectadas compatibles; los objetos cercanos no forman parte automáticamente del módulo. Las copias conservan las poses de soporte capturadas y los ajustes seleccionados.

Las recetas, Esquirlas de energía y Somertocs copiados usan el inventario del jugador que coloca. Los objetos ya instalados se conservan; quedarse sin esquirlas o somertocs puede dejar una máquina copiada con menos objetos instalados.

En un servidor de escucha, la Extensión o Restauración de un cliente mantiene sus ajustes y estado de construcción separados de la vista previa seleccionada del anfitrión. Ambos jugadores deben usar la misma versión de Smart!.

## Curvas y operaciones incompletas

Una Extensión curva no puede colocar un módulo sobre la fuente o una copia anterior. Si HUD informa de una superposición con una copia anterior, reduzca la cantidad o cambie la rotación, el espaciado o los incrementos. Esta comprobación evita la colocación repetida de módulos; no es un detector general de colisiones.

Las copias no duplican la carga de las cintas existentes. Inspeccione los materiales cotizados y las conexiones resultantes. Si una operación informa de una operación sin completar, compruebe el mundo antes de repetirla; una parte ya completada puede permanecer.

## Comprueba la disposición capturada

Extensión preserva las formas de ruta capturadas. Inspecciona el módulo conectado completo así como el cuerpo de la máquina antes de repetirlo: tuberías o cintas fuente largas pueden cruzar copias vecinas cuando el intervalo de repetición es demasiado pequeño para esa disposición.

Consulta la [Galería de funciones](es-Feature-Gallery) para ver ejemplos de disposiciones de fábrica conectadas.

---

_Última actualización: 2026-11-02 · Smart! v35.1.0 / Smart Camera v2.0.0_

---

<!-- localized-navigation -->

**Smart!**

[Inicio](es-Home) · [Inicio rápido](es-Quick-Start) · [Vídeos y tutoriales](es-Videos-and-Tutorials) · [Controles](es-Controls) · [Mando y Steam Deck](es-Controller-and-Steam-Deck) · [Panel de Smart y HUD](es-Smart-Panel-and-HUD) · [Preguntas frecuentes](es-FAQ) · [Galería de funciones](es-Feature-Gallery) · [Galería de construcciones](es-Buildable-Gallery)

**Funciones**

[Asistencia de Smart](es-Smart-Assistance) · [Escalado de cuadrícula](es-Grid-Scaling) · [Transformaciones](es-Transforms) · [Autoconexión](es-Auto-Connect) · [Autoconexión asistida por elevación](es-Lift-Assisted-Auto-Connect) · [Cuadrículas de cinta elevadora](es-Conveyor-Lift-Grids) · [Extractores de agua](es-Water-Extractors) · [Planos](es-Blueprints) · [Extensión](es-Extend) · [Recorrido de Smart](es-Smart-Walking) · [Restaurar Smart](es-Smart-Restore) · [Mejorar Smart](es-Smart-Upgrade) · [Desmontar Smart](es-Smart-Dismantle) · [Smart Camera](es-Smart-Camera) · [Integración de cámara para autores de mods](es-Smart-Camera-Integration)

**Referencia**

[Glosario](es-Glossary) · [Edificios compatibles](es-Supported-Buildings) · [Referencia de ajustes](es-Settings-Reference) · [Compatibilidad y multijugador](es-Compatibility-and-Multiplayer) · [Preguntas frecuentes](es-FAQ) · [Historial y créditos](es-History-and-Credits) · [Apoyar el desarrollo](es-Support-Development) · [Solución de problemas](es-Troubleshooting) · [Lista de comprobación de capturas](es-Screenshot-Checklist)
