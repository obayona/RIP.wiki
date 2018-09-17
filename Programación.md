Para crear un programa personalizado para la cámara Thor se debe utilizar el SDK. Luego de la instalación del software y del driver, el SDK puede ser encontrado en la carpeta **\Program Files\Thorlabs Imaging\documentation**. Además se encontrarán programas de ejemplo que utilizan el SDK. El API completo se encuentra [aquí](https://github.com/obayona/RIP/blob/master/documents/cameraThor/TSI_Application_Programming_Interface_Guide.pdf).

A continuación se detalla como trabajar con el API.

### **Crear un proyecto**
Con Visual Studio, crear un proyecto de tipo "Aplicación de consola" con el lenguaje C++. Crear un archivo _main.cpp_ donde está ubicado el main(). Utilizando Visual Studio incluir los headers: _TsiSDK.h_, _TsiCamera.h_, _TsiImage.h_. Esto copiará los archivos en el mismo directorio donde se encuentra el archivo _main.cpp_ 

### **Incluir la librería**
Para incluir la librería se debe definir la directiva _TSI_ENABLE_LOADER_; incluir los headers;  y definir la directiva  _WIN32_LEAN_AND_MEAN_

```C++
#define TSI_ENABLE_LOADER
#include "TsiSDK.h"
#include "TsiCamera.h"
#include "TsiImage.h"
#define WIN32_LEAN_AND_MEAN
```

### **Inicializar el SDK**

Se debe cargar el DLL que es donde está definido el SDK. Esto se lo realiza con las siguientes líneas de código.

```C++
TsiSDK * tsi_sdk = get_tsi_sdk("tsi_sdk.dll");
tsi_sdk->Open();
```

### **Obtener el número de cámaras**

```C++
int num_cameras = tsi_sdk->GetNumberOfCameras();
if (num_cameras == 0)
	exit(1);
```

### **Obtener una cámara**

Se debe escoger una cámara y abrirla
```C++
TsiCamera * tsi_cam = tsi_sdk->GetCamera(0); //esta funcion recibe el indice de la camara, como solo hay una se usa 0
tsi_cam->Open();
```

### **Configurar la cámara**

Con el API se puede setear los parámetros de la cámara. Se muestra, como ejemplo la configuración del tiempo de exposición y el binning. 

```C++
// se le indica que el tiempo de exposición esté en milisegundos
tsi_cam->SetParameter(TSI_PARAM_EXPOSURE_UNIT, TSI_EXP_UNIT_MILLISECONDS);
// se setea 200 ms de tiempo de exposición
int exposure_time_ms = 200; 
tsi_cam->SetParameter(TSI_PARAM_EXPOSURE_TIME, (void *)&exposure_time_ms);

// para setear el binnig se necesita una estructura de datos donde 
// se define el roi y el bin
TSI_ROI_BIN roi_bin;
memset(&roi_bin, 0, sizeof(TSI_ROI_BIN));
int sensor_width, sensor_height;
tsi_cam->GetParameter(TSI_PARAM_HSIZE, sizeof(int), &sensor_width);
tsi_cam->GetParameter(TSI_PARAM_VSIZE, sizeof(int), &sensor_height);

roi_bin.XOrigin = 0;
roi_bin.YOrigin = 0;
roi_bin.XPixels = sensor_width;
roi_bin.YPixels = sensor_height;
roi_bin.XBin = 7; // se setea binX = 7
roi_bin.YBin = 2; // se setea binY = 2

tsi_cam->SetParameter(TSI_PARAM_ROI_BIN, (void *)&roi_bin)

```
### **Empezar la adquisición**

```C++
// este metodo inicializa la adquisición, pero no de forma bloqueante
tsi_cam->Start();
```
### **Capturar una imagen**

```C++
//este metodo retornará True cuando la siguiente imagen esté disponible en el buffer
tsi_cam->WaitForImage();
// Se obtiene un puntero a la siguiente imagen
TsiImage* ptr_imagen = tsi_cam->GetPendingImage();
// se copian los datos de la imagen en un buffer
int tamImage =  sensor_height*sensor_width*sizeof(unsigned short); // tamanio de la imagen
unsigned short * buffer = unsigned short*)malloc(tamImage);

int size_row = ptr_imagen->m_Width; // se otiene el tamanio de una fila de la imagen
memcpy(buffer, (ptr_imagen->m_PixelData).vptr, ptr_imagen->m_Height*size_row*sizeof(unsigned short));
/* - La funcion mencpy(buffer,src, size) copia los valores que caben dentro de size del arreglo src al arreglo buffer. 
   - buffer es el arreglo donde se copiarán los datos vptr es un void*, es decir un arreglo donde estan los valores. 
   - ptr_imagen->m_Height*size_row*sizeof(unsigned short), define el tamanio en bytes de la imagen (#filas x #columnas x bytes por pixel). La cámara es de 12 bits por pixel, pero debido a que en C++ no hay un tipo de dato de 12 bits se utilizar unsigned short que tiene 16 bits. El resto de bits contendrá ceros.
```

### **Guardado de la imagen**

Para guardar la imagen en el disco duro se puede utilizar la librería libTIFF, con la cuál se puede crear una imagen de formato TIIF, el cuál no tiene compresión como sí lo tienen los formatos PNG, JPG. Es preferible utilizar el formato TIFF para no perder datos. La siguiente función sirve para guardar una imagen utilizando libTIFF.

```C++
void saveImage(char*name, unsigned short* buffer, int m_Height, int m_Width){
	int size_row;
	uint16 bpp = 16; // bits por pixel
	uint16 spp = 1; // muestras por pixel, es 1 porque la imagen es monocromatica. Si fuera RGB, spp =3
	int imageOffset = 0;
	int row = 0;
	size_row = (m_Width)* spp;
        // se crea el archivo TIFF en modo escritura
	TIFF* out = TIFFOpen(name, "w");

	if (out != NULL){
                // se setean tags en la imagen
		TIFFSetField(out, TIFFTAG_IMAGEWIDTH, m_Width);
		TIFFSetField(out, TIFFTAG_IMAGELENGTH, m_Height);
		TIFFSetField(out, TIFFTAG_BITSPERSAMPLE, bpp);
		TIFFSetField(out, TIFFTAG_SAMPLESPERPIXEL, spp);
		TIFFSetField(out, TIFFTAG_PLANARCONFIG, PLANARCONFIG_CONTIG);
		TIFFSetField(out, TIFFTAG_ROWSPERSTRIP, TIFFDefaultStripSize(out, size_row));
		TIFFSetField(out, TIFFTAG_PHOTOMETRIC, PHOTOMETRIC_MINISBLACK);

                // se recorren las filas y se agregan al archivo
		for (row = 0; row <m_Height; row++){
			if (TIFFWriteScanline(out, buffer + imageOffset, row, 0) < 0)
				break;
			imageOffset = row* size_row;
		}
		TIFFClose(out);

	}
} 
```

Con el SDK se desarrolló un [software](#) para controlar la cámara Thor mediante sockets. Este programa es parte del software de control de **A2M2**.

[Siguiente>](#)

