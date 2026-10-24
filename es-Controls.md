[English](Controls) · [Deutsch](de-Controls) · [Español](es-Controls) · [Français](fr-Controls) · [Italiano](it-Controls) · [日本語](ja-Controls) · [한국어](ko-Controls) · [Polski](pl-Controls) · [Português (Brasil)](pt-BR-Controls) · [Русский](ru-Controls) · [Türkçe](tr-Controls) · [简体中文](zh-Hans-Controls) · [繁體中文](zh-Hant-Controls) · [Български](bg-Controls) · [Magyar](hu-Controls) · [Norsk](no-Controls) · [Українська](uk-Controls) · [Tiếng Việt](vi-Controls) · [العربية](ar-Controls) · [فارسی](fa-Controls) · [ไทย](th-Controls)

> Las capturas compartidas muestran la interfaz en inglés.

# Controles

Los controles de Smart! están disponibles en **Opciones > Asignación de teclas > "Controles del Mod Smart!"**, por lo que puedes reasignarlos. (Las teclas de Smart! Camera están en la sección adyacente **"Controles de Smart! Camera"**.)

## Elige un método de control

| Característica | Panel Smart | Controles y retroalimentación del mundo |
|---|---|---|
| Cuadrícula y transformaciones | **K → Escalado**: recuentos directos, espaciado, incrementos, escalonado y rotación | Modificador + rueda o teclado numérico; HUD muestra el objetivo y valor actuales |
| Auto-Conexión | Sección de conexión aplicable; `U` abre la configuración de conexión en construibles compatibles | Las rutas generadas y las flechas de flujo aparecen en la vista previa; disparar normalmente con la pistola de construcción las construye |
| Extensión | **K → Extensión → Seleccionar fuente**; resumen de la fuente, controles de dirección y colocación | La permanencia sobre la fuente coincidente sigue siendo un atajo; la rueda sin modificar cicla la dirección; los controles de escalado repiten el módulo |
| Recorrido | **K → Recorrido**: controles de segmento, ruta y conexión | Dirige usando los controles de Recorrido documentados; HUD informa el segmento y ruta activos |
| Mejorar | **K → Mejorar**: Radio/Red, objetivo, escaneo, niveles y revisión de materiales | **Seleccionar objetivo** de la Red acepta temporalmente un clic en el mundo; HUD no es un formulario de mejora |
| Restaurar | **K → Restaurar**: Preajustes de cuadrícula y Módulos | Después de cargar, ajusta la vista previa con los controles de escalado; `U` + `Num 9/3` cicla las restauraciones recientes |
| Diseño de HUD/Cámara | `F8` abre la edición del diseño | Arrastra/redimensiona mientras está desbloqueado; **Hecho / Bloquear** confirma; el modo/zoom de la Cámara también tienen sus propias teclas |

Solo se ofrecen los controles aplicables al construible seleccionado. El HUD es retroalimentación en vivo, no otro panel de entrada directa. Los valores predeterminados a continuación se pueden reasignar; consulta la página de cada función para su flujo de trabajo y restricciones.

