[Regresar a Home](https://github.com/K0i0s/Magnesio/wiki)
# **DESCRIPCIÓN GENERAL**
En esta clase se forma el árbol con sus respectivos métodos que lo modifican agregando u eliminando algún nodo, además se encuentran los métodos que nos permiten manejar las entradas de datos del usuario, nos permitirán crear objetos Trabajadores mediante ello e insertarlos dentro del árbol, ver los diferentes recorridos con los datos de Trabajadores, etc.

# **ATRIBUTOS**
Se utilizaron los siguientes atributos en esta clase:
* NodoArbol raiz
* int nElementos

# **CONSTRUCTORES**
* public ArbolBinario().
* public ArbolBinario(NodoArbol raiz).
* public NodoArbol raizArbol()
* NodoArbol nuevoArbol(NodoArbol ramaIzdo, Trabajador valor, NodoArbol ramaDcho).

# **MÉTODOS**

## **Método esVacio()**

Regresa nulo si el árbol o subárbol está vacío.

##  **Método buscarNodo(int d)**
 
Tiene como parámetro un int, el cual mediante el while, va recorriendo el árbol hasta que la ID del dato sea igual al int ingresado y regresa el el nodo si es que se encuentra.

## **Método inorden(NodoArbol r)** 

Como parámetro tiene el nodo árbol de la raíz, se llama a si mismo(iterativo); sigue el orden de visitar subárbol izquierdo en inorden, raiz y subarbol derecho en inorden. 

![](https://compilandoconocimiento.files.wordpress.com/2017/01/inorden.gif?w=323&h=242)

## **Método Preorden(NodoArbol r)** 

Como parámetro tiene el nodo árbol de la raíz, se llama a si mismo(iterativo); sigue el orden de visitar raíz, subarbol izquierdo en preorden y subarbol derecho en preorden. (Menor a mayor básicamente.)

![](https://compilandoconocimiento.files.wordpress.com/2017/01/preorden.gif?w=321&h=241)

## **Método Postorden(NodoArbol r)** 

Como parámetro tiene el nodo árbol de la raíz, se llama a si mismo(iterativo); sigue el orden de visitar subárbol izquierdo en postorden, subarbol derecho en postorden y raíz.

![](https://1.bp.blogspot.com/-fH5ZPD0wnhY/XdR4qIbToJI/AAAAAAAABBE/qqj4mQJ23HM0irqCnfUJhsNxO6kn-PQ5QCNcBGAsYHQ/s1600/3gwfkm.gif)

## **Método agregarNodo(Trabajador num)** 

Parámetro tipo Trabajador, verifica que la ID sea menor o mayor recorriendo el árbol y determinando si ponerlo a la derecha o la izquierda, cuando encuentra un hijo nulo, lo reemplaza.

![](https://programmerclick.com/images/425/0aaf107e268b3bbedb27561f707c3099.gif)

## **Método contador()** 

Regresa el número de elementos del árbol.

## **Método agregarRegistro(ArbolBinario arbol)**

Checa que existan IDs disponibles y ejecuta el método de agregarNodo si hay espacio.

## **Método pedirDatos()**

Pide valores de entrada para crear un objeto Trabajador.

## **Método eliminarRegistro(ArbolBinario arbol)**
 
Pide la ID, la busca y si la encuentra ejecuta el método eliminarNodo.

## **Método eliminarNodo(int d)** 

Tiene como parámetro un int que se obtiene cuando se pide la ID en eliminarRegistro, recorre el árbol hasta encontrar el nodo con ID igual y hace que su valor sea nulo, en caso de tener hijos, usa el método obtenerReemplazo para reemplazar su valor por el hijo derecho o si no tiene por el izquierdo.

![](https://programmerclick.com/images/62/e9e73f41582a885a59a647efe4e0c776.gif)

## **Método obtenerReemplazo(NodoArbol nodoReemp)** 

Obtiene el dato del hijo del nodo a eliminar, si tiene hijo derecho regresa el dato de ese y si tiene izquierdo regresa ese.

## **Método modificarRegistro(ArbolBinario arbol)** 

Pregunta por la ID del trabajador a editar, pregunta que dato se va a cambiar, y reemplaza el dato con el de entrada con un set segun el atributo.

## **Método menu()** 

Da acceso a todos las acciones(método) principales del programa y se ejecuta en la clase main EjecutarMenu.

[Regresar a Home](https://github.com/K0i0s/Magnesio/wiki)