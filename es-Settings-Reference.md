[English](Settings-Reference) · [Deutsch](de-Settings-Reference) · [Español](es-Settings-Reference) · [Français](fr-Settings-Reference) · [Italiano](it-Settings-Reference) · [日本語](ja-Settings-Reference) · [한국어](ko-Settings-Reference) · [Polski](pl-Settings-Reference) · [Português (Brasil)](pt-BR-Settings-Reference) · [Русский](ru-Settings-Reference) · [Türkçe](tr-Settings-Reference) · [简体中文](zh-Hans-Settings-Reference) · [繁體中文](zh-Hant-Settings-Reference) · [Български](bg-Settings-Reference) · [Magyar](hu-Settings-Reference) · [Norsk](no-Settings-Reference) · [Українська](uk-Settings-Reference) · [Tiếng Việt](vi-Settings-Reference) · [العربية](ar-Settings-Reference) · [فارسی](fa-Settings-Reference) · [ไทย](th-Settings-Reference)

# Referencia de ajustes

Esta página explica para qué sirven los ajustes de Smart!. Los nombres pueden variar ligeramente entre versiones.

Encuéntralos en el **Menú principal → Mods → Smart!**. Los cambios realizados aquí **persisten entre partidas guardadas y entre sesiones**. (Los atajos de teclado son independientes — consulta [Controles](es-Controls)).

## Autoconexión de cintas

Usa estos ajustes para controlar las vistas previas de cintas.

- Activa o desactiva la Auto-Conexión de cintas.
- Incluye logística tipo distribuidor como divisores y uniones.
- Elige el nivel de cinta principal.
- Elige el nivel de cinta para conexiones de máquinas.
- Elige el estilo de enrutamiento: predeterminado, curva o recto.
- Elige el manejo de altura de conexión de máquinas: **Solo cintas**, **Cinta elevadora en distribuidor** o **Cinta elevadora en edificio**. Solo cintas es el predeterminado.
- Activa el comportamiento de soporte de cinta apilable.

## Autoconexión de tuberías

Usa estos ajustes para controlar las vistas previas de tuberías.

- Activa o desactiva la Auto-Conexión de tuberías.
- Elige el nivel de tubería principal.
- Elige el nivel de tubería para conexiones de máquinas.
- Elige el estilo de enrutamiento: automático, auto 2D, recto, curva, espagueti o horizontal a vertical.
- Elige el estilo de indicador de tubería donde esté disponible.

Las preferencias de conexión son en vivo: los cambios de nivel, estilo y enrutamiento actualizan la vista previa inmediatamente. La opción Aplicar de la colocación controla la geometría de la cuadrícula por separado.

## Auto-Conexión de Hipertubos

Un interruptor separado para vistas previas de hipertubos, independiente de la Auto-Conexión de tuberías.

- **Auto-Conexión de Hipertubos** — activa o desactiva la auto-conexión de hipertubos. **Activado por defecto.** (Añadido en 33.1.0.)
- Elige el modo de enrutamiento de hipertubos.

## Auto-conexión de electricidad

Usa estos ajustes para controlar las vistas previas de cables de electricidad.

- Activa o desactiva la Auto-Conexión de electricidad.
- Elige el modo de conexión.
- Establece el rango de conexión.
- Reserva conexiones de postes para que Smart! no llene cada ranura.
- **Cadena de conexión de electricidad al escalar** — cuando los Conectores de alimentación mejorados están desbloqueados, escalar una fábrica o generador a lo largo del eje X de Smart conecta cada copia directamente a la siguiente en lugar de llevar un poste a cada una, coincidiendo con el diseño común de colector sin una pasada de Extensión separada. El Panel de Smart puede anularlo para la construcción actual, y HUD informa la elección efectiva. Respeta la capacidad disponible de cada conector. **Activado por defecto.** (Añadido en 34.2.0.)

## Auto-Conexión de Planos

Un interruptor independiente para las uniones entre copias escaladas de tus **propios** planos — independiente de la Auto-conexión de cintas y tuberías anterior, por lo que las copias de planos pueden mantener el cableado unido incluso cuando la auto-conexión regular está desactivada.

- **Auto-conexión de uniones de planos** — activa o desactiva la auto-conexión de cintas transportadoras, tuberías, Hipertubos, vías de tren, Rutas de vehículos dirigidas y conexiones eléctricas elegibles entre copias escaladas de planos. **Activado por defecto.** (Añadido en la 34.2.0.)

