[English](Compatibility-and-Multiplayer) · [Deutsch](de-Compatibility-and-Multiplayer) · [Español](es-Compatibility-and-Multiplayer) · [Français](fr-Compatibility-and-Multiplayer) · [Italiano](it-Compatibility-and-Multiplayer) · [日本語](ja-Compatibility-and-Multiplayer) · [한국어](ko-Compatibility-and-Multiplayer) · [Polski](pl-Compatibility-and-Multiplayer) · [Português (Brasil)](pt-BR-Compatibility-and-Multiplayer) · [Русский](ru-Compatibility-and-Multiplayer) · [Türkçe](tr-Compatibility-and-Multiplayer) · [简体中文](zh-Hans-Compatibility-and-Multiplayer) · [繁體中文](zh-Hant-Compatibility-and-Multiplayer) · [Български](bg-Compatibility-and-Multiplayer) · [Magyar](hu-Compatibility-and-Multiplayer) · [Norsk](no-Compatibility-and-Multiplayer) · [Українська](uk-Compatibility-and-Multiplayer) · [Tiếng Việt](vi-Compatibility-and-Multiplayer) · [العربية](ar-Compatibility-and-Multiplayer) · [فارسی](fa-Compatibility-and-Multiplayer) · [ไทย](th-Compatibility-and-Multiplayer)

# Compatibilidad y multijugador

Smart! está diseñado para ser compatible con las partidas guardadas. Coloca edificios normales de Satisfactory y cobra los costes de materiales normales.

## Versión del juego compatible

Smart! 35.0.0 está destinado a **Satisfactory 1.2.4 / CL 502094 o posterior** y **SML 3.12.x**. Actualiza el juego y el cargador de mods antes de instalar. Las versiones antiguas del juego no son compatibles.

Smart Camera 2.0 y Smart! 35.0 deben actualizarse como un par compatible cuando ambos estén instalados. Camera también funciona solo; las herramientas de construcción de Smart no requieren Camera. Las preferencias de Camera y la apariencia de HUD pertenecen a cada jugador local, no a todos los del servidor.

## Seguridad de la partida guardada

Si eliminas Smart!, los edificios que colocó deberían permanecer como edificios normales de Satisfactory. Pierdes las herramientas de conveniencia de Smart!, pero la fábrica debería seguir siendo cargable.

## Otros mods

Smart! funciona mejor con:

- Construcciones nativas.
- Construcciones de mods que se comportan como construcciones normales de Satisfactory.
- Comportamiento estándar de colocación y holograma.

Algunas construcciones de mods o inusuales pueden no escalar correctamente hasta que Smart! tenga soporte explícito para ellas.

## Multijugador

Smart! funciona en multijugador en servidores dedicados. Todas las funciones de Smart! — Escalado de cuadrícula, Auto-conexión (cintas, tuberías y electricidad), Smart Planos, Extensión, Smart Mejorar, Smart Restaurar y Smart Desmontar — funcionan cuando juegas como cliente, con costes de construcción normales. Todo lo que Smart! coloca es una construcción estándar del juego, totalmente replicada: otros jugadores la ven, pueden usarla y pueden desmontarla, igual que si la hubieras construido a mano.

- **Servidores dedicados:** se admiten tanto Windows como Linux.
- **Límite de tamaño de Smart Planos:** una sola colocación de planos en cuadrícula en un servidor tiene un tope (aproximadamente un par de miles de edificios, o unos cientos de cintas/tuberías de conexión, lo que ocurra primero). Si te pasas, Smart! rechaza la colocación — el HUD te indica que construyas en secciones más pequeñas, y la cuadrícula permanece activa para que puedas hacerlo. El límite seguro de carga de construcción también se aplica en sesiones de un solo jugador y de servidor local. Desactiva [Smart Asistencia](es-Smart-Assistance) y selecciona la receta de nuevo para colocar un plano vanilla grande normalmente.
- **Las cuadrículas grandes se construyen progresivamente:** confirmar una construcción escalada muy grande la construye en segundo plano durante unos momentos, por lo que el servidor se mantiene receptivo y nadie se desconecta mientras se construye.
- **Para administradores de servidores:** instala la misma versión de Smart! en el servidor y en cada cliente. El Gestor de Mods mantiene estas versiones emparejadas cuando actualizas.
- **Smart Camera** (el mod complementario) también funciona en multijugador.

El multijugador es más reciente que el modo de un solo jugador, por lo que si algo se comporta de manera diferente en una sesión multijugador en comparación con el modo de un solo jugador, es un error — infórmalo en GitHub o Discord, y menciona qué estabas construyendo y si eras el anfitrión o un cliente.

El interruptor de asistencia de sesión de cada jugador afecta solo a sus propias herramientas de construcción. La Extensión/Restauración remota mantiene la vista previa y la configuración del anfitrión del servidor local separadas de la operación del cliente.

## Informes conocidos aún bajo investigación

- Bloqueos intermitentes por lluvia/desmontaje ([#514](https://github.com/majormer/SmartFoundations/issues/514)); la protección ha mejorado, pero la causa subyacente no está resuelta.
Los perfiles de espaciado de edificios de terceros no se mantienen generalmente. El espaciado manual compatible es una solución alternativa, no una promesa de soporte para el conjunto completo de edificios de otro mod.

Al informar de estos, incluye las versiones del juego/Smart!/SML, si eres anfitrión o cliente, el diseño y la configuración, otros mods instalados y una partida guardada o plano que reproduzca el comportamiento cuando esté disponible.

## Diseñador de planos

Las colocaciones nativas admitidas conservan la propiedad del Diseñador para que se capturen cuando se guarda el Plano. Smart no elimina las restricciones nativas del Diseñador: un edificio inválido allí en vanilla no se vuelve válido a través de Smart. Consulta [Edificios admitidos](es-Supported-Buildings) para los flujos de trabajo aplicables.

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
