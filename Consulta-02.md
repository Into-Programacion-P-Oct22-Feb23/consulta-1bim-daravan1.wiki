 # Condicionales en Python

## Funcion 

Para crear condiciones en pyhton las funciones utilizadas son  **if**, **elif** y **else**. Estas palabras reservadas nos permiten crear condiciones en conjunto y en el caso de **if** solo. Si el resultado es True se ejecutara el bloque de lineas dentro de la condicion (identadas) y si el resultado es False no se ejecutara el bloque de lineas.


* ## If 

Para crear una condicion con un **if** se utiliza la siguiente sintaxis:

> **if** condicion:
Ordenes que se ejecutaran si la condicion es verdadera 

Una condicion con un solo **if** es llamada una condicion simple. 
(Ejemplo 01)

## If else

Al usar una condicion con un **if** y un **else** tendremos un bloque de lineas que se ejecutara si la condicion es verdadera y un bloque de lineas que se ejecutaran si la condicion es negativa(Ejemplo 02). Para crear una condicion con un **if** y un **else** se utiliza la siguiente sintaxis:

>**if** condicion:
        Ordenes que se ejecutaran si la condicion es verdadera 


>**else**:
        Ordenes que se ejecutaran si la condicion es falsa

## If elif else

Al usar estas tres palabras reservadas se crea una condicion aninada. En python no existe un **stwich** ni un **case** asi que el elif nos ayuda a enlazar varios **else** **if**(Ejemplo 03). Para crear una condicion anidada con un **if**, **elif** y un **else** se utiliza la siguiente sintaxis:

>**if** condicion:
        Ordenes que se ejecutaran si la condicion es verdadera

>**elif** condicion2:
        Ordenes que se ejecutaran si la condicion del **if** es falsa  y la condicion2 es verdadera

>**else**:
        Ordenes que se ejecutaran si las condiciones del **if** y el **elif** son falsas

Esta estructura sera equivalente a la siguiente:

>**if** condicion:
       Ordenes que se ejecutaran si la condicion es verdadera

>**else**:
         
         >if condicion2:
                 Ordenes que se ejecutaran si la condicion del if es falsa  y la condicion2 es verdadera
         >else:
                 Ordenes que se ejecutaran si las condiciones anteriores son falsas





