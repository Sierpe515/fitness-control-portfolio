# Fitness Control

<img src="capturas/logo-fitness-control.png" width="96" height="96" align="right" alt="Logo de Fitness Control, una calavera roja con asa de pesa rusa.">

Fitness Control es una app Android que reúne el diario de entrenamiento, el creador de rutinas y un coach de IA que conoce tus sesiones anteriores. La diseñé para resolver preguntas que me surgían en el gimnasio. ¿He progresado en dominadas si hago las mismas repeticiones con menos asistencia? ¿Qué rutina encaja esta semana si vuelvo a entrenar después de un parón? Para responder hace falta conservar cómo se hizo cada ejercicio y qué se buscaba ese día.

**Proyecto personal de Fernando · Android · Versión estable 1.14.0 en uso con testers**

## Guardar y reutilizar rutinas

El **rack de rutinas** es tu biblioteca de entrenamientos. Puedes guardar, por ejemplo, un «Torso A» con sus ejercicios, variantes, rondas y orden. La próxima vez lo cargas en una nueva sesión y solo tienes que anotar lo que haces ese día. Si una máquina está ocupada, puedes cambiar el orden de los ejercicios sobre la marcha.

También puedes pedir una rutina al coach con una indicación como «Hoy tengo media hora y dos mancuernas». La propuesta parte de tu historial y se abre en el mismo creador que utilizas para tus propias rutinas. Puedes pedirle un cambio, ajustarla a mano o dejarla como borrador hasta que quieras guardarla en el rack.

## Gráficas de evolución por ejercicio

¿Estás ganando fuerza en press banca? Desde la ficha del ejercicio puedes abrir su evolución y elegir el equipo y la ejecución que quieres comparar. En fuerza se ven los kilos y las repeticiones. En cardio se ven la duración y, si la has registrado, la distancia. En un *drop set* puedes activar **Ver subrondas** y observar, por ejemplo, cómo ha evolucionado la segunda descarga durante varias sesiones.

Las dos capturas parten de las mismas cuatro sesiones ficticias. Al cambiar de barra a mancuerna en el selector, cambian la gráfica de peso y repeticiones y la unidad que acompaña al último registro.

| Press banca con barra | Press banca con una mancuerna |
| --- | --- |
| [<img src="capturas/press-barra.png" width="300" alt="Evolución del press con barra bilateral. Último registro de 40 kg totales y 8 repeticiones.">](capturas/press-barra.png) | [<img src="capturas/press-mancuerna.png" width="300" alt="Evolución del press con una mancuerna en unilateral. Último registro de 14 kg por mancuerna y 10 repeticiones.">](capturas/press-mancuerna.png) |

## Consejo del coach

«Estoy intentando ganar masa muscular y solo puedo entrenar tres días. ¿Qué cambiarías de mi rutina?» En **Consejo del coach** puedes plantear esa pregunta directamente. El coach consulta tus sesiones recientes y tiene en cuenta lo que ya entrenas para sugerir un ajuste. Si su propuesta incluye un ejercicio que no puedes hacer, puedes decírselo en el mismo hilo. Cada consulta admite dos seguimientos y queda guardada con sus respuestas para volver a ella.

El acompañamiento también llega sin abrir una conversación. Puedes recibir un comentario breve mientras entrenas, una valoración al enviar la sesión y un informe semanal que relaciona varias sesiones con tu objetivo. En Ajustes eliges cómo quieres que te hable el coach, desde el tono científico hasta el humor del *colega canallita*.

## Durante y después del entrenamiento

- **Registro de fuerza y cardio.** Elige entre 86 ejercicios y 13 tipos de sesión. Puedes encadenar varios ejercicios en una superserie, prolongar una ronda con *rest-pause* o registrar el peso de cada descarga. Las pulsaciones al acabar son opcionales y acompañan al esfuerzo percibido.
- **Autocompletado y descansos.** Recupera las cifras de la variante que vas a entrenar o copia tu primera ronda. El doble pulso te avisa al acabar el descanso incluso con la pantalla bloqueada. Puedes elegir el tono o quedarte solo con la vibración.
- **Historial y constancia.** Abre una sesión por fecha para revisar o corregir una ronda. Desde Inicio puedes comparar los días que has entrenado con tu objetivo semanal y ver la actividad de todo el año.

[Explorar todas las funcionalidades, con ejemplos de uso](funcionalidades.md)

