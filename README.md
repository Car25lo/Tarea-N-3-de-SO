# Tarea 3 - Sistema Operativo - Simulador de Asignación de Archivos
Integrantes :  Carlos Araya - Jasson Valverde 

Sección : 2

## Descripción
Se nos pide implementar un simulador de asignación de archivos en el almacenamiento secundario con los tres mecanismos de asignación de archivos como **contigua**, **enlazada** e **indexada**. El disco se divide lógicamente en bloques y el programa realiza lo siguiente:
* Crea los archivos de tamaños aleatorios cada 2 segundos.
* Desde los 30 segundos, cada 5 segundos se simula un acceso a una posición lógica de un archivo aleatoria (mostrando los bloques lógicos, bloques físicos y la cantidad de acceso) y se va eliminando los archivos aleatorios.
* Se registran la fragmentación externa en cada evento de los archivos.
* El simulador termina cuando un archivo nuevo no se puede asignar en el disco (debido al espacio insuficiente ó en caso de las contiguas, por la fragmentación externa) y estos se muestran en las estadística final.

Los archivos no se crean fisicamente , ya que solo se simula para la ocupacion de los bloques.    

## Video Explicativo
Se adjunta el video requerido de la Tarea 3:

[![Video Tarea 3 SO ](https://drive.google.com/thumbnail?id=1MUejVoZ0ozf8hdUW5jXWXWYqBCloWYL_&sz=w1000)](https://drive.google.com/file/d/1MUejVoZ0ozf8hdUW5jXWXWYqBCloWYL_/view?usp=drive_link)


## Como Compilar
En la terminal se debe ingresar el siguiente comando
```bash
g++ -Wall -Wextra -std=c++17 tarea3.cpp -o simulador -lpthread
```
además que la compilación no debe generar warnings ni errores.

## Ejecutar
Una vez que haya ingresado el comando de compilacion, se debe ingresar el siguiente comando de ejecucion con el fin de llevarlo a la interfaz del programa
```bash
./simulador
```
El programa pide por entrada (input) en este orden:
 
| Parámetro | Validación |
|-----------|------------|
| Tamaño del disco (MB) | entero entre 1 y 2.000.000 |
| Tamaño de bloque (KB) | entero mayor que 0, no mayor que el disco y con más de 4 bytes (el puntero ocupa 4) |
| Mecanismo | contigua, enlazada o indexada (sin distinguir mayúsculas) |
| Tamaño mínimo de archivo (KB) | entre 1 y el tamaño del disco |
| Tamaño máximo de archivo (KB) | mayor o igual al mínimo y no mayor que el disco |

* En caso de que algún valor que se haya ingresado sea invalido, el programa retorna un mensaje de error y se debería terminar el programa.

## Funcionamiento
### Representación del Disco
* Cada bloque es una estructura con su respectivo archivo dueño (`id_arch`,`-1` en caso de que este libre), con su respectivo tipo (`libre`, `dato` o `indices`) y un campo (`sig`) que sirve para encadenar los bloques de asignación enlazada.
* El disco es un vector (`vector<bloque>`) que siempre se sabe si los bloques estan libres u ocupados.
* Además que cada archivo (`archivos`) es una estructura con nombre, tamaño, estado (activo ó eliminado) y los vectores `bloques_dat` y `bloques_ind` con los bloques físicos que usa. Así existe seguimiento permanente de la ubicación de cada archivo.

### Concurrencia y tiempos 
En el programa se implementaron dos hilos que comparten el disco que es protegido por un mutex:
* `hilosc` : El hilo que esta encargado de crear los archivos cada 2 segundos.
* `Hevent`: a partir de los 30 segundos, cada 5 segundos se simula el acceso y luego se elimina el archivo.

Los hilos esperan (`condition_variable::wait_until`) hasta un instante absoluto que se calcula desde el inicio, por lo que el tiempo no se acumula. Cuando la simulación se debe terminar (`detener()`) marca el fin y procede a despertar a los dos hilos con `notify_all()`. Luego al terminar, el hilo principal imprime las estadísticas con sus respectivos valores.      

### Mecanismo de Asignación
Se tiene la variable `B` que indica el tamaño del bloque en bytes, además que cada puntero ocupa 4 bytes. 

| | Contigua | Enlazada | Indexada |
|---|---|---|---|
| **Bloques de datos** | ceil (tamaño / B) | ceil (tamaño / (B − 4)) | ceil (tamaño / B) |
| **Sobrecarga** | ninguna | 4 bytes por bloque (puntero al siguiente) | bloques índice: ceil(datos / (B/4 − 1)) |
| **Dónde se asigna** | primer hueco contiguo suficiente (first-fit) | cualquier bloque libre, primero los de menor número | cualquier bloque libre, primero los índices y luego los de datos |
| **Accesos para el bloque lógico k** | 1 | k + 1 | ⌊k / (B/4 − 1)⌋ + 2 |

* **Contigua**: En este mecanismo los archivos ocupan un rango continuo de bloques. El acceso directo (inicio + desplazamiento), por eso tiene un costo de 1.
* **Enlazada**: Cada bloque procede a guardar los parámetros los punteros de 4 bytes al siguiente campo (`sig`). Además el acceso recorre la lista desde el primer bloque siguiendo los punteros hasta llegar al bloque que se encuentre perdido, por eso el costo es de k + 1.
* **Indexada**: Los bloques de los índices guardan los punteros a los bloques de datos. Además que en cada bloque de índice caben (`(B/4 − 1)`) punteros de datos, porque un puntero se reserva para enlazar con el siguiente bloque de índice. Luego para llegar al bloque lógico `k` se leen los bloques índices que son necesarios hasta que contiene su punteros del acceso y despues el bloque de datos. Para la mayoria de los archivos hay un solo bloque de índice y eso se tiene un costo de 2.

 **Acceso a una posición lógica**: Cada 5 segundos se elige un archivo de manera aleatoria y una posicion en bytes uniforme dentro del tamaño. El programa muestra la posición, el bloque lógico, el desplazamiento dentro del bloque, el bloque físico encontrado y la cantidad de accesos, junto con la fragmentación externa en ese momento.

### Fragmentación Externa
Para calcular la fragmentación externa para la estadística se tiene la siguiente formula: 

`fragmentacion externa (%) = 100 * (bloques_libres - mayor_hueco_contiguo) / bloques_libres`  
* En caso de que no queden bloques libres, tendría un valor de 0. Además se estos se registran en cada creación, acceso y eliminación de archivos, y al final se muestra el valor final, el promedio y el maximo de la fragmentación externa.
* En caso de los mecanismo Enlazadas e Indexadas, cualquier bloque libre sirve, por ende la fragmentación se mide pero no impide asignar, en cambio con la contigua si se puede impedirlo.

### Termino de la Simulación
Estos son algunos de los motivos por lo cual el programa se debe terminarse cuando:
* **Espacio Insuficiente**: Los bloques libres no alcanzan para el archivo (datos mas punteros o los indices).
* **Fragmentación Externa**: Solo en caso de las Contiguas, cuando hay bloques libres pero ningun hueco contiguo alcanza.


Al terminar el programa debe mostrar lo siguiente:  
* Motivo y mecanismo, su duración en segundos.
* La utilizacion de discos (como bloques ocupados, porcentaje y libre).
* Archivos que son creados , eliminados y activos.
* Los valores de la fragmentación externa final, su promedio y su maximo.
* Los accesos simulados y promedio de accesos de cada búsqueda.
* Una lista de archivos activos con su ubicación.

### Desiciones de Diseño
* **Tamaño del puntero**: Se decidió que fuesen 4 bytes, tanto para el mecanismo enlazado como indexado.
* **Política de Asignación**: El algoritmo First-fit en contigua, primer bloque libre disponible en enlazada e indexada.
* **Orden de los eventos periódicos**: Primero se simula el acceso y después se elimina un archivo, para que el acceso nunca caiga sobre un archivo recién eliminado.
* **Indexada con varios bloques**: Se reserva un puntero por bloque de los índices para el siguiente. El costo de acceso cuenta los bloques índice que hay que leer más el bloque de datos. Además el encadenamiento se representa con el vector `bloques_ind` del archivo.
* **Costo Acceso**: Ya que se cuentan las lecturas de los bloques, sin considerar el caché.
* **Tiempo Real**: En la simulación corre en tiempo real, por lo que una corrida con disco pequeño dura 1 a 2 minutos.













