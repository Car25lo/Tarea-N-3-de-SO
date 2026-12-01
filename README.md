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

* En caso de que algún valor que se haya ingresado sea invalido, el programa retorna un mensaje de error y se debería terminar el programa

## Funcionamiento
### Representación del Disco
* Cada bloque es una estructura con su respectivo archivo dueño (`id_arch`,`-1` en caso de que este libre), con su respectivo tipo (`libre`, `dato` o `indices`) y un campo (`sig`) que sirve para encadenar los bloques de asignación enlazada.
* El disco es un vector (`vector<bloque>`) que siempre se sabe si los bloques estan libres u ocupados.
* Además que cada archivo (`archivos`) es una estructura con nombre, tamaño, estado (activo ó eliminado) y los vectores `bloques_dat` y `bloques_ind` con los bloques físicos que usa. Así existe seguimiento permanente de la ubicación de cada archivo.

## Concurrencia y tiempos 



  










