[English](Smart-Camera) · [Deutsch](de-Smart-Camera) · [Español](es-Smart-Camera) · [Français](fr-Smart-Camera) · [Italiano](it-Smart-Camera) · [日本語](ja-Smart-Camera) · [한국어](ko-Smart-Camera) · [Polski](pl-Smart-Camera) · [Português (Brasil)](pt-BR-Smart-Camera) · [Русский](ru-Smart-Camera) · [Türkçe](tr-Smart-Camera) · [简体中文](zh-Hans-Smart-Camera) · [繁體中文](zh-Hant-Smart-Camera) · [Български](bg-Smart-Camera) · [Magyar](hu-Smart-Camera) · [Norsk](no-Smart-Camera) · [Українська](uk-Smart-Camera) · [Tiếng Việt](vi-Smart-Camera) · [العربية](ar-Smart-Camera) · [فارسی](fa-Smart-Camera) · [ไทย](th-Smart-Camera)

> Las capturas compartidas muestran la interfaz en inglés.

# Guía del jugador de Smart Camera 2.0

> **Borrador no publicado.** Preparado para el lanzamiento coordinado de Smart! 35.0.0. Este candidato no es compatible con el paquete actual de Smart! en SMR. Smart Camera puede funcionar por sí solo; la versión coordinada de Smart! es la 35.0.0.

Smart Camera te ofrece vistas adicionales mientras construyes. Sigue un holograma normal sin Smart!, acepta el encuadre de cuadrícula/frontal de Smart cuando se activa un Smart! compatible, y permite que otros mods proporcionen vistas de cámara independientes. No cambia los permisos de colocación, los costes de recursos ni los datos de construcción de tu mundo.

## Empezar a usarlo

1. Carga una partida y selecciona un objeto construible ordinario con la pistola de construcción. La vista integrada sigue ese holograma; las cintas elevadoras usan su vista de punto final.
2. Con un Smart! compatible instalado y activado, Smart proporciona su vista build-preview. Las vistas equivalentes predeterminadas/Smart no aparecen dos veces.
3. Abre **Mods → Smart! Camera** para configurar la vista integrada y las cámaras registradas. Los nombres amigables/cámaras de otros mods aparecen automáticamente después de registrarse en el mundo cargado; no se requieren IDs escritos ni perfiles manuales.
4. Desactiva **Vista integrada de la pistola de construcción** si solo quieres cámaras proporcionadas por otros mods. Las vistas registradas tienen controles de Activado separados.

### Vista integrada con la asistencia de Smart! desactivada

![La vista integrada de Smart Camera sigue un único holograma de Ventilador grande mientras la asistencia de construcción de Smart! está desactivada.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-built-in.png)

La vista integrada de Smart Camera sigue un único holograma de Ventilador grande mientras la asistencia de construcción de Smart! está desactivada.

En este ejemplo, Smart! está instalado, pero su asistencia para la sesión está desactivada. La vista superpuesta la proporciona Smart Camera, no la cámara de cuadrícula de Smart!. Vuelve a seleccionar el edificio después de desactivar la asistencia.

## Controles

| Control predeterminado | Acción |
|---|---|
| `[` | Cambia el ángulo de la cámara del edificio activo, incluyendo Apagado |
| Mantener `]` + rueda del ratón | Ajusta la distancia de la cámara del edificio; desplazar hacia arriba acerca, hacia abajo aleja |
| `F8` | Entrar en el Modo de edición de diseño en vivo |
| Arrastrar la barra de título de una vista | Mover esa vista registrada |
| Arrastrar cualquier esquina en forma de L | Redimensionar esa vista registrada |
| **Hecho / Bloquear** | Guardar los cambios de diseño pendientes y volver a la construcción |

Reasigna las tres acciones de Cámara en la sección nativa **Opciones → Asignación de teclas → Controles de Smart! Camera**. Estos controles no requieren un teclado numérico. Fuera del Modo de edición, la vista no intercepta los clics normales de construcción. Los mods que proporcionan poses de cámara absolutas gestionan sus propios controles de apuntado; las teclas de ángulo/zoom de construcción de Camera no los reemplazan.

