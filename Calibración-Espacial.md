El espectrógrafo únicamente captura luz de una pequeña región espacial de ancho **Wi** y largo **Li**  de algún objeto en particular (Figura 1). El tamaño de esta región depende de la distancia de trabajo **D** entre el lente del espectrógrafo y el objeto.

![alt text][wi-li]

[wi-li]: https://github.com/obayona/RIP/blob/master/documents/imgs/wi-li.png "Región espacial que se captura con el espectrógrafo"
Figura 1. Región espacial que se captura con el espectrógrafo

Si requerimos obtener información espectral a lo largo del eje W de un objeto debemos: 
1. Mover el objeto y mantener el espectrógrafo fijo
2. Mover el espectrógrafo y mantener el objeto fijo

A2M2 implementa el mecanismo 2 (push-broom).

Al mover el espectrógrafo a lo largo del objeto habremos capturado **m** imágenes espectrales, cada una correspondiente a diferentes regiones espaciales del objeto (en teoría). Para obtener una imagen del objeto en una longitud de onda **k**, se extrae la k-ésima fila para cada una de las **m** imágenes espectrales y se forma una nueva imagen.

Sin embargo este mecanismo (mover el espectrómetro) necesita responder varias preguntas: ¿Cuál debe ser la velocidad del desplazamiento durante la captura? ¿Cual debe ser la tasa de captura de frames de tal forma que no se mezcle información espacial?

Es decir, si el espectrómetro se mueve muy rápido, el número de imágenes capturadas registran menor información espacial. Por otro lado, si el espectrómetro se mueve muy lento, se podría capturar la misma región espacial en varias imágenes.




