[English](FAQ) · [Deutsch](de-FAQ) · [Español](es-FAQ) · [Français](fr-FAQ) · [Italiano](it-FAQ) · [日本語](ja-FAQ) · [한국어](ko-FAQ) · [Polski](pl-FAQ) · [Português (Brasil)](pt-BR-FAQ) · [Русский](ru-FAQ) · [Türkçe](tr-FAQ) · [简体中文](zh-Hans-FAQ) · [繁體中文](zh-Hant-FAQ) · [Български](bg-FAQ) · [Magyar](hu-FAQ) · [Norsk](no-FAQ) · [Українська](uk-FAQ) · [Tiếng Việt](vi-FAQ) · [العربية](ar-FAQ) · [فارسی](fa-FAQ) · [ไทย](th-FAQ)

# Preguntas frecuentes

Este FAQ se basa en el comportamiento actual de Smart! y en las preguntas frecuentes de Discord de la era de reconstrucción, comenzando con el lanzamiento público del 21 de octubre de 2025 para Satisfactory 1.1.

Smart! fue reconstruido por fases. Si recuerdas que una función faltaba a finales de 2025, es posible que haya regresado desde entonces.

## ¿Ha vuelto Smart! a la antigua Smart?

Sí. El conjunto de funciones original de Smart ha regresado, pero volvió pieza por pieza durante la reconstrucción. Algunas versiones posteriores también añadieron nuevas funciones que la Smart original nunca tuvo.

Esas funciones no se copiaron simplemente. A medida que cada función regresaba, se revisaba, se reconstruía para la versión actual de Satisfactory/Unreal y, a menudo, se mejoraba. Por ejemplo, Auto-Connect ya no solo recrea el antiguo comportamiento de cinta en línea recta: Smart! ahora genera splines de cinta adecuados, y la familia Auto-Connect ha crecido para incluir la autoconexión de tuberías y electricidad.

- 21 de octubre de 2025: Smart! regresó con escalado de cuadrícula, espaciado, incrementos, escalonado, HUD, flechas y soporte para teclas de acceso rápido.
- 18 de noviembre de 2025: Auto-Connect de cintas regresó.
- 22-25 de noviembre de 2025: Le siguieron Auto-Connect de tuberías y electricidad.
- 13 de diciembre de 2025: Extensión regresó.
- 21 de febrero de 2026: Smart Mejorar y Smart Desmontar se añadieron como nuevas funciones.
- 23 de febrero de 2026: Extensión escalada se añadió como nueva función, combinando escalado y Extensión de una manera que la Smart original no soportaba.
- 3 de mayo de 2026: Smart Restaurar mejorado añadió preajustes compartibles y restauración de topología de Extensión.

Si un comentario antiguo dice "Smart aún no tiene Extensión" o "las tuberías aún no son compatibles", verifica la fecha. Eso era cierto durante parte de la reconstrucción, pero no para la versión actual.

## ¿Falta algo de la Smart original?

No. En cuanto al conjunto de funciones original de Smart, la Smart! actual ha restaurado las funciones principales que los jugadores recuerdan: escalado, transformaciones, autoconexión, Extensión, preajustes estilo Restaurar y compatibilidad con la cámara complementaria.

El multijugador en servidores dedicados —la última gran pieza— se lanzó en la versión 32.0.0.

## ¿Es Smart! un mod de trampas?

No. Smart! utiliza edificios normales de Satisfactory y costes de materiales normales.

El mod está diseñado para eliminar el trabajo repetitivo de colocación, no para saltarse la progresión. Solo debería construir cosas que podrías colocar manualmente, y los preajustes compartidos se verifican contra tus desbloqueos actuales antes de poder importarse o aplicarse.

## ¿Puedo eliminar Smart! de una partida guardada?

Smart! está diseñado para dejar atrás los elementos construibles vanilla. Tu fábrica no debería depender de edificios personalizados exclusivos de Smart para cargarse.

Guarda antes de cambiar cualquier configuración de mods. Si usaste Smart Camera, elimina ese mod complementario por separado.

## ¿Funciona Smart! en multijugador?