## Ángulos y cintas elevadoras

Los modos de edificio son **Izquierda 45°, Frente 45°, Derecha 45°, Atrás 45°, Vista superior, Vista horizontal hacia delante** y solo para cintas elevadoras **Periscopio**; **Desactivado** oculta la vista del edificio. Periscopio mira hacia afuera desde el extremo seleccionado de la cinta elevadora, ayudándote a comprobar su dirección y alineación mientras ajustas la altura. Se omite al ciclar una vista previa normal que no sea de cinta elevadora. La distancia ajustable de la cámara del edificio es de 5–50 m.

Una anulación explícita del ángulo puede reemplazar el encuadre automático de la cinta elevadora. Para restaurar el comportamiento automático sin perder tu diseño, elige **Usar encuadre y distancia del mod** en el menú de ángulo para todas las partidas, o **Usar encuadre y distancia globales** para esta partida. Cambiar solo el diseño conserva el encuadre y la distancia heredados.

## Mover y redimensionar vistas

Pulsa **F8** mientras una vista es visible. Cada vista activa obtiene su título de mod/cámara y cuatro asas de esquina. Arrastra para colocarla donde te ayude en tu construcción; suelta para terminar el gesto de vista previa. La posición de la cámara en el mundo y la colocación nativa del holograma son independientes del rectángulo de pantalla de la superposición.

