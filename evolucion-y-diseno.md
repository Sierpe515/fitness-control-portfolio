# Evolución y diseño de Fitness Control

La primera versión nació de una rutina de seis días que llevaba al gimnasio. En la primera semana de septiembre de 2026 ya podía registrar una sesión y pedirle una valoración al coach. El reto apareció al repetir el entrenamiento. Quería encontrar el peso de la última vez, cambiar el orden si un banco estaba ocupado y entender una serie corta dentro del ejercicio que estaba haciendo.

## Septiembre · De apuntar series a consultar el historial

**3 de septiembre.** Cada columna representaba una ronda y cada fila, un dato. Los cuatro pesos quedaban en la fila superior y las cuatro cifras de repeticiones, justo debajo. En esta captura está abierta la respuesta del coach. El formulario del fondo aparece atenuado y se distingue el cuadro blanco que se usaba entonces para el mensaje.

[<img src="capturas/2026-09-03-rondas-en-columnas.png" width="395" alt="Formulario de septiembre con R1, R2, R3 y R4 en columnas. Sobre él se abre el cuadro blanco «Respuesta del coach».">](capturas/2026-09-03-rondas-en-columnas.png)

**14 de septiembre.** El catálogo ya se recorría con un selector de grupos musculares. Al tocar un grupo aparecían sus subdivisiones. Desde la ficha podía abrir la evolución del press y consultar peso y repeticiones sin salir de la sesión. La indicación que aún se lee detrás del gráfico recuerda cómo se registraba la sesión entonces. Se mostraban todos los ejercicios y se dejaban vacíos los que no se habían hecho. Hoy se eligen al crear la sesión.

[<img src="capturas/2026-09-14-evolucion-en-sesion.png" width="370" alt="Selector de pecho y de sus subdivisiones. Encima de la sesión se abre la ventana del press banca con la leyenda Peso y Reps.">](capturas/2026-09-14-evolucion-en-sesion.png)

Ese mismo mes incorporé el rack para guardar rutinas. El 21 de septiembre cambié la orientación del formulario. Cada ronda pasó a ocupar una fila, con su peso, repeticiones y cuenta atrás juntos. En octubre añadí dos controles. El asa permite arrastrar el ejercicio cuando un banco está ocupado y la casilla de cada ronda permite marcarla al terminar.

## Noviembre · Dar espacio a lo que ocurre dentro de una serie

**25 de noviembre.** Al distinguir el press con barra del press con mancuernas apareció un problema de espacio. Cada combinación de material, ejecución y unidad ocupaba un botón entero. En el móvil ya hacían falta cuatro botones antes de llegar al gráfico. La imagen de la izquierda conserva esa prueba. A la derecha está la solución que llegó a la app, donde el mismo selector sirve para elegir el equipo, el número de mancuernas y la ejecución.

| Selector del 25 de noviembre | Selector posterior con datos ficticios |
| --- | --- |
| [<img src="capturas/2026-11-25-selector-de-variantes.png" width="285" alt="Cuatro opciones apiladas para press banca. Cada una repite el material, la ejecución y la unidad del peso.">](capturas/2026-11-25-selector-de-variantes.png) | [<img src="capturas/press-mancuerna.png" width="285" alt="Selector posterior con una fila por elección y la gráfica de la mancuerna unilateral debajo.">](capturas/press-mancuerna.png) |

**30 de noviembre.** Una serie de *rest-pause* tampoco cabía bien en una fila convencional. En la prueba ya se podían añadir R1.1 y R1.2 con el botón «+» de R1. La línea vertical las agrupaba bajo la ronda de la que heredaban el peso. Al probarla vimos que «Pausa previa» obligaba a mirar la fila siguiente para saber cuánto descansar. En la versión posterior, el descanso y su contador quedaron en la fila que acabas de completar.

[<img src="capturas/2026-11-30-miniseries.png" width="385" alt="Prueba de rest-pause con un signo más después del check de R1 y las miniseries R1.1 y R1.2 bajo una línea vertical.">](capturas/2026-11-30-miniseries.png)

En diciembre, la gráfica de evolución también permitía activar «Ver subrondas» y seguir la misma descarga o miniserie a lo largo de varias sesiones. La decisión de conservar R1.1 por separado acabó sirviendo tanto al usuario que la anota como al que vuelve semanas después para ver si ha progresado.

## Diseño · Identidad y lectura en el gimnasio

**El título y las cifras tienen trabajos distintos.** El 3 de noviembre comparé tres tamaños del nombre *Fitness Control* dentro de la propia portada. En la versión actual el título usa una tipografía de píxeles. Reservé ese gesto para la identidad de la app. Las repeticiones, los kilos y los minutos conservan una letra sencilla que se lee de un vistazo.

[<img src="capturas/2026-11-03-pruebas-de-titulo.png" width="290" alt="Tres tamaños del título Fitness Control, identificados como A, B y C y probados sobre el mismo fondo oscuro.">](capturas/2026-11-03-pruebas-de-titulo.png)

**El color guía la acción.** En las capturas, el rojo señala el grupo muscular seleccionado, la variante activa o el botón para añadir una miniserie. El fondo oscuro y las tarjetas grises dan continuidad a las pantallas. El color de acento se puede personalizar y la selección sigue teniendo otras señales visibles, como el borde, el relleno o la marca de completado. En la gráfica, la leyenda identifica qué representa cada línea.

**La identidad también se mueve.** El icono combina una calavera con el asa de una pesa rusa. En la animación de entrada, la pesa golpea el cristal, cae y se asienta antes de que baje el rótulo «Fitness Control». Durante el entrenamiento, los elementos más visibles pasan a ser el contador, el peso y la marca de ronda completada.

[<img src="capturas/arranque-fitness-control.gif" width="216" height="360" alt="La pesa con forma de calavera golpea el cristal, cae, se balancea y se detiene mientras se enciende el rótulo Fitness Control.">](capturas/arranque-fitness-control.gif)

Los cinco recortes de archivo conservan los píxeles de las capturas tomadas durante el desarrollo. Las fechas bajo las que se presentan corresponden a las imágenes. La gráfica de la interfaz posterior es una demostración con datos ficticios.

[Volver a la presentación de Fitness Control](README.md)
