[English](Lift-Assisted-Auto-Connect) · [Deutsch](de-Lift-Assisted-Auto-Connect) · [Español](es-Lift-Assisted-Auto-Connect) · [Français](fr-Lift-Assisted-Auto-Connect) · [Italiano](it-Lift-Assisted-Auto-Connect) · [日本語](ja-Lift-Assisted-Auto-Connect) · [한국어](ko-Lift-Assisted-Auto-Connect) · [Polski](pl-Lift-Assisted-Auto-Connect) · [Português (Brasil)](pt-BR-Lift-Assisted-Auto-Connect) · [Русский](ru-Lift-Assisted-Auto-Connect) · [Türkçe](tr-Lift-Assisted-Auto-Connect) · [简体中文](zh-Hans-Lift-Assisted-Auto-Connect) · [繁體中文](zh-Hant-Lift-Assisted-Auto-Connect) · [Български](bg-Lift-Assisted-Auto-Connect) · [Magyar](hu-Lift-Assisted-Auto-Connect) · [Norsk](no-Lift-Assisted-Auto-Connect) · [Українська](uk-Lift-Assisted-Auto-Connect) · [Tiếng Việt](vi-Lift-Assisted-Auto-Connect) · [العربية](ar-Lift-Assisted-Auto-Connect) · [فارسی](fa-Lift-Assisted-Auto-Connect) · [ไทย](th-Lift-Assisted-Auto-Connect)

> Las capturas compartidas muestran la interfaz en inglés.

# Auto-conexión asistida por cinta elevadora

Usa cintas elevadoras cuando un divisor o una unión de cintas transportadoras esté por encima o por debajo de su conexión a la máquina. Smart puede manejar la diferencia de altura con una cinta elevadora y mantener horizontal la cinta de conexión a la máquina.

| Opción de conexión de fábrica | Resultado |
|---|---|
| **Solo cintas** | Enrutamiento de cinta ordinario; el predeterminado |
| **Cinta elevadora en distribuidor** | Cinta elevadora junto al divisor/unión, con una cinta plana hacia la máquina |
| **Cinta elevadora en edificio** | Cinta elevadora junto al edificio, con una cinta plana desde el distribuidor |

## Ejemplo: una línea de entrada de un Productor

1. Coloca la fila de Productores y selecciona un divisor compatible.
2. Abre **K → Escalado** y activa la Auto-conexión de cintas.
3. En **Conexión de fábrica**, elige la ubicación de la cinta elevadora.
4. Usa los conteos de cuadrícula, espaciado, escalonado y escalado Z para organizar los distribuidores a las alturas y distancias de entrada deseadas.
5. Inspecciona cada cinta elevadora, cinta plana, flecha de flujo y los costes de materiales completos antes de construir.

Las mismas opciones se aplican a diseños de unión/salida compatibles. Las reglas existentes de selección de puertos aún deciden qué puertos son elegibles; elegir una ubicación de cinta elevadora no solicita conexiones a todos los puertos de máquina cercanos.

Los acoplamientos directos nativos coincidentes omiten una cinta innecesaria y su coste. De lo contrario, pagas por las nuevas cintas y cintas elevadoras. Los desbloqueos, reglas de adjuntos, límites de forma nativos y recursos disponibles aún se aplican. Una ruta que no se puede construir de forma segura no es permiso para pasar por alto esas reglas.

Los valores predeterminados globales están bajo Auto-conexión de cintas; las opciones de conexión de la construcción actual están activas en el Panel. Consulta [Auto-conexión](es-Auto-Connect), [Referencia de ajustes](es-Settings-Reference) y [Cuadrículas de cinta elevadora](es-Conveyor-Lift-Grids).

## Controles y retroalimentación

La elección de la ubicación de la cinta elevadora es una opción del Panel o de la configuración del mod, no un modo de rueda. Usa **K → Escalado → Conexión de fábrica** para la vista previa actual, o Auto-conexión de cintas en la configuración del mod para el predeterminado. Organiza la cuadrícula de distribuidores a través del Panel o los controles de [escalado](es-Grid-Scaling) y [transformación](es-Transforms) de la rueda/teclado numérico. `U` abre la configuración de conexión en distribuidores compatibles.

El HUD informa los valores de cuadrícula y transformación; la vista previa del mundo debe mostrar las cintas, cintas elevadoras y flechas de flujo propuestas. El coste completo se muestra antes de la construcción. No infieras una ruta de cinta elevadora válida solo a partir de vistas previas de divisores flotantes.

## Compara las posiciones de los elevadores

Estas vistas laterales equivalentes muestran los mismos dos Constructores y la cuadrícula elevada de divisores. Las piezas cian son las conexiones propuestas; las máquinas ya están construidas.

![Elevador junto al edificio: elevadores verticales junto a las entradas de los Constructores, con cintas horizontales desde los divisores elevados.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-building-side.png)

**Elevador junto al edificio:** los elevadores están junto a las entradas de los Constructores. Las cintas horizontales van desde los divisores elevados hasta la parte superior de los elevadores.

![Elevador junto al distribuidor: elevadores verticales bajo los divisores, con cintas horizontales inferiores hacia las entradas de los Constructores.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-distributor-side.png)

**Elevador junto al distribuidor:** los elevadores están bajo los divisores. Las conexiones horizontales con las máquinas discurren a la altura inferior de las entradas. Son vistas previas sin construir; comprueba el coste total de materiales antes de construir.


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