Las conexiones eléctricas de unión requieren además **Auto-conexión eléctrica**. Cada Cable utiliza una toma de poste de energía compatible con capacidad disponible; los Alambres internos y las dos caras de una Toma de corriente de pared cuentan por separado.

## Límite de seguridad de colocación de planos

El **Límite de seguridad de colocación de planos** en Comportamiento de construcción está activado de forma predeterminada. Para un cliente multijugador remoto, bloquea una cuadrícula de planos estimada en más de 2.000 edificios, contando el original y todas las copias. Puede desactivar esta configuración en vivo para intentar una colocación más grande, con mayor riesgo de congelación, desconexión y fallo. Las comprobaciones normales de materiales, colocación y carga útil de construcción siguen aplicándose. Construya en secciones más pequeñas si se rechaza una colocación. No se requiere recargar el mundo.

## Valores predeterminados de espaciado de planos

En **Comportamiento de construcción**, **Espaciado X/Y/Z predeterminado de planos (m)** elige la separación inicial para cada eje de una nueva sesión de construcción de planos. Cada uno tiene un valor predeterminado de **1 m** y acepta **0-100 m**. Cero permite un encaje perfecto; las separaciones muy cortas pueden no dejar espacio para uniones de cintas o tuberías.

Las anulaciones de espaciado del panel duran solo para la sesión actual de planos, incluidas las colocaciones repetidas. Seleccionar un plano diferente o guardar la Pistola de construcción FICSIT inicia una nueva sesión con tus valores predeterminados. Las colas de Cinta elevadora elegibles no resueltas pueden alinear copias apiladas usando un único espaciado Z compartido y pendientes de cinta válidas nativas. Sin esas colas, el espaciado Z predeterminado sigue en uso. Consulta [Planos](es-Blueprints). La configuración se lee en tiempo real; no es necesario recargar el mundo.

## Comportamiento de auto-conexión

- **Alcance de logística cercana** — qué tan lejos alcanzan los Divisores de cinta transportadora, las Uniones de cintas transportadoras, las Uniones de tuberías y los agujeros de suelo de tubería hacia los puertos de fábrica al auto-conectar. Redúcelo para evitar que la Auto-conexión alcance grupos de fábricas vecinos. **Predeterminado en 25 m** (el comportamiento fijo anterior). (Añadido en la 34.2.0.)

## Extensión

- Activa o desactiva la Extensión.
- Activa o desactiva la copia de electricidad durante la Extensión donde sea compatible.
- Encadena la electricidad de edificio a edificio a lo largo del carril (una vez desbloqueados los Conectores de alimentación mejorados).
- Encadena la electricidad en fuentes sin postes al iniciar un nuevo colector.

## Escalado

- La retención automática al cambiar la cuadrícula bloquea el holograma después de modificar la cuadrícula, para que una vista previa grande no se mueva accidentalmente. **Activado por defecto** (desde la 32.1.2) — desactívalo aquí si prefieres que el holograma siga libre para reposicionarse, y la tecla de retención nativa libera cualquier bloqueo individual.
- **Controles relativos al jugador** — hace que la construcción siga la dirección en la que miras en lugar de ejes de brújula fijos: la rueda del ratón aumenta la construcción hacia donde estés mirando, y el teclado numérico se convierte en una brújula (lejos/cerca, derecha/izquierda, arriba/abajo). Se aplica al escalado, espaciado, incrementos, escalonado y rotación. **Desactivado por defecto** — tus controles clásicos permanecen sin cambios hasta que lo actives, y el panel Smart siempre permanece en X/Y/Z fijos. Consulta [Controles](es-Controls) para el desglose completo. (Añadido en la 34.1.0.)
- **Pulsar para alternar modos de transformación** — pulsa una tecla de transformación (Espaciado, Incrementos, Escalonado, Rotación o Receta en una fábrica) para activar ese modo; vuelve a pulsarla para desactivarla; pulsa una diferente para cambiar de modo. Diseñado para mandos, Steam Deck y configuraciones de accesibilidad — los menús radiales/táctiles de Steam Input envían pulsaciones rápidas y no pueden mantener una tecla. Guardar la Pistola de construcción FICSIT, cambiar de edificio o abrir un panel siempre libera el modo. **Desactivado por defecto** — el comportamiento clásico de mantener para usar permanece intacto hasta que lo actives, y volver a desactivarlo lo restaura instantáneamente. Consulta [Mando y Steam Deck](es-Controller-and-Steam-Deck) para configuraciones de menús radiales. (Añadido en la 34.2.0.)

