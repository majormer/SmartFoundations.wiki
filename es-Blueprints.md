[English](Blueprints) · [Deutsch](de-Blueprints) · [Español](es-Blueprints) · [Français](fr-Blueprints) · [Italiano](it-Blueprints) · [日本語](ja-Blueprints) · [한국어](ko-Blueprints) · [Polski](pl-Blueprints) · [Português (Brasil)](pt-BR-Blueprints) · [Русский](ru-Blueprints) · [Türkçe](tr-Blueprints) · [简体中文](zh-Hans-Blueprints) · [繁體中文](zh-Hant-Blueprints) · [Български](bg-Blueprints) · [Magyar](hu-Blueprints) · [Norsk](no-Blueprints) · [Українська](uk-Blueprints) · [Tiếng Việt](vi-Blueprints) · [العربية](ar-Blueprints) · [فارسی](fa-Blueprints) · [ไทย](th-Blueprints)

> Las capturas compartidas muestran la interfaz en inglés.

# Planos de Smart!

Repite un Plano guardado en una cuadrícula de Smart y conecta extremos compatibles entre copias vecinas. Cada copia sigue siendo un Plano estándar independiente; Smart añade las conexiones entre ellos al coste de construcción normal.

## Diseña las conexiones que pretendes

Deja **extremos abiertos** en los bordes que quieras conectar: finales de cinta, tubería, Hipertubo o vía de tren, o puntos finales de Rutas de vehículo dirigidas. Un puerto de máquina o distribuidor por sí solo no es una solicitud para conectar todos los puertos coincidentes cercanos. Conserva extremos claros y compatibles y revisa la vista previa.

1. Guarda el módulo repetible en el Diseñador de planos estándar.
2. Selecciona ese Plano en la pistola de construcción FICSIT.
3. Aumenta la cuadrícula y ajusta el espaciado.
4. Inspecciona las vistas previas de las uniones y el coste total de materiales, y luego construye.

## Uniones compatibles

| Familia | Qué comprobar |
|---|---|
| Cintas | Extremos abiertos compatibles y flujo de objetos; límites estándar de tramo, curva y pendiente |
| Tuberías | Extremos coincidentes abiertos; límites estándar de enrutamiento y longitud |
| Hipertubos | Extremos abiertos compatibles; una ruta continua y una entrada alimentada para el viaje |
| Vías de tren | Puntos finales coincidentes libres; curvas válidas de forma estándar con un límite de 100 m para toda la spline |
| Rutas de vehículo | Extremos libres dirigidos compatibles; conserva la dirección de viaje y la validez estándar de la ruta |
| Electricidad | Enchufes elegibles coincidentes con capacidad; activa también la Auto-conexión de electricidad |

Las conexiones pueden unir filas y columnas vecinas. Los puntos finales de tubería/Hipertubo verticales pueden unirse a copias apiladas compatibles. Las conexiones internas existentes se conservan; los puntos finales que están ocupados, son ambiguos o inválidos no son permiso para inventar una ruta.

## Apila Planos usando extremos de cinta elevadora

Sin extremos de cinta elevadora abiertos elegibles, las copias apiladas usan el **espaciado Z** predeterminado configurado.

Con extremos de cinta elevadora, Smart busca puntos finales de cinta elevadora no resueltos compatibles que apunten en direcciones opuestas con flujo de cinta compatible. Intenta alinear las copias apiladas usando **un espaciado Z compartido para toda la cuadrícula**. Una cinta de conexión puede tener una ligera pendiente cuando las reglas estándar de la cinta lo permiten; los puntos finales no tienen que formar una línea recta perfectamente nivelada.

Esto no es un desplazamiento Z separado para cada carril, y no conecta todos los puertos de máquina. Los extremos conflictivos o ambiguos no pueden definir varias alturas de capa diferentes. Comprueba el espaciado seleccionado y la vista previa de la unión en lugar de asumir que todos los extremos se pueden unir. La colocación de la cinta elevadora, la pendiente de la cinta, la longitud, los desbloqueos y los materiales conservan las restricciones estándar.

## Espaciado y configuración

