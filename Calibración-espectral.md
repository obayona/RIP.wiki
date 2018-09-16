Para calibrar el espectro, se necesita establecer la relación entre el eje espectral de la imagen del cubo HS (filas) y las longitudes de onda medidas. Para lograrlo, imágenes de fuentes de luz con picos en longitudes de onda conocidas fueron adquiridas. 

En el experimento se usaron las siguientes fuentes de luz: Mercury (Hg), Argon (Ar), Helio (He), Hidrógeno (H).

Para capturar la imagen, el espectrógrafo fue iluminado directamente por cada una de las fuentes de luz, utilizando un difusor. Con el fin de obtener el mayor número de líneas espectrales, tal cómo se muestra en Figura 1 (a). En base a los pixeles del centro del eje espacial de la imagen, se obtiene el perfil espectral de la fuente de luz, Figura 2 (b).

Las posiciones de los picos del perfil espectral fueron encontradas usando un algoritmo de detección de máximos locales. Dado que la posición de cada pico es conocida se puede interpolar una curva para expresar la longitud de onda en función de una posición dentro del eje espectral. Un polinomio de segundo orden fue usado para expresar esta relación. La Figura 1 resume el procedimiento previamente descrito.

De la ecuación 1 se puede conocer que el rango espectral que cubre el sistema es: 386.82 nm a 1018.82 nm con una resolución de 4.9 nm.

λ(row) = 0.000022∗row^2 + 0.586019∗row + 386,829 (nm) (1) 

Donde, row representa una posición el eje espectral.