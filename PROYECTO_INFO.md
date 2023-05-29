# PROYECTO_INFO

## El proyecto realizado está conformado por tres partes fundamentales:

1. Lectura de ficheros, almacenaje de datos y escritura de archivos.
2. Manipulación de los datos almacenados para realizar funciones.
3. Un menú por el que el usuario ingresa ciertas variables para cada opción.

***
## Lectura y escritura de archivos.

#### Para este bloque se hizo uso de una cabecera personalizada llamada "funciones.h", que aglomera las funciones que fueron utilizadas para este propósito. Las funciones son:

1. lectura: Depende de dos variables, una cadena de caracteres que corresponde al archivo que es suministrado y un entero que sirve para realizar una copia de este archivo en uno auxiliar. Esta función entrega un entero, siendo este el número de filas del archivo leído.

2. mostrar_doc: Depende de una variable que es un booleano, sirve para mostrar el archivo auxiliar en pantalla si el booleano toma el valor 0 (false) o mostrar el archivo sustituto si es que se ha elegido la opción de editar, el booleano en este caso toma el valor 1 (true).

3. seleccion_dato: Esta función almacena el archivo por filas, gracias a esto se puede identificar el tipo de separador del archivo y el número de columnas que tiene al determinar cuántos separadores se encuentran en una fila mediante una variable "pos".
La variable más importante de esta función es el carácter "decimal", ya que si el separador decimal es "," mientras que el separador del propio archivo es ";" o "\t", entonces el dato es almacenado localizando las posiciones de los separadores anterior y posterior del dato en la cadena de caracteres. Sin embargo, si tanto el separador decimal como el separador del archivo son ambos el carácter ",", se hace uso de un vector que guarda las posiciones de los separadores del archivo, sabiendo que cuando la variable "pos" toma valores impares, entonces se tratará de un separador y no de un separador decimal. Por ejemplo:

fila,"111,111","222,222","333,333"... En este caso, para el separador del archivo, la variable "pos" tomará los valores: 1,3,5,etc.

El propósito principal de esta función es almacenar el dato de una fila y columna en específico. También depende de variables como "fila_fecha" que sera la que separe las filas anteriores (títulos y demás) de las posteriores (filas de datos con título en la primera columna), "eleccion", que permitirá elegir entre mostrar o sustituir un dato del fichero (Existe una tercera opción que solo será utilizada en el almacenaje de filas enteras o columnas enteras de datos en un fichero para su uso en las funciones estadísticas), una cadena de caracteres "texto_sust" que será el nuevo texto por el que se quiera sustituir un dato, y por último un booleano que servirá para, una vez realizada una sustitución, tener como archivo de lectura y de referencia este archivo sustituto si se quieren realizar más sustituciones. Al igual que la función "lectura", entrega un entero que corresponde con el número de columnas que hay en el archivo original.

4. desicion: Almacena en un archivo llamado "archivo_vectores", para su posterior uso en las funciones estadísticas, una columna entera o una fila entera de datos. Hace uso de los enteros entregados por las funciones "lectura" y "seleccion_dato". Esta función puede producir fallos cuando se trata del archivo "generacion_por_tecnologias_21_22_puntos_simplificado", sin embargo, para los otros modelos de archivos suministrados en moodle, funciona sin mayor problema. 

5. sustitución: Depende de de las variables "texto", que es es la fila de texto en la que se realizará la sustitución, "texto_sust", que es el texto nuevo que será implementado (deberá tener un separador de archivo al inicio y al final del texto), "columna", que será la posición del texto sustituir, "separador", que es el tipo de separador del archivo , "fila_dest", que será la fila donde se realiza la sustitución, y un booleano que permite realizar continuas sustituciones al leer el archivo con la primera sustitución. Esta función solo funciona si el separador decimal y el separador del propio fichero no son ambos el caracter ','. 