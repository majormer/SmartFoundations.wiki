[English](Auto-Connect) · [Deutsch](de-Auto-Connect) · [Español](es-Auto-Connect) · [Français](fr-Auto-Connect) · [Italiano](it-Auto-Connect) · [日本語](ja-Auto-Connect) · [한국어](ko-Auto-Connect) · [Polski](pl-Auto-Connect) · [Português (Brasil)](pt-BR-Auto-Connect) · [Русский](ru-Auto-Connect) · [Türkçe](tr-Auto-Connect) · [简体中文](zh-Hans-Auto-Connect) · [繁體中文](zh-Hant-Auto-Connect) · [Български](bg-Auto-Connect) · [Magyar](hu-Auto-Connect) · [Norsk](no-Auto-Connect) · [Українська](uk-Auto-Connect) · [Tiếng Việt](vi-Auto-Connect) · [العربية](ar-Auto-Connect) · [فارسی](fa-Auto-Connect) · [ไทย](th-Auto-Connect)

> Las capturas compartidas muestran la interfaz en inglés.

# Autoconexión

La autoconexión intenta crear cintas, tuberías, hipertubos y líneas eléctricas para una vista previa de Smart! cuando la conexión es evidente.

Es intencionadamente cautelosa. Si Smart! no está seguro de que la conexión sea válida, la omite en lugar de construir un diseño desordenado o roto.

## Dónde cambiar las conexiones

Abre **K → Escalado** y utiliza la sección **Autoconexión** aplicable para la construcción seleccionada. En las construcciones de logística compatibles, `U` abre los ajustes de conexión. Los valores predeterminados globales están en **Opciones → Ajustes de mods → Smart!**; las opciones de la vista previa actual están en el Panel. Las preferencias de conexión se actualizan en tiempo real, independientemente de **Aplicar colocación inmediatamente**.

Utiliza el Panel, la rueda o el teclado numérico para dar forma a la cuadrícula; inspecciona las conexiones generadas y las flechas de dirección en el mundo antes de construir. HUD informa de los valores de colocación en lugar de proporcionar otro formulario de ajustes de conexión. Consulta [Controles](es-Controls) para ver las teclas predeterminadas y el comportamiento relativo al jugador.

## Autoconexión de cintas

Utiliza la autoconexión de cintas al escalar:

- Divisores.
- Uniones de cintas transportadoras.
- Soportes para cintas.
- Filas de máquinas con entradas o salidas cercanas.

Smart! puede previsualizar cintas entre distribuidores compatibles y desde distribuidores a máquinas cercanas.

Consulta la guía paso a paso de [Autoconexión asistida por elevación](es-Lift-Assisted-Auto-Connect).

### Ramas de distribuidor

Una rama de divisor o unión debe orientarse hacia la conexión de la máquina a la que sirve. Smart! permite una rama por fábrica y no envía dos ramas hacia el mismo lado de una fila de máquinas. Las filas de máquinas opuestas pueden usar ramas opuestas. Estas reglas también se aplican a las variantes Smart, Programable y Prioritaria. Gire o reposicione el distribuidor si el puerto deseado mira hacia afuera; un puerto no utilizado que mira hacia afuera es normal y no produce por sí solo una advertencia.

### Conexiones de máquinas asistidas por elevación

Elige **Solo cintas** (predeterminado), **Cinta elevadora en distribuidor** o **Cinta elevadora en edificio** en el Panel o en los ajustes globales de autoconexión de cintas. Las opciones de elevación gestionan la diferencia de altura manteniendo el nivel plano de la cinta en la conexión de la máquina. Utiliza el escalonado y el escalado en Z para colocar divisores o uniones a diferentes alturas y distancias a lo largo de una línea de Productor.

Smart reutiliza las reglas existentes de selección de puertos, preserva el flujo y cobra por las nuevas cintas elevadoras y cintas. Los acoplamientos directos nativos coincidentes no requieren una cinta adicional y no cobran por ella. Una cinta elevadora no ignora los desbloqueos, las reglas de acoplamiento nativas ni una ruta inválida.

![Elevador junto al edificio: las vistas previas cian de cintas y elevadores conectan los divisores elevados con las entradas de los Constructores existentes.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-building-side.png)

Elevador junto al edificio: las vistas previas cian de cintas y elevadores conectan los divisores elevados con las entradas de los Constructores existentes.

## Autoconexión de tuberías

Utiliza la autoconexión de tuberías al escalar:

- Uniones de tuberías.
- Soportes para tuberías (de suelo y de pared).
- Máquinas de fluidos.
- Reguladores de fluidos.

Smart! puede previsualizar conexiones de tuberías donde los extremos de las tuberías son compatibles.

