## **Introducción**

El espectrógrafo únicamente captura luz de una pequeña región espacial de ancho **Wi** y largo **Li**  de algún objeto en particular (Figura 1). El tamaño de esta región depende de la distancia de trabajo **D** entre el lente del espectrógrafo y el objeto.

![alt text][wi-li]

[wi-li]: https://github.com/obayona/RIP/blob/master/documents/imgs/wi-li.png "Región espacial que se captura con el espectrógrafo"
Figura 1. Región espacial que se captura con el espectrógrafo

Si requerimos obtener información espectral a lo largo del eje W de un objeto debemos: 
1. Mover el objeto y mantener el espectrógrafo fijo
2. Mover el espectrógrafo y mantener el objeto fijo

A2M2 implementa el mecanismo 2 (push-broom).

Al mover el espectrógrafo a lo largo del objeto habremos capturado **m** imágenes espectrales, cada una correspondiente a diferentes regiones espaciales del objeto (en teoría). Para obtener una imagen del objeto en una longitud de onda **k**, se extrae la k-ésima fila para cada una de las **m** imágenes espectrales y se forma una nueva imagen.

Se puede escanear de dos maneras, **continua** y por **pasos**. En modo **continuo**, el slider se mueve a velocidad constante mientras la cámara toma fotos. En este modo, se necesita responder varias preguntas: ¿Cuál debe ser la velocidad del desplazamiento durante la captura? ¿Cuál debe ser la tasa de captura de frames (FPS) de la cámara de tal forma que no se mezcle información espacial? Es decir, si el espectrógrafo se mueve muy rápido, el número de imágenes capturadas registran menor información espacial. Por otro lado, si el espectrógrafo se mueve muy lento, se podría capturar la misma región espacial en varias imágenes.

En modo por **pasos**, el slider se desplaza una pequeña distancia, espera a que la cámara capture una imagen, entonces el slider se desplaza otra vez, hasta completar la distancia total. En este modo, la velocidad del slider y el FPS son irrelevantes, lo único que se intenta es que los desplazamientos sean los correctos, que la velocidad y FPS sean altos para que el tiempo total de escaneo no sea muy largo. 

## **Cálculo de parámetros espaciales**

Considerando los parámetros ópticos del espectrógrafo SPG V10 [Más información](#). Calculamos la región espacial **WixLi**:

*f* = (*Ws* * *D*) / *Wi*   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      Ec(1)

*Wi* = (*Ws* * *D*) / *f*    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     Ec(2)

*Li* = (*Ls* * *D*) / *f*    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     Ec(3)

Donde: 
+ *f*: distancia focal
+ *Ws*: ancho de la ranura de SPG
+ *Ls*: alto de la ranura de SPG
+ *Wi*: ancho del objeto
+ *Li*: alto del objeto
+ *D*: distancia de trabajo

Estas ecuaciones se obtuvieron de un [manual](https://github.com/obayona/RIP/blob/master/documents/lens/Xenoplan_1.4-23.pdf) acerca de lentes.

Del [Manual del lente del espectrógrafo](https://github.com/obayona/RIP/blob/master/documents/lens/5-LENSES-sm.pdf) se obtuvo la distancia focal. Del [Manual del espectrógrafo](https://github.com/obayona/RIP/blob/master/documents/spectrograph/ImSpector_Imaging_Spectrograph_User_Manual.pdf) se obtuvo el ancho y el largo del slit (ranura). La distancia de trabajo depende del experimento, considerando que mientras mayor distancia hay menor resolución pero el área es más grande. En este caso se usará 20 cm. 

+ *Ws* = 0.05 mm
+ *Ls* = 9.8 mm
+ *f* = 22.5 mm
+ *D* = 200 mm

Entonces, por la ecuación 2 y 3 tenemos:

+ *Wi* = (0.05*200)/22.5 = 0.4 mm
+ *Li* = (9.8*200)/22.5 = 87.1 mm

Esto quiere decir que la región de la hoja de donde se recolecta la luz es de 0.4 mm de ancho y 87.1 mm de largo.	
El slider se moverá a largo de la hoja mientras la cámara captura imágenes constantemente. La distancia que recorrerá el slider (eje **W**) depende del experimento, para escanear una hoja, en promedio se necesita 180 mm. 

## **Resolución espacial**

Dados los parámetros calculados anteriormente, la resolución espacial por pixel se la calcula de la siguiente forma:

*Rx* = *Li* / anchoImagen = 87.1/1392 = 0.0625 mm

Este valor indica que el ancho de un pixel en la imagen formada corresponde a una sección espacial de 0.0625 mm. Por otro lado, el alto de un pixel en la imagen depende del número de frames que capture la cámara mientras el slider se desplaza una distancia **L**.

*Ry* = *L* / numeroImagenes

Con el fin de obtener un píxel cuadrado:

*Rx* = *Ry*

Calculamos el número de frames requeridos considerando el largo de la hoja de 180 mm (*L*).

numeroImagenes = *L* / *Wi* = 180 / 0.4 =  450

Entonces:

*Ry* = *Wi* = 0.4 mm 

Por lo tanto, de forma ideal cada frame debe ser capturado cada 0.4 mm lo cual es mayor que el *Ws* = 0.05 mm. Lo que significa que la información entre frame no se mezcla. Si se avanza una distancia menor que *Ws*, se mezclará información.  

## **Obtención pixel cuadrado**

Con la configuración actual, el pixel de la imagen final tiene una resolución de (0.0625 x 0.4) por lo que la imagen lucirá distorsionada. Cada imagen del cubo HS será de 1392 x 450, es mucho mas ancha que alta. Para obtener una imagen cuadrada se puede manipular un parámetro de la cámara llamado binning.  


En el caso de que se Para calcular la velocidad a la cual el slider debe moverse en esta sesión de captura se toma en cuenta los siguientes parámetros:







