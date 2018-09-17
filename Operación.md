Para operar la cámara, se puede utilizar el software **ThorCam** o un software propio escrito usando el API de ThorLabs. En esta página se describe brevemente cómo usar **ThorCam**, por lo que se asume que éste y el **driver** de la tarjeta ya están correctamente instalados.

Lo primero que se debe realizar para operar a cámara es conectarla.
* Conecte la cámara a una fuente de poder, usando el cable de alimentación, el cuál es mostrado en la Figura 1.
* Conecte la cámara al computador, usando el cable de datos, el cuál es un cable de red GigaE. 
 
![alt text][thor_cable]

[thor_cable]: https://github.com/obayona/RIP/blob/master/documents/imgs/thor_cable.png "Figura 1. Cable de alimentación de la cámara Thor"
Figura 1. Cable de alimentación de la cámara Thor

Ahora se debe encender la cámara mediante el switch del cable de alimentación. Una vez encendida la cámara, un led localizado en el conector del cable de datos de la cámara empieza a parpadear.

Ahora, se debe abrir **ThorCam**. Lo primero que se mostrará es una ventana, con un menú que muestra todas las cámara que el software encontró. En la Figura 2, se muestra que el software detectó 2 cámaras. En nuestro caso, solo aparecerá una, entonces se debe escoger esa cámara.

![alt text][thorCam1]

[thorCam1]: https://github.com/obayona/RIP/blob/master/documents/imgs/thorCam1.png "Figura 2. ThorCam: cámaras detectadas"
Figura 2. ThorCam: cámaras detectadas

Una vez seleccionada la cámara, se mostrará la ventana de la Figura 3. En la parte superior y lateral izquierda hay dos menús con optiones. En el [manual del ThorCam](https://github.com/obayona/RIP/blob/master/documents/cameraThor/1500M-GE-SoftwareManual.pdf) se detalla cada botón, en esta guía se cubren las opciones más importantes. La parte central de la pantalla muestra la señal de video de la cámara. 

![alt text][thorCam2]

[thorCam2]: https://github.com/obayona/RIP/blob/master/documents/imgs/thorCam2.png "Figura 3. ThorCam: ventana principal"
Figura 3. ThorCam: ventana principal

## **Funciones más importantes**

### **Visualizar señal de la cámara**
 
Para visualizar la señal de video de la cámara, click en el botón **Start/Stop Capture** (El primer botón del menú superior, el triángulo). Una vez realizado esto, se puede observar en vivo lo que la cámara está capturando. Por supuesto, la cámara debe tener montada un lente, de lo contrario no se enfocará nada. Más adelante se explica cómo montar el espectrógrafo en la cámara.   

Para detener el video, click en el botón **Start/Stop Capture**. Cuándo el video está detenido se puede:
* Guardar la imagen con el botón **Save** (El disquete).
* Configurar la cámara. Para esto, click en el botón **Camera Settings** (Los engranajes)

### **Configuración de la cámara**

Para modificar los parámetros de la cámara, click en **Camera Settings**. Se abrirá una ventana (Figura 4) que permite modificar los parámetros.

![alt text][thorCam3]

[thorCam3]: https://github.com/obayona/RIP/blob/master/documents/imgs/thorCam3.png "Figura 4. ThorCam: configuración"
Figura 4. ThorCam: configuración

La siguiente tabla explica los parámetros más importantes:

| Parámetro | Descripción |
|-----------|-------------|
| Exposure  | Es el tiempo de exposición en milisegundos. La cámara recibirá luz durante ese tiempo|
| Region of Interest| Es una región de la imagen, sólo se verá esa región en lugar de toda la imagen. Se la define con los parámetros: Origin-X, Origin-Y, Width, Height|
| Gain  | La ganancia relativa aplicada a la señal analógica del sensor de imagen. Unidades: 0.036 dB/step|
| Binning | Está definido por BinX y BinY. Es el número de filas o columnas que se agrupan para formar un pixel|

## **Análisis de la imagen**

El botón **Vertical Line Profile** permite colocar una línea vertical sobre la imagen, esto permite ver en otra ventana el perfil de esa columna. Además esa línea puede ser usada cómo guía cuando se desee alinear la escena. De forma similar el botón **Horizontal Line Profile** permite colocar una línea horizontal, para ver el perfil de esa fila. La Figura 5 muestra el perfil horizontal de un patrón de líneas verticales, por lo tanto el perfil luce como una señal cuadrada.

![alt text][thorCam4]

[thorCam4]: https://github.com/obayona/RIP/blob/master/documents/imgs/thorCam4.png "Figura 5. ThorCam: perfil horizontal de patrón de líneas verticales"
Figura 5. ThorCam: perfil horizontal de patrón de líneas verticales

**ThorCam** tiene más herramientas de análisis como histogramas, herramientas para medir distancias en la imagen, etc. Consulte el [manual de ThorCam].(https://github.com/obayona/RIP/blob/master/documents/cameraThor/1500M-GE-SoftwareManual.pdf)

[Siguiente>](https://github.com/obayona/RIP/wiki/Programaci%C3%B3n)