Sí. Smart! funciona en multijugador en servidores dedicados (Windows y Linux). Todas las funciones —escalado, Auto-Connect, Extensión, Smart Recorrido, Smart Mejorar, Smart Restaurar y Smart Desmontar— funcionan cuando juegas como cliente, con costes de construcción normales, y todo lo que Smart! coloca es un edificio estándar replicado que otros jugadores pueden ver, usar y desmontar.

Instala la misma versión de Smart! en el servidor y en cada cliente; el Gestor de Mods los mantiene sincronizados. El multijugador es más reciente que el un jugador, así que si algo se comporta de manera diferente en una sesión que en solitario, por favor repórtalo. Consulta [Compatibilidad y multijugador](es-Compatibility-and-Multiplayer).

## ¿Funcionará Smart! con Satisfactory 1.2?

Smart! 35.0.0 está dirigido a Satisfactory 1.2.4 / CL 502094 o superior con SML 3.12.x. Las versiones antiguas del juego no son compatibles; actualiza el juego y los mods juntos.

## ¿Por qué no se carga Smart! en mi servidor dedicado después de actualizar a 1.2?

A partir de Satisfactory 1.2, todos los mods excepto SML deben estar en `FactoryGame/Mods/GameFeatures/` en lugar de la estructura plana `FactoryGame/Mods/` que usaba la 1.1. El Gestor de Mods de Satisfactory mueve tus mods existentes a la nueva carpeta automáticamente cuando los actualiza para la 1.2, pero si despliegas en tu servidor dedicado manualmente (copiando archivos tú mismo en lugar de dejar que el Gestor de Mods gestione el servidor), ese movimiento no ocurre por sí solo. El servidor sigue buscando en la ubicación antigua, el mod no se carga y cualquier mod complementario que dependa de él (como Smart Camera) también falla.

Solución: mueve `Mods/SmartFoundations` a `Mods/GameFeatures/SmartFoundations` en el servidor tú mismo (crea la carpeta `GameFeatures` si falta), o deja que el Gestor de Mods gestione el despliegue del servidor para que esto ocurra automáticamente en cada actualización.

## ¿Por qué mis controles no hacen nada?

Comprueba primero lo más simple:

- Estás sosteniendo la Pistola de construcción FICSIT.
- Tienes un holograma de elemento construible activo.
- El control sigue asignado en Opciones > Asignación de teclas > "Controles del mod Smart!".
- No estás escribiendo en una caja de búsqueda u otra interfaz.
- El elemento construible seleccionado es compatible con la función Smart que intentas usar.

Smart! también muestra sugerencias de teclas de acceso rápido de la Pistola de construcción FICSIT para muchas acciones, y esas sugerencias siguen tus asignaciones de teclas actuales.

## ¿Por qué la rueda del ratón rota en lugar de escalar?

Eso es normal. Smart! deja la rueda del ratón para la rotación vanilla a menos que un modo o modificador Smart esté activo.

Modificadores predeterminados de la rueda del ratón:

- Mantén pulsado `X` para ajustar X.
- Mantén pulsado `Z` para ajustar Y.
- Mantén pulsado `X + Z` para ajustar Z.
- Mantén pulsado `;` para Espaciado.
- Mantén pulsado `I` para Incrementos.
- Mantén pulsado `Y` para Escalonado.
- Mantén pulsado `,` para Rotación.

También puedes usar el panel Smart con `K` si prefieres controles visibles.

## ¿Por qué `K` abre el panel de Mejora en lugar del panel Smart?

Smart! usa `K` para controles tipo panel, pero el panel depende de lo que tengas seleccionado.

La tecla K abre una ventana compartida cuyas tareas siguen al objeto seleccionado que tengas en la mano. Una tubería, cinta o alambre puede predeterminarse a Mejora. Una cinta elevadora también admite Escalado. Las vías de tren y las rutas de vehículos se predeterminan a Recorrido. Usa las pestañas disponibles; las tareas no disponibles explican qué se necesita.

Los postes de electricidad y las tomas de corriente de pared abren intencionadamente el panel Smart para que puedas escalarlos. Para mejorar postes de electricidad o tomas de corriente de pared, abre la Mejora de Smart desde un alambre/línea eléctrica o usa los modos de escaneo del panel.

## ¿Puedo mantener o desplazar una cuadrícula de Smart?