![Barra de título y asas de redimensionamiento del diseño en vivo](https://raw.githubusercontent.com/majormer/SmartCamera/master/docs/images/2.0/edit-mode.png)

El editor usa el último ámbito **Todas las partidas / Esta partida** seleccionado, inicialmente Todas las partidas. Elige **Todas las partidas / Esta partida** en el editor, o elige el ámbito en la configuración de Camera antes de **Editar diseño de vista después de Reanudar**. Cambiar el ámbito del editor mantiene tus vistas previas actuales. Una edición explícita de Todas las partidas incluye esta partida y cualquier otro perfil guardado existente para esa cámara. Mover o redimensionar con Todas las partidas seleccionado actualiza su posición y tamaño en esos perfiles. Otros ajustes, como el brillo o Activado, mantienen sus propios valores. Elige Esta partida para cambiar el diseño solo para este mundo. Pulsa **Hecho / Bloquear** para guardar todas las ediciones pendientes, o **Cancelar** / Escape para descartarlas. Cuando Smart! está instalado, las mismas acciones Hecho/Bloquear y Cancelar también completan su vista previa de apariencia HUD; las preferencias HUD siguen aplicándose entre partidas. Pulsar F8 de nuevo guarda y sale. Las vistas inactivas permanecen en la configuración, pero necesitan un sujeto activo para aparecer en el editor de diseño en vivo.

## Configuración y persistencia

Las cámaras registradas muestran **Activado**, **Activa/Inactiva**, X/Y de pantalla, ancho/alto, escala, tasa de actualización y brillo. Las vistas de edificios aplicables también muestran ángulo y distancia. Los valores se aplican en vivo y se guardan inmediatamente; no se requiere recargar el mundo.

| Ajuste | Significado y rango |
|---|---|
| Posición X / Y | Posición de pantalla normalizada 0–1 desde la esquina superior izquierda |
| Ancho / alto | Dimensiones del objetivo de renderizado 64–2048 píxeles por eje |
| Escala | Escala de visualización 0.1–2; el tamaño efectivo de pantalla es dimensiones × escala |
| Tasa de actualización | 5–60 capturas/seg; 20 es la sugerencia predeterminada |
| Brillo | De -3 a +3 EV; los valores positivos aclaran la imagen. Redúcelo si la imagen se ve deslavada. |
| Distancia de vista de edificio | 500–5000 cm (5–50 m), cuando el consumidor usa ángulos de edificio |

Comienza con las sugerencias del consumidor, luego ajusta solo lo que necesites. Resoluciones más altas, tasas de actualización y más vistas activas pueden aumentar el coste de renderizado.

**Todas las partidas** aplica el campo editado globalmente y a las anulaciones guardadas existentes de esa cámara. Por ejemplo, desactivar una cámara bajo Todas las partidas la desactiva también en el mundo actual, incluso si previamente guardaste un diseño allí. Cambiar el brillo no sobrescribe las posiciones de ventana guardadas, y cambiar la posición no reactiva una cámara desactivada. **Esta partida** edita solo el perfil de la partida nativa cargada; otras partidas y valores globales no se ven afectados. Las ediciones posteriores usan el ámbito que elijas explícitamente. Las preferencias son locales a tu instalación/jugador; no son ajustes replicados para todos en el servidor. Un nombre de partida no es la clave de identidad, así que no renombres archivos para gestionar perfiles de Camera.

**Usar sugerencias del mod** bajo Todas las partidas restablece el perfil completo de esa cámara en todas las partidas, incluyendo sus anulaciones guardadas. **Usar ajustes globales** bajo Esta partida elimina solo la anulación de esta partida. Otras cámaras no cambian. La opción de herencia de encuadre/distancia restablece solo esos dos controles y conserva el diseño. Los perfiles numéricos heredados retienen sus ajustes explícitos hasta que se ajusten o restablezcan.

## Múltiples mods

Cada mod puede registrar varias cámaras con IDs de cadena estables y con espacio de nombres. Los nombres amigables del mod y de la cámara son visibles incluso cuando la vista está inactiva. Un sujeto ausente, una vista deshabilitada o un menú nativo abierto pueden hacerla inactiva sin eliminar su entrada de configuración.

La **Cámara de referencia del Ascensor espacial** incluida utiliza `SpaceElevatorCamera:player-look`. Su origen permanece por encima del Ascensor espacial nativo; girar al jugador rota la vista 360°, y mirar hacia arriba/abajo cambia el cabeceo. El movimiento del jugador no la desplaza. Si no hay ascensor, no se renderiza ninguna vista de referencia. Este es un consumidor de ejemplo separado, no un comportamiento de cámara integrado ni una dependencia de Smart!.

![El editor de disposición muestra dos vistas independientes: la vista previa de construcción de Smart! y Space Elevator Camera. Sus barras de título y controles de esquina identifican las vistas que se están editando.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-multiple-views.png)

El editor de disposición muestra dos vistas independientes: la vista previa de construcción de Smart! y Space Elevator Camera. Sus barras de título y controles de esquina identifican las vistas que se están editando.

La vista pequeña de construcción mantiene las dos vistas previas de ventiladores en el encuadre, mientras la vista independiente del Ascensor espacial muestra otra zona del mundo. Mueve y redimensiona cada ventana por separado en el modo de edición; **Listo / Bloquear** guarda la disposición elegida.

## Menús, multijugador y solución de problemas

Los menús nativos de pausa/interacción ocultan las imágenes y suspenden las capturas. Reanudar restaura las vistas elegibles. El Modo de edición es la excepción deliberada para que puedas ajustar las ventanas mientras las cámaras siguen activas.

El renderizado ocurre en cada cliente local, incluidos los clientes independientes y multijugador; un servidor dedicado no renderiza estas vistas. Utiliza paquetes liberados coincidentes según lo requiera el gestor de mods. Las partidas guardadas normales siguen siendo utilizables sin Camera o Smart!.

Si no aparece ninguna vista, revisa la lista de registro del mundo cargado, el estado Activado, el interruptor integrado, el sujeto activo y el ángulo (Desactivado oculta una vista de edificio). Si el encuadre de la cinta elevadora difiere de lo esperado, restaura la herencia de encuadre/distancia. Si la cámara de un consumidor desaparece, es posible que ese mod ya no tenga un sujeto válido. Los problemas específicos de hardware de inicio en negro y los informes antiguos sobre el último edificio construido se siguen rastreando por separado; esta guía no promete que se resuelvan todos los problemas gráficos/de red reportados.

Desarrolladores: consulta la [guía de API para consumidores](es-Smart-Camera-Integration) y el [complemento de referencia completo](https://github.com/majormer/SmartCamera/tree/master/docs/examples/SpaceElevatorCamera).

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
