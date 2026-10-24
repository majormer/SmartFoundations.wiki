[English](Smart-Walking) · [Deutsch](de-Smart-Walking) · [Español](es-Smart-Walking) · [Français](fr-Smart-Walking) · [Italiano](it-Smart-Walking) · [日本語](ja-Smart-Walking) · [한국어](ko-Smart-Walking) · [Polski](pl-Smart-Walking) · [Português (Brasil)](pt-BR-Smart-Walking) · [Русский](ru-Smart-Walking) · [Türkçe](tr-Smart-Walking) · [简体中文](zh-Hans-Smart-Walking) · [繁體中文](zh-Hant-Smart-Walking) · [Български](bg-Smart-Walking) · [Magyar](hu-Smart-Walking) · [Norsk](no-Smart-Walking) · [Українська](uk-Smart-Walking) · [Tiếng Việt](vi-Smart-Walking) · [العربية](ar-Smart-Walking) · [فارسی](fa-Smart-Walking) · [ไทย](th-Smart-Walking)

> Las capturas compartidas muestran la interfaz en inglés.

# Smart Recorrido

Recorrido crea una ruta conectada un segmento a la vez. Úsalo para líneas paralelas de cintas, tuberías, Hipertubos, vías de tren y Rutas de vehículos. Previsualiza la ruta antes de construir y cobra los materiales normales para la nueva construcción.

![Recorrido de tubería de tres carriles con un giro y ascenso en una plataforma despejada](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-bus.png)

## Iniciar una ruta nueva

1. Equipa un **Poste de cinta transportadora apilable**, **Soporte de tubería apilable** o **Soporte de hipertubo apilable** para esa familia. Para vías o Rutas de vehículos, selecciona el objeto construible nativo correspondiente.
2. Apunta a una ubicación de inicio válida, luego abre **K → Recorrido**. Los objetos construibles solo de ruta abren esta tarea directamente.
3. Añade y dirige segmentos. Revisa toda la previsualización, luego dispara la Pistola de construcción FICSIT para construirla.

## Reanudar un conjunto de líneas existente

Sostener una tubería o cinta por sí sola no es el punto de entrada. **Equipa el soporte apilable correspondiente**, incluso cuando quieras continuar desde una tubería o cinta existente.

1. Cierra el Panel y equipa ese soporte.
2. Apunta a un **extremo abierto** de la línea existente, o a su soporte apilable compatible en el extremo.
3. Abre **K → Recorrido** sin colocar un nuevo soporte de inicio.
4. Revisa el resumen de **Reanudar**: los carriles, niveles y espaciado deben describir el conjunto de líneas que pretendías continuar.
5. Avanza la nueva ruta e inspecciona las conexiones antes de construir.

Smart puede reconocer una sección transversal regular como cuatro líneas lado a lado, un conjunto de líneas 3×3 o una cuadrícula colocada manualmente compatible. El inicio debe ser horizontal y los extremos deben estar abiertos y ser inequívocos. Se excluyen los accesorios de pared/suelo. Un extremo ocupado o una disposición irregular no es un objetivo de reanudación válido. La continuación puede ascender después del inicio horizontal.

Las líneas y soportes existentes permanecen en su lugar; solo se cobra la nueva construcción.

## Añadir carriles y trabajar hacia atrás

Aumenta el número de carriles o niveles del conjunto de líneas reanudado para añadir más líneas. Por ejemplo, reanuda cuatro carriles y crece a seis: los cuatro originales permanecen intactos, mientras que Smart suministra los soportes de inicio faltantes y nuevas piezas de ruta para los carriles añadidos. La expansión no se limita a dos carriles adicionales.

Después de construir, reanuda desde el inicio abierto de un carril añadido y recorre hacia atrás hacia su fuente. El flujo de la cinta se preserva por carril, incluidos los conjuntos de líneas cuyas cintas funcionan en direcciones opuestas. Inspecciona las flechas de flujo; invertir la dirección en la que recorres no debe invertir la dirección de transporte de una cinta existente.

## Dirigir y editar

| Control | Operación de Recorrido |
|---|---|
| Avance / Escala X | Añadir un segmento; disminuir para eliminar el último segmento |
| Escala Y / Z | Ajustar carriles / niveles del conjunto de líneas donde sea compatible |
| Espaciado | Distancia de avance del segmento |
| Rotación | Giro |
| Incrementos | Ascender o descender |
| Escalonado | Desplazamiento lateral |

Consulta [Controles](es-Controls) para los valores predeterminados. Recorrido es **relativo al segmento**; el escalado Relativo al jugador no cambia estos significados de ruta. Smart Camera puede seguir el segmento principal mientras permaneces al inicio.

La pestaña Recorrido enumera el **Avance, Giro, Ascenso, Desplazamiento** y la dirección de **Salida de previsualización** de cada segmento. Edita un segmento anterior para remodelar el resto de la previsualización. Con **Aplicar ediciones de segmento inmediatamente** desactivado, los valores visibles permanecen pendientes hasta Aplicar. Las opciones de conexión como nivel, enrutamiento y preferencias de flujo/estilo compatibles están activas y etiquetadas por separado.

![Tabla de segmentos de Recorrido, dirección de salida de la previsualización y opciones de conexión activas](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-segments.png)

## Reglas de familia

- Las cintas mantienen las restricciones nativas de flujo, alcance y pendiente. Usa cintas elevadoras por separado donde una cinta no pueda hacer un ascenso.
- Las tuberías y los Hipertubos siguen sus propias restricciones de enrutamiento nativas. No tienen dirección de flujo de objetos estilo cinta transportadora.
- Las curvas de vía de tren usan enrutamiento estilo nativo y **el máximo de 100 m se aplica a la pista curva completa**, no solo a la distancia recta entre extremos. Acorta un giro o divídelo en más segmentos cuando sea necesario. Las líneas separadas retienen topes separados.
- Las Rutas de vehículos son rutas dirigidas. Únete al extremo libre apropiado y usa la dirección de viaje correcta. Para probar una ruta terminada con un vehículo, proporciona las conexiones de estación nativas, combustible, energía y horario que necesita; una ruta visible por sí sola no es un servicio de transporte en funcionamiento.

## Construir o cancelar

Dispara para confirmar la nueva ruta. Materiales faltantes, extremos obsoletos o un segmento inválido nativo impiden la construcción; corrige la previsualización antes de intentarlo de nuevo. Cancela o guarda el arma para descartar una ruta no construida. Cambiar de tarea advierte cuando perdería esa ruta.

Las vistas previas de Recorrido se calculan localmente y la construcción es verificada por el juego autoritativo en multijugador. Los objetos de ruta existentes siguen siendo edificios normales de Satisfactory. Consulta [Compatibilidad y multijugador](es-Compatibility-and-Multiplayer).

## Ejemplos de vista previa de transporte

![Una curva de Recorrido de Vía de tren y su aproximación en una plataforma despejada.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/rail-walking.png)

Una curva de Recorrido de Vía de tren y su aproximación en una plataforma despejada.

![Una vista lateral elevada separa el segmento recto de la Ruta de vehículo de su continuación curva.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vehicle-walking.png)

Una vista lateral elevada separa el segmento recto de la Ruta de vehículo de su continuación curva.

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
