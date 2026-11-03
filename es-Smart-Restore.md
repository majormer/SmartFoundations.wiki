[English](Smart-Restore) · [Deutsch](de-Smart-Restore) · [Español](es-Smart-Restore) · [Français](fr-Smart-Restore) · [Italiano](it-Smart-Restore) · [日本語](ja-Smart-Restore) · [한국어](ko-Smart-Restore) · [Polski](pl-Smart-Restore) · [Português (Brasil)](pt-BR-Smart-Restore) · [Русский](ru-Smart-Restore) · [Türkçe](tr-Smart-Restore) · [简体中文](zh-Hans-Smart-Restore) · [繁體中文](zh-Hant-Smart-Restore) · [Български](bg-Smart-Restore) · [Magyar](hu-Smart-Restore) · [Norsk](no-Smart-Restore) · [Українська](uk-Smart-Restore) · [Tiếng Việt](vi-Smart-Restore) · [العربية](ar-Smart-Restore) · [فارسی](fa-Smart-Restore) · [ไทย](th-Smart-Restore)

> Las capturas compartidas muestran la interfaz en inglés.

# Restauración de Smart

La Restauración de Smart guarda tu trabajo de Smart! para que puedas reutilizarlo más tarde, compartirlo o estampar un módulo de fábrica completo de nuevo de la misma manera cada vez. Abre **K → Restaurar** en el [Panel Smart](es-Smart-Panel-and-HUD) compartido. Sus dos subpestañas son **Preajustes de cuadrícula** y **Módulos**.

Es la respuesta a "Pasé mucho tiempo ajustando este diseño, ¿cómo lo recupero?"

![Tarea de Restauración con subpestañas Preajustes de cuadrícula y Módulos](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/restore.png)

## Preajustes de cuadrícula

Un Preajuste de cuadrícula guarda todo lo que configuras en el Panel Smart, como un preajuste con nombre que puedes cargar de nuevo con un clic:

- Tamaño de cuadrícula (X, Y, Z).
- Espaciado, Incrementos, Escalonado y Rotación.
- El edificio y su receta de producción seleccionada.
- Configuraciones de Conexión automática.

Usa la pestaña Preajustes de cuadrícula para:

- **Guardar desde el Panel** — nombra tu configuración actual del panel y guárdala como un preajuste.
- **Cargar al Panel** — carga un preajuste guardado de nuevo en el panel para ajustarlo antes de construir, o aplícalo tal cual.
- **Exportar código / Importar código** — comparte un preajuste como código, o carga uno que alguien compartió contigo.

Cada preajuste muestra un resumen en lenguaje sencillo de lo que contiene (edificio, cuadrícula, transformaciones, receta) para que puedas distinguirlos de un vistazo.

## Módulos

Un Módulo captura un **manifold de Extensión** completo — una unidad cableada de edificios con sus cintas, tuberías, cintas elevadoras, distribuidores y electricidad — que puedes estampar repetidamente.

- Después de previsualizar o construir una [Extensión](es-Extend) de Smart, esta aterriza en el **Portapapeles de Extensión** en la parte superior de la pestaña. **Guardar como Módulo** convierte ese diseño capturado en un Módulo con nombre y reutilizable.
- **Cargar módulo** para un Módulo guardado para reconstruir ese diseño: la pistola de construcción puede abrir automáticamente su edificio de origen y mostrar una vista previa en vivo que puede **sellar** (disparar para colocar, repetidamente) y **escalar con la rueda** sobre la marcha.
- Dado que un Módulo restaurado no está bloqueado a un lado como una Extensión Escalada nueva, puede **reescalar la ejecución en cualquier dirección** a lo largo de su eje antes de colocar — gire la rueda en un sentido para crecer en una dirección, y en el otro para crecer en la otra.
- **Exportar código / Importar código** comparten Módulos de la misma manera que los preajustes.

Cada Módulo muestra un resumen de sus partes (cuántas cintas, tuberías, distribuidores, etc.) para que sepas qué reconstruye.

![La pestaña Módulos muestra una disposición capturada de Constructores y su entrada guardada correspondiente junto a los edificios de origen.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/saved-modules-constructor.png)

La pestaña Módulos muestra una disposición capturada de Constructores y su entrada guardada correspondiente junto a los edificios de origen.

## Capas y Módulos guardados

Usa **Z de cuadrícula** para repetir el módulo guardado en pisos adicionales, y **espaciado Z** para ajustar el intervalo de piso. Cada capa reconstruye sus fábricas e infraestructura capturadas con costes de materiales normales.

Guardar después de una Extensión escalada captura **un módulo completo**, por lo que puede repetirse de nuevo en Restaurar. Si un módulo antiguo contiene postes/cables extra o no puede identificar sus extremos de cable, recaptúralo desde un diseño funcional. Los diseños guardados existentes no se reescriben automáticamente.

Los agujeros de tubería en el suelo retienen sus accesorios superior e inferior capturados en el piso correcto. Los cables de electricidad preservan cada cara de salida y sus ranuras disponibles. Un cable más allá del rango normal del juego invalida la vista previa de Restaurar; reduce el espaciado o ajusta el diseño antes de construir. Un cambio en el diseño fuente o en el presupuesto de materiales también puede requerir seleccionar la fuente de nuevo.

Los Módulos de Extractor de agua permanecen horizontales y validan la profundidad del agua y el terreno para cada hijo. Los soportes de ruta asociados retienen su colocación capturada. Restaurar no habilita la clonación arbitraria de edificios de fábrica de otros mods.

**Cargar en panel** carga valores de colocación editables; no construye una cuadrícula guardada. **Cargar módulo** habilita un diseño capturado para su colocación. Lee el resumen y el coste de materiales de la entrada seleccionada antes de construir.

## Controles del panel y del mundo

Usa **K → Restaurar** para guardar, seleccionar, cargar, importar o exportar diseños. Después de cargar, usa el Panel de escalado o los controles de rueda/teclado numérico para ajustar la colocación; HUD informa la cuadrícula resultante y el ajuste activo. Dispara la pistola de construcción para construirla al coste mostrado.

Para alternar entre restauraciones aplicadas recientemente sin reabrir el Panel, mantén `U` y presiona `Num 9` para el siguiente preajuste reciente o `Num 3` para retroceder. Consulta [Controles](es-Controls).

## Compartir es seguro para la progresión

Los preajustes y módulos compartidos se verifican contra tus desbloqueos actuales antes de poder importarse o aplicarse. Si uno necesita un edificio, receta, nivel de cinta o tubería, cinta elevadora, divisor, unión, componente eléctrico u otra pieza que aún no has desbloqueado, Smart! lo rechaza en lugar de dejarte construir algo que no podrías colocar manualmente.

Esto mantiene la honestidad de las configuraciones compartidas: importar una nunca omite la progresión.

## Contenido de cintas y finalización

Los Módulos guardados describen la construcción y la configuración; no duplican la carga activa de las cintas. Revise la cotización completa de materiales antes de la colocación. Si una operación informa de una operación sin completar, inspeccione lo que se colocó antes de intentarlo de nuevo; la cancelación no promete deshacer la construcción ya realizada.

## Ver también

- [Extensión](es-Extend) — la función cuyos colectores captura la pestaña Módulos.
- [Panel Smart y HUD](es-Smart-Panel-and-HUD) — donde se encuentra la pestaña Restaurar.
- [Escalado de cuadrícula](es-Grid-Scaling) y [Transformaciones](es-Transforms) — lo que guarda un preajuste de cuadrícula.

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