Sí. Smart! funciona con la función nativa de Mantener y Desplazamiento de Satisfactory. Mantén pulsado el holograma padre (por defecto `H`) y desplázalo con las teclas de flecha, y toda la cuadrícula de Smart se moverá con el padre: las copias lo seguirán. La levitación nativa mientras se mantiene funciona igual. (El Desplazamiento y la levitación son funciones nativas de la pistola de construcción, no de Smart!; Smart! solo hace que la cuadrícula siga al padre mantenido).

Smart! también tiene una configuración de **Mantener automático** que bloquea el holograma automáticamente después de cambiar la cuadrícula, para que una vista previa grande no se desplace. Puedes liberar ese bloqueo con la tecla nativa de Mantener.

## ¿Cuál es el problema del Desplazamiento infinito?

**Corregido en v33.2.0.** Las versiones anteriores de Smart! tenían un conflicto con Infinite Nudge: mantener pulsado un modificador Smart! (X/Z) para escalar una cuadrícula también podía rotar el holograma al mismo tiempo, porque el bloqueo temporal propio de Smart! sobre el edificio era leído por Infinite Nudge como "listo para rotar con la rueda". Desde v33.2.0, Smart! solo reclama la rueda del ratón durante los momentos en que realmente está gestionando el edificio (un modificador pulsado, o Mantener automático fijando una cuadrícula escalada): un edificio que bloqueas tú mismo sigue funcionando con Infinite Nudge exactamente como siempre.

Si estás en v33.2.0 o posterior y aún ves comportamiento extraño de la rueda/rotación con Infinite Nudge u otro mod de la pistola de construcción instalado, infórmalo: sería un nuevo conflicto, no el descrito anteriormente.

## ¿Por qué la Conexión automática omitió cintas, tuberías o electricidad?

La Conexión automática solo construye conexiones que considera válidas.

Razones comunes por las que omite una conexión:

- La Conexión automática está desactivada globalmente o para ese tipo de conexión.
- La desactivación de la sesión se activó con el comportamiento de doble pulsación de `Num 0`.
- El nivel seleccionado está bloqueado, no está disponible o no es el que esperabas.
- El conector está demasiado lejos.
- El ángulo no es válido para la colocación nativa de cintas, tuberías o alambres.
- Un poste de electricidad se ha quedado sin ranuras de conexión libres.
- El objeto seleccionado tiene una disposición de conectores que Smart! aún no comprende de forma segura.

Prueba una pequeña disposición de prueba con las mismas piezas. Si la disposición pequeña funciona, el problema suele ser la distancia, el ángulo, la dirección del conector o la capacidad del poste.

## ¿Por qué no comienza la Extensión?

La Extensión necesita una fuente válida y un objeto seleccionado coincidente en la mano.

Comprueba:

- La Extensión está activada.
- Tienes en la mano el mismo tipo de edificio al que apuntas.
- La fuente es un edificio de producción o un objetivo de Extensión compatible.
- La disposición de la fuente tiene espacio en la dirección de extensión.
- Las cintas, tuberías o piezas eléctricas conectadas forman una disposición que Smart! puede clonar de forma segura.
- No has desactivado temporalmente la Conexión automática y la Extensión con doble pulsación de `Num 0`.

Algunas piezas se admitieron más tarde que la propia Extensión. Por ejemplo, los postes de electricidad, los agujeros en el suelo, los agujeros en la pared, las válvulas y las bombas se mejoraron después del primer lanzamiento de Extensión.

## ¿Puedo escalar la Extensión?

Sí. La Extensión escalada se introdujo el 23 de febrero de 2026.

Activa la Extensión en una fuente válida, luego usa el escalado X/Y para añadir copias y filas. El escalado Z añade capas verticales, y el espaciado Z establece la separación entre pisos. Cada capa repite el módulo horizontal; Smart! no conecta automáticamente cintas ni tuberías entre pisos.

## ¿Puede Smart! construir recorridos de cintas o tuberías que giren esquinas o suban pendientes?

Sí. Smart Recorrido coloca un recorrido conectado de cinta o tubería que gira esquinas, sube pendientes y se dirige a un destino, en lugar de una cuadrícula recta y uniforme.