![El Panel de escalado ofrece valores de colocación directos junto a la vista previa del mundo.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

El Panel permite introducir valores directamente; la rueda y el teclado ajustan la misma colocación, con información en el HUD.

## Teclas predeterminadas

| Tecla | Qué hace |
|-----|--------------|
| `K` | Abrir o cerrar la ventana compartida de Escalado / Extensión / Recorrido / Mejorar / Restaurar |
| `F8` | Edita el diseño de HUD; con Smart Camera instalado, edita los diseños de HUD y de la cámara juntos |
| `Num Decimal` | Alterna la asistencia de construcción Smart para esta sesión |
| `Num 8` | Aumenta el valor activo |
| `Num 5` | Disminuye el valor activo |
| `Num 6` | Aumenta el recuento de la cuadrícula Y |
| `Num 4` | Disminuye el recuento de la cuadrícula Y |
| `Num 9` | Aumenta el recuento de la cuadrícula Z |
| `Num 3` | Disminuye el recuento de la cuadrícula Z |
| `X` | Mantén para ajustar X con los controles compartidos o la rueda del ratón |
| `Z` | Mantén para ajustar Y con los controles compartidos o la rueda del ratón |
| `X + Z` | Mantén ambas para ajustar Z con los controles compartidos o la rueda del ratón |
| `;` | Mantén el modo Espaciado |
| `I` | Mantén el modo Incrementos |
| `Y` | Mantén el modo Escalonado |
| `,` | Mantén el modo Rotación |
| `Num 0` | Cicla el eje del modo activo |
| `U` | Selección de receta en edificios de producción; configuración de conexión o soportes de señal en construibles aplicables |
| `Num 1` | Alterna las flechas de dirección |
| `Mouse Wheel` | Ajusta el modo Smart activo, o rota de forma estándar cuando no hay un modo Smart activo |

## Desactivar temporalmente Smart

Pulsa **Num Decimal** para alternar la asistencia de construcción Smart para tu sesión actual. Desactivarla cancela la vista previa Smart activa. Selecciona una receta de nuevo para colocar normalmente, incluyendo planos estándar demasiado grandes para una colocación Smart. Pulsa la misma tecla para reactivar la asistencia.

Tu configuración de mod guardada permanece intacta. La elección sobrevive a los cambios de receta y a guardar el equipo, y cada jugador multijugador controla su propia asistencia. Reasigna **Alternar Smart (Sesión)** en Opciones si tu teclado no tiene teclado numérico. Esto es independiente del atajo de doble pulsación Num 0 a continuación.

Consulta [Asistencia de Smart](es-Smart-Assistance) para el flujo de trabajo completo.

## Escalado básico

Cuando solo estás escalando una cuadrícula:

- `Num 8` / `Num 5` cambia X.
- `Num 6` / `Num 4` cambia Y.
- `Num 9` / `Num 3` cambia Z.

Para escalar con la rueda del ratón, mantén pulsado `X`, `Z` o ambos.

## Teclas de modo

Algunas teclas se mantienen pulsadas para cambiar temporalmente la función de los controles de aumento/disminución.

| Mantener | Modo | Úsalo para |
|------|------|------------|
| `;` | Espaciado | Añadir o quitar huecos |
| `I` | Incrementos | Elevar cada fila o columna |
| `Y` | Escalonado | Desplazar filas o capas |
| `,` | Rotación | Crear un arco horizontal |
| `U` | Receta | Elegir o borrar una receta |

Mientras mantienes uno de estos modos, usa `Num 8`, `Num 5` o la rueda del ratón para ajustar el valor. Pulsa `Num 0` — o pulsa rápidamente **de nuevo la tecla de modo que estás manteniendo** — para cambiar el eje que el modo está editando, sin tener que buscar el teclado numérico.

## Escalonado: Apilado y Plano

El Escalonado tiene cuatro patrones, agrupados en dos familias:

- **Apilado** — una pila vertical que se inclina a medida que sube.
- **Plano** — una fila que se desplaza lateralmente a medida que avanza.

`Num 0` alterna entre Apilado y Plano, pulsar de nuevo la tecla de Escalonado (`Y`) cambia la dirección dentro de la familia, y `Num 9` / `Num 3` saltan directamente a Apilado o Plano.

## Controles relativos al jugador (opcional)

Activa **Controles relativos al jugador** en la configuración del mod (Comportamiento de construcción) y la construcción seguirá la dirección en la que miras en lugar de los ejes fijos de la brújula:

- La **rueda del ratón** aumenta la construcción hacia donde estés mirando.
- El teclado numérico se convierte en una **brújula**: `Num 8` / `Num 5` lejos de ti y hacia ti, `Num 6` / `Num 4` a tu derecha e izquierda, `Num 9` / `Num 3` arriba y abajo.
- Mientras mantienes un modo de transformación, el HUD indica lo que la rueda está controlando — **Adelante**, **Lateral** o **Vertical** — y un toque rápido de la tecla de modo cambia entre ellos.

Está desactivado por defecto, por lo que tus controles clásicos permanecen sin cambios hasta que lo actives. El Panel Smart siempre permanece en X/Y/Z fijos.

## Soportes rotados y controles de ruta

Para recorridos verticales de Tubería/Hipertubo en pared con Relativo al jugador activado, **X+Z + rueda** escala verticalmente y **Z + rueda** escala lateralmente. El Panel sigue exponiendo X/Y/Z del edificio; las flechas muestran las direcciones rotadas. Los controles nativos de pilares siguen de manera similar el marco inclinado aceptado.

El Recorrido utiliza controles relativos al segmento para avanzar, carriles, niveles, giro, ascenso y desplazamiento. Relativo al jugador no remapea esos significados de ruta. Inicia o reanuda un bus de conductos manteniendo su **soporte apilable coincidente**, no la receta de tubería/cinta en sí. Consulta [Smart Recorrido](es-Smart-Walking).

Valores predeterminados de cámara: `[` recorre los ángulos de construcción, `]` + rueda ajusta la distancia, y **F8** entra/sale de la edición de diseño. Cada acción se puede reasignar. Fuera del Modo de edición, las superposiciones no interceptan los clics de colocación. Las cámaras suministradas con poses absolutas del mundo usan los controles de puntería del mod que las suministra en lugar de las teclas de ángulo de construcción.

## Repetir una restauración reciente

Mantén pulsado `U` y pulsa `Num 9` para recorrer los preajustes de Restauración Smart que has aplicado en esta sesión (del más reciente al más antiguo), o `Num 3` para retroceder. Cada uno se arma igual que al pulsar **Aplicar** en el Panel Smart — por lo que colocar la misma restauración una y otra vez es simplemente apuntar, hacer clic, `U` + `Num 9`, apuntar, hacer clic.

## Doble pulsación de Num 0

Pulsar dos veces `Num 0` sin mantener ninguna tecla de modo activa/desactiva la Conexión automática y Extensión Smart para la sesión actual. Esto es útil cuando Smart! está intentando ayudar pero quieres una colocación normal.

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
