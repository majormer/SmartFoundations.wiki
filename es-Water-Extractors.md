[English](Water-Extractors) · [Deutsch](de-Water-Extractors) · [Español](es-Water-Extractors) · [Français](fr-Water-Extractors) · [Italiano](it-Water-Extractors) · [日本語](ja-Water-Extractors) · [한국어](ko-Water-Extractors) · [Polski](pl-Water-Extractors) · [Português (Brasil)](pt-BR-Water-Extractors) · [Русский](ru-Water-Extractors) · [Türkçe](tr-Water-Extractors) · [简体中文](zh-Hans-Water-Extractors) · [繁體中文](zh-Hant-Water-Extractors) · [Български](bg-Water-Extractors) · [Magyar](hu-Water-Extractors) · [Norsk](no-Water-Extractors) · [Українська](uk-Water-Extractors) · [Tiếng Việt](vi-Water-Extractors) · [العربية](ar-Water-Extractors) · [فارسی](fa-Water-Extractors) · [ไทย](th-Water-Extractors)

> Las capturas compartidas muestran la interfaz en inglés.

# Extractores de agua

Los Extractores de agua admiten cuadrículas Smart horizontales, Extensión y Restauración. Sus destinos deben seguir siendo colocaciones válidas de agua.

## Escalar o extender una fila

Selecciona un Extractor de agua y usa los recuentos de cuadrícula X/Y y el espaciado para un diseño horizontal. Para Extender, mantén el extractor correspondiente y apunta a uno existente, luego inspecciona el extractor copiado y las conexiones de tubería admitidas antes de construir. Consulta [Extensión](es-Extend) para controles de dirección y módulos capturados.

Cada elemento secundario utiliza las comprobaciones de profundidad del agua y terreno ya aplicadas por el escalado de Smart. Un primer extractor válido no hace que los otros destinos sean válidos. Mover la fila a aguas poco profundas o terreno puede invalidarla.

![Una vista previa horizontal de Smart con dos Extractores de agua junto a sus controles de Escalado, con la repetición vertical desactivada.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-horizontal-grid.png)

Esta vista previa **2×1×1** repite dos Extractores de agua horizontalmente en agua real. Ambos destinos pasaron la validación de colocación; **Cuadrícula Z** y **Espaciado Z** están desactivados. Las vistas previas azules no están construidas y no se muestra ningún colector de tuberías. La conexión en cadena de energía está activada en este ejemplo.

## Conecta las salidas

Después de colocar la cuadrícula horizontal de extractores, alinea una fila equivalente de Uniones de tuberías con sus salidas. Con Auto-Connect de tuberías activado, comprueba los ramales cortos y la tubería común antes de construir. Mantén todo el recorrido libre de orillas y rocas. Se aplican las reglas normales de colocación y los costes de materiales.

![Dos Extractores de agua repetidos horizontalmente con ramales cortos de Auto-Connect hacia una tubería común.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-connected-manifold.png)

Dos Extractores de agua repetidos horizontalmente con ramales cortos de Auto-Connect hacia una tubería común.

Este ejemplo muestra la disposición conectada. Suministra electricidad para que funcionen los extractores.

## Elige los controles

Para una cuadrícula horizontal, abre **K → Escalado** e introduce **Cuadrícula X/Y** y **Espaciado X/Y**, o usa los [controles de escalado con rueda y teclado numérico](es-Controls). El HUD en tiempo de ejecución informa la cuadrícula y el espaciado activo mientras que la vista previa del mundo muestra dónde irá cada extractor. Los controles de cuadrícula vertical no habilitan otra capa de agua.

Para Extensión, apunta a un extractor existente compatible con la receta coincidente equipada, luego ajusta la fila capturada con el Panel o los controles del mundo. Para un Módulo guardado, utiliza el flujo de trabajo de Restaurar que se muestra a continuación. En todos los casos, inspecciona cada destino y su enrutamiento de tuberías antes de disparar la Pistola de construcción FICSIT.

## Restaurar una disposición guardada

Captura la disposición de Extensión compatible como un Módulo, luego usa **K → Restaurar → Módulos → Cargar módulo** para previsualizarlo de nuevo. Vuelve a verificar cada destino y el coste total de materiales; Restaurar sigue validando las ubicaciones de agua.

Los Extractores de agua permanecen horizontales: las cuadrículas verticales y las capas de Extensión/Restaurar verticales están excluidas. Otros extractores de recursos no obtienen escalado de colocación libre con esta compatibilidad. Los Taladros pueden usar en su lugar [Smart Mejorar](es-Smart-Upgrade) en sus nodos de recursos originales.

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
