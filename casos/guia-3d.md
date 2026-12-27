# De la ficha del ejercicio al visor 3D

[Fitness Control](../README.md) · Desarrollo móvil y animación · Python, WebGL 2, Kotlin y React Native

Alguien que acaba de elegir **press inclinado con mancuernas a 45°** ya ha contestado a tres preguntas. ¿Qué ejercicio va a hacer? ¿Con qué material? ¿Con qué inclinación? Quería que al abrir la guía viera precisamente ese movimiento, sin tener que buscarlo otra vez.

## Una ficha puede contener varios movimientos

Para el press inclinado preparé cuatro combinaciones. El banco puede estar a 30° o a 45° y el ejercicio puede hacerse con barra o con mancuernas. En un cruce de poleas, en cambio, lo que distingue las demostraciones es la altura. La selección de la guía tiene que interpretar qué significa cada opción en ese ejercicio.

La app abre la demostración que corresponde a la variante registrada. El usuario puede comparar otras ejecuciones y pasar de la animación a las instrucciones conservando la selección. Consultar una alternativa no cambia lo que ha anotado en su serie.

## Lo que revela una segunda cámara

[<img src="../capturas/remo-con-barra.webp" width="100%" alt="Las vistas frontal, lateral y posterior permiten seguir el agarre de la barra y el movimiento de los hombros durante el remo.">](../capturas/remo-con-barra.webp)

**Remo con barra.** En la vista lateral se aprecia si el tronco acompaña demasiado a la barra. Desde atrás se distingue el movimiento de las escápulas. Para esta animación trabajé por separado la estabilidad de la pelvis y el tronco, el agarre de las manos y el desplazamiento de los hombros.

[<img src="../capturas/curl-en-polea.webp" width="680" alt="Dos cámaras siguen a la vez el movimiento del brazo mientras el cable permanece unido a la empuñadura.">](../capturas/curl-en-polea.webp)

**Curl bayesian.** Al extender el brazo, un pequeño desplazamiento del codo cambia el recorrido de la mano. Usé una referencia fija para orientar el brazo y conservar el arco del antebrazo hasta el final de la repetición. Ver perfil y tres cuartos a la vez facilita detectar esa desviación.

## Cómo revisé 196 animaciones

Preparé una galería de revisión para cada modelo. Podía filtrar por grupo muscular, abrir una variante, reproducir varias tomas visibles y guardar observaciones sobre cada una. Así pude revisar juntas las **23 tomas con apoyo sentado de 19 ejercicios** aunque pertenecieran a grupos musculares distintos.

El banco resultó ser una buena prueba de integración. Desde una cámara frontal es difícil apreciar si el personaje está en contacto con el asiento. Incorporé una comprobación de la altura de la pelvis respecto al asiento y ajusté el acolchado al contacto con cada modelo.

| Etapa | Decisión técnica |
| --- | --- |
| Preparación con Python | Procesar las geometrías de los modelos y del material, preparar los movimientos y comprobar los apoyos. |
| Revisión visual | Anotar y validar cada combinación de movimiento y modelo por separado. Una corrección en una toma conserva las revisiones de las demás. |
| Reproducción con WebGL 2 | Cargar en el dispositivo el modelo y el movimiento elegidos. El usuario puede pausar la repetición, recorrerla, girar la cámara y ampliar una zona. |
| Integración con Android | Conectar el visor a React Native mediante un módulo en Kotlin. La ficha conserva el registro deportivo y el visor recibe la selección necesaria para mostrar la escena. |

El catálogo final reúne **98 movimientos y variantes para cada uno de los dos modelos**, distribuidos en 82 fichas con animación. Las imágenes de esta página son vistas simultáneas de revisión. En el teléfono, el usuario controla la cámara.

[Volver al proyecto](../README.md) · [Cómo se conserva el historial por variante](historial-por-variante.md)