## Evolución y diseño

En septiembre de 2026, cuatro columnas bastaban para anotar cuatro rondas. En noviembre, el botón «+» de una ronda ya permitía desplegar las miniseries de un *rest-pause*. Estos dos recortes muestran cómo cambió la ficha a medida que la probábamos en el gimnasio.

| 3 de septiembre · Una columna por ronda | 30 de noviembre · Miniseries dentro de R1 |
| --- | --- |
| [<img src="capturas/2026-09-03-rondas-en-columnas.png" width="265" alt="Primer formulario de peso y repeticiones, atenuado por el aviso del coach.">](capturas/2026-09-03-rondas-en-columnas.png) | [<img src="capturas/2026-11-30-miniseries.png" width="265" alt="Ficha de rest-pause con R1.1 y R1.2 agrupadas bajo R1.">](capturas/2026-11-30-miniseries.png) |

El archivo de diseño también recoge las pruebas del título, los iconos musculares y las dos versiones del selector de press banca. [Recorrer la evolución de la app y sus decisiones de diseño](evolucion-y-diseno.md)

## Cómo la he desarrollado

La primera versión nació de mi propia planificación de entrenamiento. Definí el catálogo, las variantes y qué información merece la pena introducir entre series. Trabajé primero con **Claude** y continué con **Codex de OpenAI** como asistentes de programación. Yo marco las prioridades, decido cómo debe comportarse la app y contrasto los cambios en el gimnasio y con testers.

Un tester me contó que, tras una pausa de 15 segundos, había conseguido pocas repeticiones y el coach le había sugerido descansar más. La pausa corta era deliberada porque estaba haciendo *rest-pause*. Incorporé el protocolo a la ficha del ejercicio para que se pudiera registrar la miniserie tal y como se entrena y el coach pudiera interpretarla en su contexto.

### Tecnologías y para qué se usan

| Parte del proyecto | Herramientas y trabajo realizado |
| --- | --- |
| Aplicación móvil | **TypeScript, React, React Native y Expo** para las pantallas, formularios, selectores y navegación. Las gráficas permiten explorar la progresión desde la propia ficha del ejercicio. |
| Integración con Android | **Kotlin** para controlar los avisos locales de descanso, la vibración y el sonido tanto con la app a la vista como con la pantalla bloqueada. |
| Coach y automatización | **n8n y JavaScript** para coordinar consultas, rutinas e informes. **Claude Sonnet**, de Anthropic, redacta el consejo que lee el usuario a partir de sus entrenamientos. |
| Notificaciones remotas | **Firebase Cloud Messaging**, de Google, hace llegar al dispositivo el aviso cuando está disponible el informe semanal. |
| Desarrollo y depuración | **Metro** sirve los cambios de la interfaz a Fitness Control Dev. Con el **SDK de Android y ADB** conecto el Xiaomi por USB y compruebo cómo responde el móvil al tocar un control, abrir el teclado o bloquear la pantalla. |
| Versiones y distribución | **Git** para el historial de desarrollo y **Gradle** para compilar el APK de Android. Los testers reciben las versiones estables mediante **Google Drive** con acceso restringido. |

Mantengo una edición **Dev** junto a la estable en el mismo móvil. Antes de cambiar el guardado de entrenamientos, pruebo en un clon del backend con sesiones ficticias. Una de esas pruebas consistió en editar una miniserie, guardar y volver a abrir el historial para verificar que seguían ahí las demás rondas. Para el aviso de descanso, la prueba decisiva fue sentir los dos pulsos en el Xiaomi con la pantalla bloqueada.

## Tres decisiones de desarrollo

| Caso | Qué se resolvió |
| --- | --- |
| [Un historial que distingue variantes](casos/historial-por-variante.md) | Consultar la progresión y autocompletar una serie con pesos que se puedan comparar. |
| [Un descanso que avisa una sola vez](casos/avisos-de-descanso.md) | Percibir el fin del descanso mientras se entrena y mantener una sola notificación al bloquear el móvil. |
| [Un coach con voz propia](casos/voz-del-coach.md) | Convertir un resumen de cifras en una observación con personalidad y un consejo que se pueda llevar al gimnasio. |

Las pantallas de evolución, descanso y consejo de los casos de desarrollo son demostraciones con datos ficticios. El recorrido de diseño usa recortes fechados de las pantallas originales.
