# Fitness Control

<img src="capturas/logo-fitness-control.png" align="right" width="88" alt="Fitness Control, una pesa rusa con forma de calavera.">

**App Android de entrenamiento con guías 3D, coach de IA y un RPG que se juega en el gimnasio.**

Proyecto personal de **Fernando** · Diseño de producto, desarrollo móvil y dirección de arte · **Versión estable 2.0.1**

[Guías 3D](#el-movimiento-en-3d) · [Modo RPG](#un-rpg-que-se-juega-entre-series) · [Coach e historial](#qué-significa-progresar) · [Ingeniería](#cómo-la-construí) · [Casos de desarrollo](#casos-de-desarrollo)

[<img src="capturas/remo-con-barra.webp" width="100%" alt="Animación personalizada del remo con barra. Tres vistas simultáneas muestran el agarre, el recorrido de la barra y el movimiento de la espalda.">](capturas/remo-con-barra.webp)

*Remo con barra desde tres ángulos. En la app puedes girar el modelo y ampliar el detalle mientras se mueve.*

Empecé Fitness Control para responder a una duda que tenía al entrenar. Si hago las mismas dominadas que la semana pasada, pero necesito menos ayuda, ¿cómo veo ese progreso en una gráfica? La respuesta cambió la forma de diseñar toda la app. **Cada serie conserva el contexto en el que se hizo.** Ese mismo registro permite comparar sesiones, pedir consejo al coach y resolver un desafío dentro del juego.

| Entrenamiento | Animación 3D | Personajes | Modo RPG |
| --- | --- | --- | --- |
| **86 fichas** y 13 tipos de sesión | **196 animaciones** sobre dos modelos | **24 coaches** con ocho reacciones animadas por personaje | **243 jefes** y 90 medallas |

## Un RPG que se juega entre series

En la versión 2.0.1, una sesión de fuerza también puede convertirse en una partida. El modo RPG es opcional. Al activarlo eliges uno de **ocho guías** que te da la bienvenida a la fortaleza. Un recorrido interactivo de 18 pasos en cinco capítulos enseña las reglas desde las propias pantallas de entrenamiento.

**Til te reta a completar seis repeticiones de press inclinado en una sola serie.** ¿Y si la barra está ocupada? Puedes elegir mancuernas y revisar el objetivo por mano antes de aceptar. Si tampoco tienes ese material, el juego te ofrece un ejercicio sustituto cuando existe una alternativa válida.

| 1 · El desafío de Til | 2 · La victoria | 3 · El bestiario |
| :---: | :---: | :---: |
| [<img src="capturas/rpg-desafio.png" width="250" alt="Til propone seis repeticiones de press inclinado con barra y ofrece una variante con mancuernas.">](capturas/rpg-desafio.png) | [<img src="capturas/rpg-victoria.png" width="250" alt="El juego confirma las seis repeticiones en una sola ronda y concede la experiencia del desafío.">](capturas/rpg-victoria.png) | [<img src="capturas/rpg-bestiario.png" width="250" alt="El retrato de Til aparece en color entre las siluetas del bestiario de press inclinado.">](capturas/rpg-bestiario.png) |

*Secuencia del recorrido de demostración durante el desarrollo. Las tres pantallas corresponden al mismo encuentro.*

- **243 rivales con retrato propio.** El bestiario reúne 156 jefes normales, 52 de élite y 35 errantes. Puedes consultar a quién venciste y buscar una revancha en Cacería.
- **Una derrota también cuenta como entrenamiento.** Si completas dos series de tres, conservas la experiencia de entrenar. Para vencer a Til necesitas las seis repeticiones en una misma serie.
- **Progreso que puedes enseñar.** La vitrina reúne 90 medallas. Los logros secretos se revelan al conseguirlos y los títulos desbloqueados se pueden equipar en el perfil.

La parte más delicada fue permitir que una persona se equivoque al anotar. Autocompletar una ronda no concede experiencia. Al confirmarla, el juego puede actualizar el saldo. Si se corrige la ronda, las recompensas se revisan. Si se descarta la sesión, se deshacen los descubrimientos y se recuperan los intentos utilizados.

## El movimiento en 3D

Una ilustración de press inclinado explica poco si tienes delante dos mancuernas y un banco a 45°. Por eso conecté la variante que el usuario registra con la demostración que abre en la ficha. Puede pasar de **Ejercicio 3D** a **Técnica**, anotar la serie y consultar su evolución sin perder la variante elegida.

El catálogo cubre **82 ejercicios con 98 demostraciones por modelo**. Cada movimiento tiene una versión masculina y otra femenina. Las cuatro fichas restantes corresponden a carrera, bicicleta, natación y actividad deportiva. Las tres primeras incluyen guía técnica.

[<img src="capturas/curl-en-polea.webp" width="680" alt="Curl bayesian en polea visto de perfil y en tres cuartos. El codo mantiene su posición durante el recorrido del antebrazo.">](capturas/curl-en-polea.webp)

*Curl bayesian. Las dos vistas permiten revisar el codo y el recorrido del antebrazo en la misma repetición.*

[Cómo construí y validé el visor 3D con Python, WebGL 2 y React Native](casos/guia-3d.md)

## Qué significa progresar

Levantar menos kilos que la semana pasada puede significar que esta vez has entrenado sin ayuda. Por eso cada ejercicio de fuerza admite **«Con spoteo»**, incluso dentro de una superserie. El coach recibe ese contexto al comparar sesiones. En los registros anteriores a esta opción, la ayuda queda como dato desconocido.

Las gráficas siguen el mismo criterio. Estas dos vistas parten de cuatro sesiones ficticias. Al cambiar el material cambia la serie histórica y también la unidad de medida.

| Press banca con barra · kg totales | Press unilateral · kg por mancuerna |
| :---: | :---: |
| [<img src="capturas/press-barra.png" width="300" alt="Evolución del press con barra bilateral. Último registro de 40 kg totales y 8 repeticiones.">](capturas/press-barra.png) | [<img src="capturas/press-mancuerna.png" width="300" alt="Evolución del press con una mancuerna en unilateral. Último registro de 14 kg por mancuerna y 10 repeticiones.">](capturas/press-mancuerna.png) |

### Un coach que sabe cuándo intervenir

Un tester me contó que, tras una pausa de 15 segundos, había conseguido pocas repeticiones y el coach le había sugerido descansar más. La pausa era deliberada. Estaba haciendo *rest-pause*. Incorporé las miniseries a la ficha para que el coach pudiera interpretar el esfuerzo dentro del protocolo elegido.

- **Antes de entrenar**, puedes pedir «Hoy tengo media hora y dos mancuernas». La propuesta se abre en el editor de rutinas. Puedes ajustarla y guardarla en el rack.
- **Durante la sesión**, el coach puede comentar una serie a partir del historial. Si registras un entrenamiento de ayer o indicas manualmente que el de hoy ya terminó, la app silencia los avisos en directo y conserva la valoración final.
- **Al revisar la semana**, el informe relaciona el trabajo realizado con tu objetivo. Si no has registrado sesiones en los últimos siete días, la app omite el informe y su notificación.

[Explorar las funciones de entrenamiento, rutinas y seguimiento](funcionalidades.md)

## Cómo la construí

Dirijo el proyecto desde la primera planificación hasta las pruebas de la versión estable. Defino las reglas deportivas y del juego, diseño los flujos y la identidad visual, reviso movimientos y contrasto decisiones con testers en el gimnasio. He trabajado con Claude y Codex como asistentes de programación.

| Área | Trabajo técnico |
| --- | --- |
| **React Native · Expo · TypeScript** | Formularios de fuerza y cardio, guardado de borradores, gráficas por variante y navegación entre la ficha, la guía y el historial. |
| **Python · JavaScript · WebGL 2** | Preparación de modelos y movimientos, controles de calidad del catálogo y renderizado interactivo en el móvil. |
| **Motor RPG · TypeScript** | Integración de rondas y desafíos, corrección de recompensas, reintentos sin duplicados y cambios de semana. |
| **Kotlin · Android** | Integración del visor 3D y avisos de descanso con sonido y vibración, incluso con la pantalla bloqueada. |
| **n8n · Claude · Firebase Cloud Messaging** | Automatización de rutinas, consultas e informes con contexto deportivo y avisos cuando hay un informe disponible. |
| **Git · Gradle · Android SDK** | Versiones de desarrollo y estable en paralelo, pruebas en dispositivo físico y validación de la actualización firmada. |

### Cómo probé la 2.0.1

Una prueba de regresión empezó con el mismo press banca en tres sesiones ficticias. Al registrar la de ayer, el coach permaneció oculto. Lo mismo ocurrió con la de hoy al indicar manualmente que ya había terminado. Al conservar la hora de inicio y dejar el fin automático, el coach apareció. Esta diferencia protege a quien empieza a entrenar y anota la primera serie unos minutos después.

También probé correcciones del historial, reintentos, cambios de día y semana y respuestas tardías del coach. La **2.0.1 estable** se instaló sobre la 2.0.0 en un dispositivo Android físico. Verifiqué la firma, la integridad del APK y el arranque en frío.

## Casos de desarrollo

| Pregunta de diseño | Caso |
| --- | --- |
| ¿Cómo mostrar el movimiento correcto para cada variante? | [Del ejercicio al visor 3D](casos/guia-3d.md) |
| ¿Qué series se pueden comparar entre sí? | [Un historial que distingue variantes](casos/historial-por-variante.md) |
| ¿Cómo avisar al acabar el descanso sin duplicar la notificación? | [Un descanso que avisa una sola vez](casos/avisos-de-descanso.md) |
| ¿Cómo convertir los datos de una sesión en un consejo reconocible? | [Un coach con voz propia](casos/voz-del-coach.md) |

[Ver la evolución visual del proyecto, desde las primeras fichas hasta las miniseries](evolucion-y-diseno.md)

Este repositorio es el portfolio público de Fitness Control. El código de la aplicación, la infraestructura y los datos de entrenamiento se mantienen en privado.
