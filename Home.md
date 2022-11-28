# Ingreso de datos por teclado en Python

## Función
La función que permite pedir a un usuario que ingrese un dato se llama **input( )**. Para poder entrar datos hace falta tener una variable que guarde los datos ingresados. Al momento de que se lea la línea el programa con el **input** se esperará a que se escriba una respuesta y se pulse la tecla Enter para confirmar, una vez entrada la respuesta el código seguirá con la siguiente línea. 

### Ejemplo01
<img src= https://user-images.githubusercontent.com/115649501/204184289-fc01f3ed-2826-4cf0-bf9b-68b37105c333.png width=40% height=50%>
<img src= https://user-images.githubusercontent.com/115649501/204185790-53799974-a9d3-44cf-8308-1d257613e8bf.png width=40% height=50%>
<img src= https://user-images.githubusercontent.com/115649501/204186477-2fe849b3-cdaa-42b9-82fb-bc7de7b7c16f.png width=40% height=50%>

____

## Ingreso de diferentes tipos de datos

En el uso de esta función se recibe como parámetro un **str** por defecto así que para ingresar datos de otro tipo se debe hacer la conversión del tipo de dato. Esto se puede lograr colocando el tipo de dato que queremos que el **input** lea, por ejemplo para recoger una respuesta que sea de tipo **int** se tendrá que colocar un **int** que encapsule al **input** de esta manera **int(input( ))**. En el caso se quiera leer un respuesta de tipo decimal se tendría que utilizar el mismo método **float(input( ))**.

### Ejemplo02

<img src= https://user-images.githubusercontent.com/115649501/204190112-35719eae-02dd-41fd-a85a-2be675e08497.png width=40% height=50%>

Como se puede observar en el ejemplo a pesar de que lo que se escriba como respuesta es lo mismo, las dos respuestas son de tipos distintos. Al usar solo **input** la respuesta es de tipo **str** mientras que al convertirlo con **float(input( ))** la respuesta se vuelve de tipo **float**.
