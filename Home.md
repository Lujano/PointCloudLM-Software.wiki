# PointCloudLM-Software

En este repositorio se encuentra todo el software elaborado en Python para  el desarrollo del proyecto PointCloudLM. <br>

Este proyecto se desarrollo utilizando un environment de Python 2.7 en Anaconda.

### Librerias empleadas:

* ###  [Pyserial](https://pypi.python.org/pypi/pyserial/2.7): 
    **Libreria empleada en la primera fase del proyecto para la adquisicion via serial de las medidas de  distancia del sensor de ultrasonido y de  infrarrojo.** <br>
    [Carpeta ejemplo](https://github.com/Lujano/PointCloudLM-Software/tree/master/Integracion/Recepcion_Serial)
* ###  [Scipy](https://scipy.org/scipylib/):
    **Libreria empleada  para el filtraje digital de la se#al proveniente del sensor de infrarrojo y al ajuste de la frecuencia de corte del pasabajas real a implementar mediante simulacion.** <br>
    [Carpeta ejemplo](https://github.com/Lujano/PointCloudLM-Software/tree/master/Procesamiento/Filtraje)
* ###  [Opencv](https://opencv.org/):
    **Libreria empleada  para emplear procesamiento digital de imagenes en el handtracking utilizado para el escaneo del entorno del sensor.** <br>
    [Carpeta ejemplo](https://github.com/Lujano/PointCloudLM-Software/tree/master/PDI)
* ###  [Point Cloud Library (PCL)](http://pointclouds.org/):
    **Libreria gráfica empleada  para la visualizacion de las nubes de puntos  adquiridas en 3D.** <br>
    [Archivo ejemplo](https://github.com/Lujano/PointCloudLM-Software/blob/master/Integracion/3DPlot_PointCloudLM.py)
* ###  [Matplotlib](https://matplotlib.org/):
    **Libreria gráfica empleada  para la visualizacion en 2D de señales y de las nubes de puntos en 3D, incluyendo el color de los puntos.**<br>
    [Archivo ejemplo](https://github.com/Lujano/PointCloudLM-Software/blob/master/Integracion/3DPlot_PointCloudColor.py)
* ###  [Flask y Flask-wtf](http://flask.pocoo.org/):
    **Microframework para Python empleado en la fase final del proyecto para la creación de la red Cliente-Servidor en la adquisición de datos, control de peticiones, formularios de parametros de pointcloud y streaming en tiempo real de video.**<br>
    [Carpeta ejemplo](https://github.com/Lujano/PointCloudLM-Software/tree/master/Server)
* ###  [Requests](http://docs.python-requests.org/en/master/):
    **Libreria HTTP utilizada para que el cliente conectado a la red envie los datos de la posicion de la mano en el handtracking.**<br>
    [Archivo ejemplo](https://github.com/Lujano/PointCloudLM-Software/blob/master/Control/Servos/ServoWifi.py)








