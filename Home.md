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

El usuario quiere un programa donde él aporte un número de ciudades n y la aplicación genere un grafo con esa cantidad de ciudades. Las ciudades serán conectadas aleatoriamente entre sí y los pesos de dichas conexiones serán aleatorios. El usuario procederá a seleccionar dos ciudades, y el programa mediante un algoritmo backtracking deberá de encontrar el camino entre esas dos ciudades. El usuario debe ser capaz de observar el algoritmo tomar decisiones y eventualmente recorrer por completo el grafo. Una vez hecho esto se le indicará el tanque de menor capacidad que requiere para ir entre las ciudades seleccionadas. El objetivo principal es mostrar el tanque de menor capacidad requerido ya que el usuario desea alquilar un vehículo con esa capacidad para disminuir el costo de alquiler del vehículo.

## Diagrama de Clases



## Descripción de las Estructuras de Datos desarrolladas

### Grafo

Para la implementación del grafo se hicieron dos clases principales, la primera es la clase el nodo, la cual contiene un mapa que guarda las conexiones que tienen los nodos entre sí y el peso de cada una. Además el nodo contiene atributos como un ID para identificarlo a lo largo de los algoritmos, un camino que indica el camino que requiere una menor capacidad de tanque de gasolina y el valor de esa capacidad. Las funciones son prácticamente solo para modificar estas variables propias de cada nodo y añadir conexiones.

![Imagen estructura del nodo](https://postimg.cc/TyPvXwvW)

Las funciones se encargan de modificar y obtener los datos, cuando uno desea conectar dos nodos entre sí, se añade en el mapa el el ID del nodo al que se desee conectar como key y como value el peso de la conexión, el id se sete una sola vez cuando se construye.

El grafo por su parte es simplemente una lista de Nodos que tiene permite efectuar operaciones entre ellos. Lo primero que hace el constructor es generar un grafo aleatorio con conexiones aleatorias. Un nodo siempre conectará mínimo con un nodo, y tiene una probabilidad de 25% de conectar con otros nodos del grafo. 

![Generación automática de conexiones](<blockquote class="imgur-embed-pub" lang="en" data-id="BuVtgaC" data-context="false" ><a href="//imgur.com/BuVtgaC"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>C)

En esta imagen se verifica que para la primera evaluación conecte siempre con al menos un nodo. Si el grafo ya está conectado, se puede ver en las siguientes condiciones que primero revisará que la conexión sea única y que no exista la posibilidad de conectar consigo mismo. Finalmente si no cumple con ninguna de las condiciones anteriores, entonces determinará un número del 1-4 y si es igual a 1 (25% de probabilidad) conectará con el nodo de lo contrario lo ignora

El resto de funciones giran principalmente en la búsqueda del camino de menor capacidad de gasolina entre dos nodos, y en la interpretación de dicho camino. Entre estas funciones, algunas que cabe destacar serían la función que genera un archivo txt con el grafo representado bajo un formato definido por el grupo. El formato en el siguiente ejemplo, donde reporta su nodo conexión y el peso de la conexión:

* 1(2:12,3:12)
* 2(1:12,3:11)
* 3(1:12,2:11,4:3)
* 4(3:3)


Otras funciones son la que resetea el algoritmo para su uso repetidas veces, y las funciones para interpretar o enviar las respuestas correspondientes. La función de step se encarga de retornar paso por paso las decisiones que el algoritmo efectuó, para ello, el grafo tiene como variables adicionales la cantidad de pasos que efectuó el backtracking, y e pasó por el que va, que es el que va a utilizar la función step para encontrar el paso actual. Finalmente el grafo guarda un mapa que contiene los nombres aleatorios que cada nodo tiene de manera que cuando se solicite el nombre real (no el ID) de un nodo este podrá aportarse simplemente indicando cuál nodo se está buscando. 



## Descripción de los algoritmos utilizados

1. Backtracking

El algoritmo de backtracking se implementó para analizar el grafo a profundidad por un camino intentando llegar al nodo destino. Si eventualmente se topa con nodos que ya visitó o que están dentro del camino actual de búsqueda, ignora a estos y continua por el siguiente camino disponible. Si no encuentra el nodo buscado se devolverá y continuará su búsqueda a profundidad. Conforme avanza el algoritmo va tomando el valor tanque de mayor capacidad que requiere para moverse a un nodo, de esta manera se asegura que al llegar al destino el tanque será viable para atravesar todos los nodos propuestos en el camino. Finalmente si encuentras el nodo destino evaluará si el camino encontrado es viable (requiere menor capacidad del tanque de gasolina), o no. Este proceso se repite para todos los nodos hasta asegurarse de haber recorrido el grafo por completo. Cada decisión que toma se modifica un string que contiene el log de todas las decisiones tomadas por el algoritmo.


2. Algoritmo construir el grafo

Para construir un grafo aleatorio simplemente se debe de conocer el tamaño deseado de este, este tamaño no debe de exceder los 17 nodos. Como se puede observar en la imagen adjunta, el grafo con 16 nodos y todas las conexiones puede estudiarse y analizarse, sin embargo aglomera la pantalla un poco y para mantener una estética relativamente agradable se decidió mantener un límite de 16 nodos.
Dado el tamaño el grafo va a generarse automáticamente y generar conexiones y pesos automáticamente. La generación asegura que el 100% de los nodos tenga al menos una conexión, el resto de conexiones tienen una probabilidad el 25% de suceder. Si un nodo acepta la conexión con otro, se generará un peso aleatorio entre 1 y 25 para asignarle a la conexión.

## Problemas encontrados 
* Para le implementación del backtracking, principalmente se tuvo dificultad en el planteamiento de el recorrido del grafo, y la recursividad del algoritmo en sí. Observando mediante el debugger el funcionamiento paulatino del algoritmo y añadiendo pruebas adicionales se logró lentamente efectuar este proceso.