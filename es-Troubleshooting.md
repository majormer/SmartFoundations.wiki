[English](Troubleshooting) · [Deutsch](de-Troubleshooting) · [Español](es-Troubleshooting) · [Français](fr-Troubleshooting) · [Italiano](it-Troubleshooting) · [日本語](ja-Troubleshooting) · [한국어](ko-Troubleshooting) · [Polski](pl-Troubleshooting) · [Português (Brasil)](pt-BR-Troubleshooting) · [Русский](ru-Troubleshooting) · [Türkçe](tr-Troubleshooting) · [简体中文](zh-Hans-Troubleshooting) · [繁體中文](zh-Hant-Troubleshooting) · [Български](bg-Troubleshooting) · [Magyar](hu-Troubleshooting) · [Norsk](no-Troubleshooting) · [Українська](uk-Troubleshooting) · [Tiếng Việt](vi-Troubleshooting) · [العربية](ar-Troubleshooting) · [فارسی](fa-Troubleshooting) · [ไทย](th-Troubleshooting)

# Solución de problemas

Para preguntas comunes más amplias de Discord y el historial de versiones, consulta la [FAQ](es-FAQ).

## Los controles de Smart! no hacen nada

Comprueba:

- Estás sosteniendo la pistola de construcción FICSIT.
- Tienes un holograma de objeto construible activo.
- Los controles de Smart! siguen asignados en Opciones > Asignación de teclas > "Controles del mod Smart!".
- No estás escribiendo en una caja de búsqueda u otra interfaz.
- El mod Smart! está activado.

Tecla predeterminada del panel: `K`.

## La rueda del ratón rota en lugar de escalar

Es lo esperado cuando no hay ningún modo Smart activo. Smart! deja la rueda del ratón para la rotación nativa a menos que mantengas pulsado un modificador o tecla de modo Smart.

Para escalar con la rueda del ratón:

- Mantén pulsado `X` para X.
- Mantén pulsado `Z` para Y.
- Mantén pulsado `X + Z` para Z.

Para ajustar transformaciones con la rueda del ratón:

- Mantén pulsado `;` para Espaciado.
- Mantén pulsado `I` para Incrementos.
- Mantén pulsado `Y` para Escalonado.
- Mantén pulsado `,` para Rotación.

## La conexión automática omitió algo

La conexión automática omite conexiones cuando no puede realizarlas de forma segura.

Cuando esto sucede, el Smart! HUD muestra un breve resumen mientras apuntas — por ejemplo, *"2 conexión(es) de cinta omitidas: demasiado inclinada"* — para que puedas ver que algo no se conectó y por qué. Algunas rutas de conexión automática omiten la conexión inválida; los flujos de trabajo que requieren una ruta completa validada pueden bloquear toda la colocación. Lee el mensaje de vista previa actual y los costes de materiales.

Las cintas y tuberías se conectan en cualquier lugar donde el juego te permitiría colocar una manualmente, por lo que "demasiado inclinada" o "forma inválida" solo aparece ahora cuando la cinta transportadora o la tubería realmente no se puede enrutar — no solo porque los conectores estén en un ángulo incómodo. Si se omite una conexión, normalmente significa que la misma cinta o tubería manual tampoco se construiría.

Razones comunes:

- La conexión automática está desactivada.
- La configuración de nivel no es la correcta.
- El conector está **demasiado lejos**.
- La cinta es **demasiado inclinada** para construirse (el juego rechazaría la cinta transportadora).
- La forma de la cinta es **inválida** (la curva enrutada no se puede construir).
- La dirección del conector es incompatible.
- No se pudo completar un **carril** entre distribuidores.
- El poste de electricidad no tiene ranuras de conexión libres.

Si una conexión se omite por ser demasiado inclinada o demasiado lejana, mover la cuadrícula un poco más lejos del edificio, o reducir la diferencia de altura entre niveles, suele traerla al rango. Prueba a colocar un diseño de prueba más pequeño para ver qué parte está confundiendo a la vista previa.

## La extensión no comienza

Comprueba:

- La extensión está activada.
- Estás apuntando a un edificio fuente existente.
- Estás sosteniendo un objeto construible compatible.
- Hay espacio en la dirección que Smart! intenta extender.
- No has pulsado dos veces `Num 0` para desactivar la conexión automática y la extensión de Smart para la sesión.

## La mejora de Smart parece bloqueada o arriesgada

Para grandes mejoras de cintas y cintas elevadoras, espera un momento después de que termine la mejora. Las redes de cintas transportadoras pueden tardar en estabilizarse.

Si los diagnósticos siguen pareciendo malos después de una mejora muy grande, guarda y recarga antes de intentar más acciones de reparación.

## El recorrido no está disponible mientras sostienes una tubería o cinta

Cierra el panel, equipa el **soporte apilable** compatible, apunta a un punto final abierto existente, luego vuelve a abrir **K → Recorrido**. Comprueba el resumen de reanudación. No coloques un nuevo soporte inicial primero. Los accesorios de pared/suelo y los puntos finales ambiguos u ocupados no pueden iniciar un bus reanudado. Consulta [Recorrido de Smart](es-Smart-Walking).

## El ajuste Activado de la cámara o su diseño parecen no cambiar

Los menús nativos ocultan las imágenes de la cámara. Reanuda tras cambiar Activado. En Camera 2.0, una edición explícita de **Todas las partidas** incluye las anulaciones guardadas para el mundo actual; elige **Esta partida** para una excepción local. La configuración de los menús se guarda inmediatamente, mientras que los cambios de diseño arrastrados/HUD requieren **Hecho / Bloquear**. La acción compartida Cancelar descarta las ediciones de diseño pendientes. No se requiere recargar el mundo para estos ajustes.

## Informar de problemas

Al informar de un problema, incluye:

- Qué intentabas construir.
- El nombre del objeto construible.
- El tamaño de la cuadrícula.
- Qué función de Smart estaba activa.
- Si Auto-Conexión o Extensión estaban involucrados.
- Si era un jugador o multijugador.
- Anfitrión o cliente, si es multijugador.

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