**Los soportes de tubería escalados construyen un tramo de tubería.** Cuando escalas una línea de Soportes de tubería o Soportes de pared para tubería, Smart! conecta un tramo de tubería entre las copias — de la misma manera que una línea escalada de Postes de cinta transportadoras construye un tramo de cinta. El fluido fluye a través de todo el tramo, y el punto de anclaje propio de cada soporte permanece libre, por lo que aún puedes conectarle una tubería manualmente. La altura del soporte de suelo y el ángulo de su pieza superior se mantienen en toda la línea, por lo que un tramo inclinado permanece consistente.

Las tuberías generadas heredan la pintura de una tubería de origen conectada. Un accesorio hereda la pintura solo cuando sus tuberías conectadas coinciden; mover una vista previa a una conexión sin fuente de pintura restaura su pintura original.

Los ajustes de conexión son en tiempo real: cambiar el nivel, estilo o enrutamiento de la tubería actualiza la vista previa inmediatamente. **Aplicar colocación inmediatamente** controla la geometría de la cuadrícula, no estas preferencias.

![Una cuadrícula girada de Soportes de pared para tubería con la vista previa de la tubería de conexión.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/pipe-wall-rotation.png)

Una cuadrícula girada de Soportes de pared para tubería con la vista previa de la tubería de conexión.

### Ramas de unión de tuberías

Las ramas de unión de tuberías siguen las mismas reglas de orientación y lado de máquina. Los puertos de unión en T y en cruz conservan sus direcciones reales al girar. Smart! omite una rama inadecuada mientras mantiene las conexiones válidas. Las comprobaciones de longitud de ruta y pendiente de cinta utilizan los límites de construcción nativos aplicables, en lugar de un límite universal de 25 m para tuberías o 30 grados para cintas.

## Autoconexión de hipertubos

Utiliza la autoconexión de hipertubos al escalar:

- Soportes de hipertubo apilables.
- Soportes de pared para hipertubo.

**Los soportes de hipertubo escalados construyen un tramo de hipertubo.** Cuando escalas una línea de Soportes de hipertubo apilables, Smart! coloca un tramo de hipertubo conectado entre las copias — de la misma manera que una línea escalada de Postes de cinta transportadoras construye un tramo de cinta o los Soportes de tubería construyen un tramo de tubería. El tramo sigue el espaciado y la altura de la línea y puede subir empinadamente, y el punto de anclaje propio de cada soporte permanece libre, por lo que aún puedes conectarle un hipertubo manualmente.

La autoconexión de hipertubos tiene su **propio interruptor de activación y modo de enrutamiento**, independientes de las tuberías — configúralos desde el Panel de Smart, los ajustes de autoconexión durante la construcción (mantén pulsado `U`), o la configuración del mod. Consulta [Referencia de ajustes](es-Settings-Reference).

## Tramos de soportes de pared rotados

Los elementos secundarios de soportes de pared de tuberías e hipertubos siguen la rotación completa del padre. La **Rotación de pared** del Panel ofrece **incrementos de 45°** nativos, incluyendo un tramo vertical. Esto es independiente de la Rotación de la cuadrícula, que dobla una secuencia de copias.

En los controles Relativos al edificio, Y sigue la trayectoria de la pared rotada. En los controles Relativos al jugador, la entrada vertical sigue la dirección soportada más vertical: para una trayectoria de pared vertical, **X+Z + rueda** hace crecer la trayectoria verticalmente mientras que **Z + rueda** la hace crecer lateralmente. El Panel conserva sus columnas X/Y/Z; usa las flechas para ver esos ejes. Los conectores de pared de cinta transportadora conservan sus restricciones de orientación estándar y usan cintas elevadoras para el transporte vertical.

![Las copias del Soporte de pared para hipertubo conservan el ángulo seleccionado, con una vista previa del recorrido de conexión.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/hypertube-wall-rotation.png)

Las copias del Soporte de pared para hipertubo conservan el ángulo seleccionado, con una vista previa del recorrido de conexión.

## Auto-conexión de electricidad

Usa la Auto-conexión de electricidad al escalar:

- Postes de electricidad.
- Tomas de corriente de pared de un solo lado y de doble lado, Mk.1-Mk.3.
- Filas de máquinas alimentadas.

Smart! puede conectar postes a postes cercanos y, dependiendo de la configuración y la capacidad, conectar máquinas a postes. El modo Auto une una cadena continua a través de cuadrículas de tomas horizontales y verticales. Las tomas de doble lado cuentan los espacios disponibles de cada cara por separado y pueden suministrar a edificios cercanos no conectados desde cualquiera de las caras. El alcance estándar del cable y las capacidades de los enchufes dependientes de desbloqueos aún se aplican.

## Si falta una conexión

Comprueba:

- La Auto-conexión está activada en el Panel de Smart.
- El nivel de cinta, tubería o electricidad está disponible.
- La distancia es razonable.
- Los conectores apuntan en direcciones compatibles.
- Los postes de electricidad aún tienen espacios de conexión libres.

Algunos diseños aún necesitan una conexión manual después. Eso es normal.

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