## Incrementos de desplazamiento

Se encuentran en **Comportamiento de construcción** en la configuración del mod. Cuánto cambia cada muesca de la rueda del ratón una transformación de cuadrícula. Estos cuatro incrementos son compartidos por el Escalado de cuadrícula, Extensión, Restaurar y el Recorrido Smart, por lo que ajustarlos aquí cambia la sensación en todos los lugares donde desplaces para construir. (Añadido en la 33.5.3.)

- **Incremento de espaciado** (m) — metros de espaciado añadidos por muesca de desplazamiento (también espaciado de Extensión y avance de un segmento de Recorrido).
- **Incremento de pasos** (m) — metros de escalonamiento por muesca (también elevación de un segmento de Recorrido).
- **Incremento de escalonado** (m) — metros de escalonado por muesca (también desplazamiento de un segmento de Recorrido).
- **Incremento de rotación** (grados) — grados de rotación por muesca (también giro de un segmento de Recorrido).

Los valores predeterminados son 0.5 m y 5°. Los incrementos de distancia aceptan 0.1–8 m; la rotación acepta 0.5–90°.

## Panel Smart

- **Aplicar colocación inmediatamente** controla la geometría de cuadrícula/transformación. Cuando está desactivado, Aplicar actualiza la vista previa; cerrar descarta las ediciones de colocación no aplicadas.
- **Aplicar ediciones de segmento inmediatamente** es el control de geometría de Recorrido correspondiente.
- Las preferencias de conexión, recetas y controles de edificios nativos aplicables permanecen activos y se etiquetan por separado.
- Un panel movido manualmente recuerda su posición entre guardados; usa el restablecimiento de posición para restaurarla.

## Mejora Smart

- **Preservar grupos de desmontaje** está activado por defecto. Los reemplazos compatibles mantienen su grupo original; desactivarlo omite la transferencia de Smart sin eliminar la pertenencia nativa.

## HUD

- Mostrar u ocultar el HUD.
- Cambiar la escala de HUD.
- Cambiar la posición de HUD.
- Elegir uno de los seis temas de HUD.
- Entra en **Editar diseño de HUD después de Reanudar**, luego mueve/redimensiona, previsualiza, guarda o cancela.
- **Restablecer apariencia de HUD** restaura los valores predeterminados. La apariencia de HUD y las posiciones de los paneles se aplican a todas las partidas localmente; el alcance de la cámara no las cambia.

## Alcances de Smart Camera 2.0

En **Mods → Smart! Camera**, las vistas aparecen automáticamente bajo los nombres de sus mods y cámaras proveedores, incluidas las vistas inactivas. La vista integrada de la pistola de construcción tiene un control de activación independiente. La posición por vista está normalizada entre 0 y 1, la resolución es de 64 a 2048 píxeles por eje, la escala es de 0.1 a 2, la tasa de captura es de 5 a 60 por segundo y el brillo es de -3 a +3 EV. Las distancias de cámara aplicables para edificios son de 5 a 50 m. La configuración de la cámara se aplica inmediatamente; las vistas ocultas por los menús se actualizan cuando reanudas. **Todas las partidas** parchea solo el campo editado en los perfiles globales y los perfiles guardados existentes para esa cámara, incluido el mundo actual. **Esta partida** cambia solo el perfil de guardado nativo actual. Los campos no relacionados y otras cámaras permanecen intactos.

**Usar sugerencias de mods** en Todas las partidas restablece esa cámara entre partidas. **Usar configuración global** en Esta partida elimina solo la anulación actual. El restablecimiento de encuadre/distancia cambia solo esos dos campos. Las ediciones de diseño se previsualizan hasta el **Hecho / Bloquear** compartido; Cancelar descarta los cambios pendientes de diseño/HUD. Ver [Smart Camera](es-Smart-Camera).

## Flechas

- Mostrar u ocultar las flechas de dirección.
- Activar la animación de órbita.
- Mostrar u ocultar las etiquetas X/Y/Z.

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
