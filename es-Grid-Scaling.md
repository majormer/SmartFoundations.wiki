[English](Grid-Scaling) · [Deutsch](de-Grid-Scaling) · [Español](es-Grid-Scaling) · [Français](fr-Grid-Scaling) · [Italiano](it-Grid-Scaling) · [日本語](ja-Grid-Scaling) · [한국어](ko-Grid-Scaling) · [Polski](pl-Grid-Scaling) · [Português (Brasil)](pt-BR-Grid-Scaling) · [Русский](ru-Grid-Scaling) · [Türkçe](tr-Grid-Scaling) · [简体中文](zh-Hans-Grid-Scaling) · [繁體中文](zh-Hant-Grid-Scaling) · [Български](bg-Grid-Scaling) · [Magyar](hu-Grid-Scaling) · [Norsk](no-Grid-Scaling) · [Українська](uk-Grid-Scaling) · [Tiếng Việt](vi-Grid-Scaling) · [العربية](ar-Grid-Scaling) · [فارسی](fa-Grid-Scaling) · [ไทย](th-Grid-Scaling)

> Las capturas compartidas muestran la interfaz en inglés.

# Escalado de cuadrícula

El Escalado de cuadrícula es la función principal de Smart!. Permite que una vista previa de la Pistola de construcción FICSIT se convierta en muchos elementos construibles.

Úsalo para:

- Grandes plataformas de cimientos.
- Filas de máquinas.
- Paredes de almacenamiento.
- Paredes, rampas, barreras y otros elementos construibles simples repetidos.

![Recuentos de cuadrícula y su vista previa de cimientos correspondiente](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## Cómo usarlo

1. Equipa un elemento construible.
2. Apunta a donde quieras que vaya el primer elemento construible.
3. Aumenta X, Y o Z hasta que la vista previa coincida con la disposición que deseas.
4. Haz clic una vez para construir toda la cuadrícula.

Smart! muestra la vista previa completa antes de confirmar. Cada elemento construible copiado cuesta materiales.

## Controles del Panel, rueda y teclado

- **Panel:** abre **K → Escalado**, introduce los recuentos de **Cuadrícula** X/Y/Z y usa el botón de dirección de cada eje. Pulsa **Aplicar** si las ediciones de colocación inmediata están desactivadas.
- **Rueda del ratón:** mantén pulsado `X` para X, `Z` para Y o `X + Z` para Z, y luego desplázate.
- **Teclado numérico:** usa `8/5` para X, `6/4` para Y y `9/3` para Z.

El HUD en tiempo de ejecución informa sobre la cuadrícula y el ajuste activo. Relativo al jugador cambia cómo los controles del mundo eligen la dirección; el Panel conserva los ejes X/Y/Z de la cuadrícula. Consulta [Controles](es-Controls) y [Transformaciones](es-Transforms).

## Entender X, Y y Z

| Eje | En lenguaje sencillo |
|------|-------------------|
| X | Hacia adelante/atrás desde el elemento construible inicial |
| Y | Hacia izquierda/derecha desde el elemento construible inicial |
| Z | Capas hacia arriba/abajo |

La dirección exacta sigue la rotación del elemento construible. Si giras el holograma, la cuadrícula gira con él.

## Valores negativos

Usa los botones de dirección +/− por eje del Panel, o los controles direccionales correspondientes, para hacer crecer una cuadrícula en la dirección opuesta. Esto es útil cuando el punto de inicio está en el lado lejano de una disposición y quieres que la cuadrícula crezca hacia ti.

Para el flujo de trabajo completo de colocación de cintas elevadoras, consulta [Cuadrículas de cinta elevadora](es-Conveyor-Lift-Grids).

## Formas seleccionadas y ejes especiales

Las cintas elevadoras Mk.1–Mk.6 se pueden repetir después de seleccionar el primer extremo, la altura y la orientación superior. Las copias conservan la forma y el sentido del flujo de la cinta elevadora; cada una necesita su propia conexión compatible con las reglas del juego. Los pilares del juego usan su inclinación admitida para las copias y el espaciado. Los soportes de pared para tubería y para hipertubo siguen la rotación del elemento base seleccionado, incluidos los tramos verticales. Las flechas y los controles relativos al jugador usan la misma orientación; el Panel conserva los campos X/Y/Z.

Las vigas conservan la longitud y el modo seleccionados, las escaleras conservan el espaciado nativo de los segmentos y las Plataformas de salto conservan su ángulo de lanzamiento seleccionado. Las cuadrículas de señales ofrecen soportes **Auto / Ninguno**; usa el desplazamiento ordinario para posicionarlas. Aún se aplican los permisos de montaje y colocación nativos.

## Cuadrículas grandes

Smart! está diseñado para construir a gran escala. Las vistas previas grandes utilizan representaciones más ligeras cuando son compatibles, y ampliar una cuadrícula añade la nueva parte: todo lo que ya has colocado permanece en su sitio en lugar de redibujar toda la vista previa. Saltar directamente a una cuadrícula muy grande se completa progresivamente en uno o dos momentos en lugar de congelarse mientras todo aparece a la vez. (Las cuadrículas extremadamente grandes siguen limitadas por la cantidad que el motor del juego puede manejar a la vez; Smart! te avisará cuando te acerques a ese límite. Si una colocación es demasiado grande para que el juego la acepte en un solo clic, Smart! ahora la rechaza con un mensaje de "Colocación demasiado grande" en lugar de fallar silenciosamente: tu vista previa permanece activa, así que simplemente reduce la escala uno o dos incrementos, coloca y continúa la cuadrícula desde allí.)

## Construcciones compatibles

Smart! funciona mejor con construcciones estándar que tienen un tamaño conocido y un comportamiento de colocación normal. Algunos hologramas especiales de Satisfactory son más complicados y pueden necesitar soporte dedicado de Smart!.

Las construcciones tipo poste también se escalan: Postes de cinta transportadora, Soportes para tuberías y Soporte de pared para tubería. Smart! mantiene su altura (y el ángulo superior de un soporte de tubería) a lo largo de toda la línea. Cuando escalas una línea de soportes, Smart! también puede construir la cinta o tubería entre ellos; consulta [Auto-Conexión](es-Auto-Connect).

Las Tomas de corriente de pared Mk.1-Mk.3 de una y doble cara admiten el escalado de cuadrícula con un intervalo predeterminado de 1 m. Sus vistas previas de electricidad respetan la capacidad de conexión de cada cara de la toma.

Si una construcción no se escala correctamente, prueba primero con una más pequeña e informa del nombre de la construcción en un problema (issue).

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