Mantén en la mano un poste de cinta transportadora apilable (para cintas) o un soporte de tubería apilable (para tuberías), pulsa `K` para abrir el panel Smart, luego elige la pestaña **Recorrido**. Dirige el segmento principal hacia adelante pieza por pieza con los controles de escalado existentes, luego dispara la pistola de construcción para construir todo el recorrido a la vez, al coste normal.

Funciona en un solo jugador y como cliente en un servidor dedicado. Consulta [Smart Recorrido](es-Smart-Walking).

## ¿Por qué no son compatibles los Taladros o algunos elementos de construcción especiales?

Smart! se centra en elementos que se pueden multiplicar de forma segura sin cambiar las reglas del juego.

Los extractores de recursos, como los Taladros, están restringidos porque su colocación depende de nodos de recursos fijos del mundo.

Los Extractores de agua admiten escalado horizontal, Extensión y Restauración, con validación de profundidad del agua y terreno en cada elemento hijo. El escalado vertical sigue desactivado. Los Taladros se pueden mejorar en sus nodos de recursos estándar mediante Smart Mejorar. Algunos otros elementos de construcción especiales están restringidos cuando su colocación depende de puntos de ajuste, estado del mundo o comportamientos estándar que no son seguros de clonar como edificios de fábrica normales.

## ¿Es seguro Smart Mejorar?

Smart Mejorar está diseñado para mejoras por lotes, pero las redes de cintas transportadoras grandes son complejas.

Para cintas y cintas elevadoras, las versiones actuales reconstruyen las rutas de cintas conectadas con más cuidado que las primeras versiones de Smart Mejorar. Aun así, haz una partida guardada antes de realizar mejoras muy grandes y deja un momento al juego después de que finalice la mejora.

El panel de Triaje era una herramienta temporal en una versión anterior para reparar partidas guardadas corruptas. Ya no está disponible. Las versiones antiguas de Smart! que lo incluían son incompatibles con Satisfactory 1.2.

Si experimentas un cierre inesperado o un problema de cinta detenida, incluye el modo de mejora que usaste, el tamaño aproximado de la red, la versión de Smart! y si el problema persiste tras guardar/recargar.

## ¿Qué es Smart Desmontar?

Smart Desmontar agrupa edificios colocados juntos por Smart! para que puedas desmontar el grupo de una sola vez, igual que harías con un Plano colocado.

Usa el modo Desmontar Plano del juego para seleccionar y eliminar el grupo.

## ¿Es Smart Camera parte de Smart!?

Smart Camera es un mod complementario.

Proporciona una cámara de construcción en imagen secundaria para construcción de precisión. Smart Camera 2.0.0 o superior admite vistas independientes de la Pistola de construcción, múltiples vistas de cámara y edición de diseño en vivo. Al usar ambos mods juntos, usa Smart! 35.0.0 o superior y Smart Camera 2.0.0 o superior.

Controles predeterminados de Smart Camera:

- `[` cambia el modo de cámara.
- Mantén `]` y usa la rueda del ratón para hacer zoom.
- `F8` abre la edición compartida de diseño de HUD/cámara; Hecho / Bloquear guarda los cambios pendientes.

Las ediciones de cámara con «Todas las partidas» incluyen las anulaciones guardadas existentes para esa cámara; «Esta partida» afecta solo al mundo actual. La apariencia de HUD es siempre global para tu instalación local. Consulta [Smart Camera](es-Smart-Camera).

## ¿Qué debo incluir en un informe de error?

Incluye suficientes detalles para que otra persona pueda recrear la configuración:

- Versión de Smart!.
- Versión de SML y del juego.
- Un solo jugador, anfitrión, cliente o servidor dedicado.
- El elemento de construcción exacto que tenías seleccionado.
- La función involucrada: Escalado, Auto-conexión, Extensión, Smart Mejorar, Restauración o Smart Camera.
- Tamaño de cuadrícula y espaciado si es relevante.
- Capturas de pantalla o un vídeo corto.
- Informe de cierre inesperado o registro si hay alguno.
- Si está instalado Desplazamiento infinito, Zoom infinito u otro mod de la Pistola de construcción.

Para problemas de Extensión o Auto-conexión, incluye una captura de pantalla del diseño de origen antes de colocar.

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
