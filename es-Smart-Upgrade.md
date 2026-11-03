[English](Smart-Upgrade) · [Deutsch](de-Smart-Upgrade) · [Español](es-Smart-Upgrade) · [Français](fr-Smart-Upgrade) · [Italiano](it-Smart-Upgrade) · [日本語](ja-Smart-Upgrade) · [한국어](ko-Smart-Upgrade) · [Polski](pl-Smart-Upgrade) · [Português (Brasil)](pt-BR-Smart-Upgrade) · [Русский](ru-Smart-Upgrade) · [Türkçe](tr-Smart-Upgrade) · [简体中文](zh-Hans-Smart-Upgrade) · [繁體中文](zh-Hant-Smart-Upgrade) · [Български](bg-Smart-Upgrade) · [Magyar](hu-Smart-Upgrade) · [Norsk](no-Smart-Upgrade) · [Українська](uk-Smart-Upgrade) · [Tiếng Việt](vi-Smart-Upgrade) · [العربية](ar-Smart-Upgrade) · [فارسی](fa-Smart-Upgrade) · [ไทย](th-Smart-Upgrade)

> Las capturas compartidas muestran la interfaz en inglés.

# Mejora de Smart

La mejora de Smart ayuda a reemplazar infraestructura antigua después de desbloquear mejores niveles.

Úsalo cuando quieras mejorar muchas cintas, cintas elevadoras, tuberías o postes de electricidad sin reemplazar cada uno manualmente.

## Qué puede mejorar

| Tipo | Compatible |
|------|-----------|
| Cintas transportadoras | Sí, Mk1-Mk6 |
| Cintas elevadoras | Sí, Mk1-Mk6 |
| Tuberías | Sí, Mk1-Mk2 |
| Postes de electricidad | Sí, Mk1-Mk3 |
| Tomas de corriente de pared | Sí, Mk1-Mk3 |
| Taladros | Solo mejora; conserva el nodo de recurso nativo |
| Torres de energía | Solo contexto de escaneo/recorrido |

## Flujo básico

1. Abre **K → Mejorar** con un edificio compatible seleccionado. Las cintas, tuberías y líneas eléctricas pueden abrir esta tarea directamente.
2. Elige un modo de escaneo.
3. Escanea objetos cercanos o una red conectada.
4. Elige la familia y el nivel objetivo — y, en un escaneo de red, opcionalmente un único nivel de origen para mejorar solo ese nivel.
5. Revisa el coste de materiales.
6. Ejecuta la mejora.

Los postes de electricidad y las tomas de corriente de pared aún abren el Panel Smart normal cuando están seleccionados para poder escalarse. Para mejorarlos, abre la Mejora de Smart desde una línea eléctrica o usa los modos de escaneo.

## Modos de escaneo

La mejora de Smart puede escanear:

- Un radio a tu alrededor.
- Todo el mapa usando un radio `0`.
- Una red conectada comenzando desde un objeto construible ancla.

El recorrido de red es útil cuando quieres mejorar una línea de cintas, tuberías o red eléctrica sin tocar objetos cercanos no relacionados. Para **Red**, presiona **Seleccionar objetivo**, luego haz clic en el objeto construible deseado en el mundo fuera del Panel. El Panel en sí no pasa los clics. Un clic en el objetivo finaliza la selección; Escape la cancela. Un clic inválido mantiene el objetivo anterior. Seleccionar un nuevo objetivo borra el escaneo y el coste anteriores, así que escanea de nuevo antes de mejorar. El nivel seleccionado no elige la red objetivo. El recorrido sigue tuberías a través de uniones en cruz y en T, y se actualiza después de una mejora.

## Selección de nivel a nivel

Un escaneo de red lista los niveles encontrados en la ruta conectada y te permite elegir cuáles mejorar:

- Haz clic en un nivel específico — por ejemplo **Mk.2** — para mejorar **solo** ese nivel a tu objetivo. Sube tus cintas Mk.2 a Mk.3 y deja las Mk.4 intactas.
- Elige **Todos los niveles** para llevar cada nivel diferente de cinta, cinta elevadora o tubería al objetivo seleccionado. Esto puede mejorar algunos niveles y degradar otros en la misma ejecución.

Esto coincide con el control de niveles que ya tenía el escaneo por radio.

## Degradar logística

Elige un nivel objetivo desbloqueado inferior para degradar cintas, cintas elevadoras o tuberías. Una fila de nivel de origen específico cambia solo ese nivel; **Todos los niveles** cambia cada nivel logístico diferente en la red seleccionada.

Los postes de electricidad y las tomas de corriente de pared siguen siendo solo de mejora, incluso en una selección de Todos los niveles. Las degradaciones usan la misma contabilidad de costes de reemplazo y reembolsos que se describe a continuación.

## Costes y reembolsos

La mejora de Smart calcula el coste del nuevo objeto y resta el reembolso del objeto antiguo. Usa tu inventario y almacenamiento central según tus preferencias normales.

Si hay desbordamiento de reembolsos, Smart! puede generar una caja de desmontaje cerca de ti.

## Mantener grupos de desmontaje

**Preservar grupos de desmontaje** está activado por defecto. Los reemplazos compatibles conservan su grupo Smart original, incluidos los grupos con solo un edificio. La propiedad estándar del Diseñador se conserva dentro de un Diseñador de planos. Desactivar la opción omite la transferencia de membresía de Smart; no elimina la membresía ya preservada por el reemplazo estándar.

Los Taladros y las familias de potencia/capacidad solo se pueden mejorar. Las degradaciones de logística siguen disponibles para cintas, cintas elevadoras y tuberías. Un reemplazo rechazado o recursos insuficientes dejan el original en su lugar.

## Advertencia sobre cintas transportadoras

Smart! coordina el reemplazo de cintas y elevadores con la propiedad nativa de las cintas y la transferencia de objetos. La carga existente pertenece a la operación de reemplazo; no debe duplicarse ni descartarse. Una comprobación previa fallida deja el original intacto. Una vez que ha comenzado la construcción, una operación incompleta o cancelada no es una promesa de reversión completa. Si Smart! informa de una operación sin completar, inspeccione el resultado y conserve el registro del juego antes de reintentar. Un guardado/recarga no es una reparación garantizada.

## Ejemplos en el juego

![Un resultado de Radio seleccionado muestra el nivel objetivo y los costes y devoluciones de materiales antes de Mejorar.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/upgrade-materials.png)

Un resultado de Radio seleccionado muestra el nivel objetivo y los costes y devoluciones de materiales antes de Mejorar.

![La Mejora de Red tiene una cinta existente seleccionada y resultados de escaneo rellenados. El escaneo no gasta materiales.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/upgrade-network.png)

La Mejora de Red tiene una cinta existente seleccionada y resultados de escaneo rellenados. El escaneo no gasta materiales.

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
