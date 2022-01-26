* Lo primero que se ha realizado en el proyecto es la toma de datos para poder analizar posteriormente las actividades y poder extraer los valores que definen cada actividad. Para esto se ha utilizado un codigo el cual espera a recibir un mensaje enviado por el móvil a través de WIFI y empieza a tomar los datos del acelerómetro guardándolos en una tarjeta SD en un archivo llamado como la actividad que se está midiendo. [Toma de datos](https://github.com/LuisDomingoPanades/Curso_C_ESP_32/blob/main/proyecto/toma%20de%20datos)

* Una vez se tienen los datos se han representado en python mediante la librería matplotlib. [Representación de datos](https://github.com/LuisDomingoPanades/Curso_C_ESP_32/blob/main/proyecto/representacion%20python)

Las respresentaciones de los datos son las siguientes:

Aceleraciones corriendo:

![Corriendo](https://user-images.githubusercontent.com/91319740/151225474-6bedaa22-8c66-495a-80c1-f9949649ebff.png)

Aceleraciones andando:

![Andando](https://user-images.githubusercontent.com/91319740/151225524-1e826254-5792-4448-a5f0-8ffe98e3a2d2.png)

Aceleraciones subiendo:

![Subiendo](https://user-images.githubusercontent.com/91319740/151225546-811a79eb-47ae-4262-a4dc-e91d9b3c890a.png)

Con estos datos se han definido los valores que permiten reconocer las actividades y se ha introducido en un código el cual crea una ventana de 80 muestras que se actualiza cada vez que hay 20 muestras nuevas, donde se calculan los valores y se envían a un servidor web el cual envía una request cada 500ms para actualizar la variable estado.

[Proyecto completo](https://github.com/LuisDomingoPanades/Curso_C_ESP_32/blob/main/proyecto/completo)

