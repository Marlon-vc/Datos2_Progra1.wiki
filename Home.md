# Tarea Programada 1

## Breve descripción del problema
Se deberá desarrollar una aplicación que permita visualizar metadata y trailers de películas o series de televisión. Es una aplicación de escritorio que consume un dataset de películas. La aplicación muestra todas las películas listadas en el dataset junto con información sobre estas. Tiene 3 modos de visualización, el modo de paginación, en el cual se carga cierta cantidad de películas por página, el modo scroll infinito, en el cual se cargan más películas conforme se hace scroll, y el modo sin paginación, en el que se cargan todas las películas.

## Planificación y administración del proyecto
### Lista de features
* Inicialización de la aplicación.
* Selección del modo de la aplicación.
* Modo scroll infinito.
* Modo paginación.
* Modo sin paginación
* Zoom en la aplicación.
* Uso de memoria.

### Historias de usuario
1. Como usuario espero que el 	programa inicie de forma rápida, para tener una mejor experiencia de usuario.
2. Como usuario espero poder escoger el modo de la aplicación, para poder usar la aplicación de forma variada.	
3. Como usuario espero que haya un modo de paǵinación, para poder desplazarme entre todas las películas rápidamente.
4. Como usuario espero que haya un modo de scroll infinito, para poder navegar por las películas más cómodamente.
5. Como usuario espero que la aplicación muestre los pósters de las películas, para poder visualizar mejor de qué tratan.
6. Como usuario espero que la aplicación muestre la información detallada de las películas, así como el tráiler de la película, para conocer mejor de qué tratan.
7. Como usuario espero que al cambiar el tamaño de la ventana de la aplicación, ésta rellene el espacio extra con nuevas películas.
8. Como usuario espero que se pueda hacer zoom en la aplicación, para poder ajustar los pósters al tamaño adecuado.
9. Como usuario espero que se muestre el uso de memoria de la aplicación, para poder decidir cual es el modo mas eficiente. 
10. Como usuario espero que haya un modo sin paginación, para ver el uso de memoria al cargar todas las películas.

### Historias de usuario por criticalidad
![Gráfico de criticalidad](https://github.com/Marlon-vc/Datos2_Progra1/blob/master/res/criticalidad.png)

### Plan de iteraciones
Iteración 1
 * Como usuario espero que el programa inicie de forma rápida, para tener una mejor experiencia de usuario.
 * Como usuario espero poder escoger el modo de la aplicación, para poder usar la aplicación de forma variada.

Iteración 2
* Como usuario espero que haya un modo de paginación, para poder desplazarme entre todas las películas rápidamente.
* Como usuario espero que la aplicación muestre los pósters de las películas, para poder visualizar mejor de qué tratan.

Iteración 3
* Como usuario espero que haya un modo de scroll infinito, para poder navegar por las películas más cómodamente.
* Como usuario espero que al cambiar el tamaño de la ventana de la aplicación, ésta rellene el espacio extra con nuevas películas.

Iteración 4
* Como usuario espero que la aplicación muestre la información detallada de las películas, así como el tráiler de la película, para conocer mejor de qué tratan.

Iteración 5
* Como usuario espero que haya un modo sin paginación, para ver el uso de memoria al cargar todas las películas.
* Como usuario espero que se muestre el uso de memoria de la aplicación, para poder decidir cual es el modo mas eficiente.

Iteración 6
* Como usuario espero que se pueda hacer zoom en la aplicación, para poder ajustar los pósters al tamaño adecuado.

### Descomposición de historias de usuario en tareas

Como usuario espero que el programa inicie de forma rápida, para tener una mejor experiencia de usuario.
* Mostrar ventana para seleccionar el dataset.
* Parsear el dataset (archivo CSV).
* Obtener fila específica del dataset.
* Crear objeto película para almacenar información.

Como usuario espero poder escoger el modo de la aplicación, para poder usar la aplicación de forma variada.
* Mostrar ventana de selección de modo.
* Mostrar la ventana adecuada al modo seleccionado.

Como usuario espero que haya un modo de paǵinación, para poder desplazarme entre todas las películas rápidamente.
* Ventana de paginación.
* Cargar página anterior.
* Cargar página actual.
* Cargar página siguiente.
* Mostrar controles de paginación.
* Pasar de página.

Como usuario espero que haya un modo de scroll infinito, para poder navegar por las películas más cómodamente.
Ventana de scroll infinito.
* Detectar evento de scroll.
* Cargar nuevas películas al hacer scroll hacia abajo.
* Liberar la memoria de las películas de arriba no visibles.

Como usuario espero que la aplicación muestre los pósters de las películas, para poder visualizar mejor de qué tratan.
* Obtener la información de la película del link de IMDB.
* Descargar el póster de la película.
* Calcular la cantidad de pósters que caben en la pantalla.
* Cargar los pósters necesarios.
* Mostrar los pósters en la interfaz.

Como usuario espero que la aplicación muestre la información detallada de las películas, así como el tráiler de la película, para conocer mejor de qué tratan.
* Pantalla de vista detallada.
* Obtener la información de la película seleccionada de su objeto película asociado.
* Mostrar la información en la pantalla.

Como usuario espero que al cambiar el tamaño de la ventana de la aplicación, ésta rellene el espacio extra con nuevas películas.
* Detectar cuando la ventana cambia de tamaño.
* Calcular la cantidad de pósters nuevos que caben en la pantalla.
* Cargar los pósters nuevos y mostrarlos en la interfaz.

Como usuario espero que se pueda hacer zoom en la aplicación, para poder ajustar los pósters al tamaño adecuado.
Definir un nivel de zoom estándar.
* Calcular la cantidad de pósters que se pueden mostrar dependiendo del nivel de zoom.
* Modificar el tamaños de los pósters dependiendo del nivel de zoom.

Como usuario espero que se muestre el uso de memoria de la aplicación, para poder decidir cual es el modo mas eficiente. 
* Calcular la cantidad de memoria que se utiliza.
* Mostrar la memoria utilizada en la interfaz.

Como usuario espero que haya un modo sin paginación, para ver el uso de memoria al cargar todas las películas.
* Ventana modo sin paginación.

### Descripción de las estructuras de datos desarrolladas
En este proyecto se utilizaron las estructuras de datos nativas de c++, como lo son el array y el vector.

### Descripción detallada de los algoritmos desarrollados
Los algoritmos desarrollados en el proyecto fueron:
* Algoritmo para leer filas del dataset: Se abre el archivo como inputstream, y se itera hasta llegar a las líneas requeridas.
* Algoritmo para calcular la cantidad de películas que caben en una ventana: Se toma el nivel del zoom actual, y el tamaño base del póster, luego se calcula la cantidad horizontal de pósters que caben utilizando el tamaño horizontal de la ventana, e igualmente con el tamaño vertical.

### Problemas encontrados en forma de bugs de GitHub
Ver sección de issues en GitHub.