En **Comportamiento del edificio**, establece valores separados de **Espaciado X/Y/Z predeterminado del Plano (m)**. Los predeterminados son 1 m; 0 permite la colocación sin huecos. El espaciado del Panel sustituye esos valores durante la sesión del Plano; cambiar de Plano o guardar la pistola restaura los predeterminados configurados. La alineación de extremos de cinta elevadora puede determinar un intervalo Z compartido para diseños apilados elegibles como se describe arriba.

**Auto-conexión de uniones de Planos** es independiente de la Auto-conexión cercana normal de Cintas/Tuberías. Las uniones de electricidad requieren además **Auto-conexión de electricidad**. Los cables internos cuentan para la capacidad del enchufe, y cada cara de toma de corriente de pared tiene sus propios espacios. Los circuitos internos separados permanecen separados.

## Propiedad, límites y multijugador

Cada copia sigue siendo desmontable de forma independiente. Dentro de un Diseñador estándar, la construcción permitida de Smart pertenece a ese Diseñador; Smart no otorga permiso para colocar un edificio que el Diseñador rechaza.

El **Límite de seguridad de colocación de planos** en Comportamiento de construcción está activado de forma predeterminada. Para un cliente multijugador remoto, bloquea una cuadrícula de planos estimada en más de 2.000 edificios, contando el original y todas las copias. Puede desactivar esta configuración en vivo para intentar una colocación más grande, con mayor riesgo de congelación, desconexión y fallo. Las comprobaciones normales de materiales, colocación y carga útil de construcción siguen aplicándose. Construya en secciones más pequeñas si se rechaza una colocación.

El multijugador usa validación autoritativa y costes normales. Un punto final cambiado o recursos insuficientes pueden invalidar una vista previa previamente válida. Consulta [Auto-conexión](es-Auto-Connect) y [Compatibilidad y multijugador](es-Compatibility-and-Multiplayer).

## Ejemplo de extremos de cinta elevadora apilados


![Dos plantas de fábrica creadas con planos, cada una con un Constructor y elevadores exteriores. Smart! conecta el elevador de salida de la planta inferior con el de entrada de la superior.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-factory-floors.png)

Dos plantas de fábrica creadas con planos, cada una con un Constructor y elevadores exteriores. Smart! conecta el elevador de salida de la planta inferior con el de entrada de la superior.

Coloca los elevadores fuera de la planta de fábrica para que sus ejes y carcasas no interfieran con los edificios repetidos. Deja abiertos extremos de entrada y salida compatibles en los límites de cada planta. Smart! puede utilizar esos extremos para elegir una separación común entre plantas y conectar las copias. Esta imagen muestra la disposición de las conexiones; aún hay que configurar las recetas de producción y la alimentación eléctrica.

## Conexiones entre planos de Vía de tren y Ruta de vehículo

![En primer plano, Smart! une dos módulos de plano de Vía de tren mediante el tramo central. Se ven ambos extremos exteriores y las dos uniones.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-rail-seam.png)

En primer plano, Smart! une dos módulos de plano de Vía de tren mediante el tramo central. Se ven ambos extremos exteriores y las dos uniones.

Deja un extremo libre de Vía de tren en cada límite previsto. La vía de conexión debe cumplir los límites de curvatura y longitud del juego. No basta con que parezca alineada: comprueba que la vista previa una realmente ambos extremos.

![Los tramos dirigidos de Ruta de vehículo unen copias de planos vecinas. Las flechas muestran los sentidos opuestos de circulación de los dos carriles paralelos.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-vehicle-seam.png)

Los tramos dirigidos de Ruta de vehículo unen copias de planos vecinas. Las flechas muestran los sentidos opuestos de circulación de los dos carriles paralelos.

Selecciona una Ruta de vehículo para construir y ver sus flechas de dirección. Une un extremo de salida con uno de llegada compatible; la proximidad por sí sola no crea una ruta dirigida. Aquí los colores muestran los tramos de ruta con la herramienta de construcción, no un nuevo recorrido de Recorrido. Este primer plano se centra en las uniones entre copias.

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
