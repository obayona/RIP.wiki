El cubo HS, tiene dimensión (x, y, λ). Donde *x* y *y* son el ancho y alto de la imagen, son ejes espaciales (en milímetros), y λ es un eje espectral.

Entonces cada pixel del cubo, tiene un espectro en el eje λ. Un espectro se puede interpretar como una función reflectancia(longitud de onda). Los valores de reflectancia, son los valores de los pixeles, pero los valores de longitud de onda (en nanómetros) no son conocidos. Se necesita calibrar el espectro. 

Para calibrar el espectro, se necesita establecer la relación entre el eje espectral de la imagen del cubo HS y las longitudes de onda medidas. Para lograrlo, imágenes de fuentes de luz con picos en longitudes de onda conocidas fueron adquiridas. En el experimento se usaron las siguientes fuentes de luz: Mercury (Hg), Argon (Ar), Helio (He), Hidrógeno (H).

Para capturar las imágenes, el espectrógrafo fue iluminado directamente por cada una de las fuentes de luz, utilizando un difusor. Un difusor es una superficie que se coloca sobre la fuente de luz y sirve para que la luz sea más difusa y no tan puntual, un difusor puede ser una hoja de papel. 

En la Figura 1 (a) se muestra una imagen (x,λ), donde se muestran los picos conocidos de las fuentes de luz. Con el fin de obtener el mayor número de líneas espectrales, se tomaron los valores de los pixeles de la columna central del eje espacial de la imagen, entonces, se obtiene el perfil espectral de la fuente de luz, Figura 1 (b).

Las posiciones de los picos del perfil espectral fueron encontradas usando un algoritmo de detección de máximos locales. Dado que la posición de cada pico es conocida se puede interpolar una curva para expresar la longitud de onda en función de una posición dentro del eje espectral λ(*row*). Un polinomio de segundo orden fue usado para expresar esta relación. La Figura 1 resume el procedimiento previamente descrito.

![alt text][calibEspectral]

[calibEspectral]: https://github.com/obayona/RIP/blob/master/documents/imgs/calibEspectral.png "Figura 1. Calibración espectral"
Figura 1. a) Imagen Hiperespectral de las fuentes de luz de Hg y Ar. b) Respuesta espectral de Hg y Ar obtenida de la columna del centro de a) c) Curva eje espectral vs longitud de onda, Ec. 1

La interpolación da como resultado el polinomio de la ecuación 1. Con esta ecuación se puede conocer que el rango espectral que cubre el sistema es: 386.82 nm a 1018.82 nm, ya que *row* esta en el rango de 0 a 1040.

λ(*row*) = 0.000022∗row^2 + 0.586019∗row + 386,829 (nm) &nbsp;&nbsp;&nbsp;&nbsp; Ec(1) 

Donde, *row* representa una posición el eje espectral.

Con esta ecuación se puede obtener la longitud de onda de cada imagen del cubo HS.

---

Este procedimiento está sugerido en el [manual del espectrógrafo](https://github.com/obayona/RIP/blob/master/documents/spectrograph/ImSpector_Imaging_Spectrograph_User_Manual.pdf)

Las imágenes de la luces se encuentran en [imágenes luces](https://github.com/obayona/RIP/tree/master/data/imgsCalibracion)

Las luces nos fueron prestadas por el ICF

Los picos conocidos de las luces fueron encontrados en internet

[Siguiente>](https://github.com/obayona/RIP/wiki/C%C3%A1mara-Thor)
