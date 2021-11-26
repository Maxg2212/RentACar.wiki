***
![](https://i.imgur.com/9NtsTNP.png)
***
# Proyecto 2

Ingeniería en Computadores

Profesor: Luis Diego Noguera Mena

Integrantes:

Isaac Herrera Monge 2019160455

Marcelo Truque Montero 2020426017

Max Garro Mora 2020024210

Michael Valverde Navarro 2020044189

Grupo 1

4/11/2021

## Azure

[Planificación y Administración del proyecto](https://dev.azure.com/isaacoun1000077/Proyecto%202%20Datos%202/_workitems/recentlyupdated/)

## Descripción del problema

Se desea hacer una aplicación que sea capaz de mantener galerías de imágenes para usuarios. La interfaz da la posibilidad de navegar entre galerías, imágenes y ver la metadata de cada imágen. Se debe de crear una base de datos que almacena información acerca de los usuarios y también acerca de la metadata de las imágenes, la misma debe implementarse utilizando la plataforma Mongo. Las imágenes en sí se deben de almacenar en discos virtuales, que serán implementados mediante carpetas. También cabe añadir que las imágenes se deben de comprimir utilizando el algoritmo de Huffman y eventualmente se descomprime con el mismo algoritmo. Los discos virtuales funcionan como RAID 5 por lo que tienen manera de recomponerse a fallos, y cumple con funciones de XOR. 


## Diagrama de Clases



## Descripción de las Estructuras de Datos desarrolladas

### Listas

Las listas fueron implementadas principalmente mediante vectores. Se implementaron para diferentes usos y precisamente se modificó su dinámica para adecuarla al contexto de utilización. Entre los diferentes contextos en que se implementaron se encuentran, guardar fracciones de documentos, guardar las particiones de las imágenes momentáneamente, para manejar los identificadores de las imágenes, entre otros. A continuación se muestran algunas de las formas en que se implementaron las listas.

### Árbol binario

El árbol binario se tuvo que implementar ya que el algoritmo de compresión de Huffmann requiere de la construcción de un árbol del cuál eventualmente se deriva el diccionario para descomprimir el archivo en el futuro. A continuación se demuestra cómo se generó el diccionario en base a dicho árbol binario, donde los bits corresponden a 1 si se trasladó al nodo derecho y 0 si se trasladó al nodo izquierdo. Eventualmente de aquí surge el diccionario. Convenientemente se eligió un formato de imagenes que tiene la cantidad de caracteres limitada, lo que implica que los arboles no serán de gran tamaño reduciendo en tiempo de ejecución. 

### Mapas/Diccionarios

Eventualmente se implementaron diccionarios para diferentes usos; primeramente para almacenamiento de información y posteriormente para la creación del diccionario que descomprime una cadena de bits a la cual se le aplicó compresión de Huffman. Inicialmente se implementaron mediante la bibiloteca que ofrece C++ de mapas. Sin embargo esto reflejó un gran problema, y es que una vez se terminaba la ejecución se perdía el mapa y con el toda la información necesaria para el funcionamiento deseado de la aplicación. Por ello se optó por implementar el mapa de una manera menos intuitiva, pero que resuelve este problema. Se generaron archivos de texto con un formato dado para manipular los datos que en él se escriban, de manera muy similar a cómo funciona JSON. De hecho, aunque se consideró utilizar alguna biblioteca que permitiera el uso de JSON se optó por definir el formato propio. Se utilizaron dos formatos, el primero (para el diccionario) utiliza caracter:cadena de bits y separa sus pares de objetos mediante slashes. El segundo formato es un poco menos elaborado pero más flexible ya que no está pensada estrictamente para descompresión. En sí consiste en escribir en cada línea diferente un key y un value, si el value comienza con llaves, indica que al key le corresponde una lista. Los ejemplos se pueden observar en las siguientes imagenes.

### Discos Virtuales

Los discos virtuales la idea es que sean capaces de simulas unidades de almacenamiento físico y su estructura, debe de contar con las funciones que cuenta normalmente una unidad de almacenamiento físico tal y como la capacidad de reponerse ante cualquier pérdida o fallo, se distribuirá la información según el tipo RAID 5 y esto incluye paridad distribuida para reponerse de daños. 


## Descripción de los algoritmos utilizados

1. Compresión

Para la compresión se utilizó el algoritmo de Huffman. Esto implica primero se debe de hacer un conteo de la cantidad de caracteres que tiene una imagen, se ordenan de menor a mayor y se genera el árbol uniendo siempre los nodos a los que le corresponde una menor probabilidad(estas se suman conforme se unen dos nodos). Una vez finalizado el árbol, se monta el diccionario y se comprime los caracteres buscando el valor comprimido de cada caracter. Para la descompresión simplemente se toma el árbol y se va recorriendo mediante la cadena de unos y ceros hasta llegar a un nodo hoja que eventualmente se traduce en un carácter.

2. Estructuración Discos Virtuales

Para la estructuración de las imagenes en sus discos correspondientes, primero se comprimió la imagen y después se divide en tres partes. Estas tres partes se distribuirán en tres de los cuatro discos, uno de los discos tendrá el bloque de paridad. El algoritmo tiene registro de en cual de los cuatro discos disponibles se encuentra el bloque de paridad aplicando paridad par en cada posición. Este bloque simplemente sirve como reconstrucción de datos, lo cual implica que en caso de que se pierda un disco, mediante la operación XOR se puede reconstruir el archivo original.

3. XOR y Paridad 

El XOR es un algoritmo simple que compara las posiciones de dos o más strings. Si las posiciones son iguales se coloca un 0, si son diferentes se coloca un 1. Adelante se muestra la implementación, para este caso solo funciona para comparar dos strings, sin embargo devuelve el resultado de la comparación por lo que si se desea comparar tres, se compara dicho resultado con el tercer string.


## Problemas encontrados 
* Para el server, permite solo una instanciación de la clase, lo cual complica el manejo del servidor cuando trata con diferentes ventanas emergentes que requieren de diferentes instancias.