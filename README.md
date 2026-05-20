# Arreglos: Búsqueda Lineal y Prevención de Buffer Overflow

Este repositorio contiene el código y la documentación de la guía práctica sobre operaciones avanzadas e integridad de datos. El proyecto se enfoca en el desarrollo de programas en C++ implementando algoritmos de búsqueda y aplicando buenas prácticas de gestión de memoria.

## 🎓 Contexto Académico
* **Universidad:** Universidad Técnica de Ambato (UTA).
* **Facultad:** Facultad de Ingeniería en Sistemas Electrónica e Industrial (FISEI).
* **Asignatura:** Algoritmos y Lógica de Programación.
* **Docentes:** Ing. José Rubén Caiza / Villacres Toalombo Josué Alejandro.
* **Autores:** Guaman Chanahuano Hamilton Alexander, Monar Parco Jhair Alexander, Muyulema Moyolema Mateo Alexander.

## 🚀 Objetivos del Proyecto
* Desarrollar la lógica de búsqueda lineal utilizando arreglos paralelos para emparejar nombres y precios de productos.
* Aplicar la sentencia `break` para optimizar la búsqueda y manejar excepciones cuando un elemento no existe en el catálogo.
* Prevenir el desbordamiento de memoria (buffer overflow) validando correctamente los límites de un arreglo al iterar con un ciclo `for`.

## 💻 Ejercicios Implementados

### Ejercicio 1: Búsqueda Lineal de Productos
Sistema de búsqueda para el inventario fijo de una tienda de tecnología.
* **Estructura:** Utiliza dos arreglos paralelos; uno almacena los nombres de los productos (Teclado, Mouse, Monitor, Audífonos, Webcam) y el otro sus respectivos precios.
* **Funcionamiento:** Solicita al usuario ingresar el nombre del artículo. Utiliza una bandera lógica (`encontrado`) para identificar coincidencias exactas.
* **Optimización:** Emplea la instrucción `break` para detener el recorrido del arreglo inmediatamente después de encontrar el producto, mostrando su nombre y precio. Si el bucle termina sin coincidencias, imprime un mensaje de error.

### Ejercicio 2: Prevención de Buffer Overflow
Programa diseñado para recorrer e imprimir elementos garantizando la seguridad de la memoria.
* **Estructura:** Itera sobre un arreglo numérico estático de 6 enteros.
* **Funcionamiento:** Demuestra la importancia de configurar la condición de límite del ciclo `for` de manera estricta (iniciando en el índice 0 y terminando antes del tamaño total del arreglo).
* **Seguridad:** Evita que el iterador acceda a posiciones de memoria no asignadas, previniendo fallos críticos en tiempo de ejecución o comportamientos indefinidos del sistema.

## 🛠️ Tecnologías Utilizadas
* **Lenguaje:** C++.
* **Diseño Lógico:** PSeInt (Pseudocódigo y Diagramas de Flujo).
* **Herramientas:** Compilador g++ / Entornos como Visual Studio Code.

## 📌 Conclusiones
La implementación confirmó que el uso de `break` en algoritmos de búsqueda lineal mejora notablemente la eficiencia del proceso al evitar iteraciones innecesarias. Asimismo, la práctica evidenció que validar de forma rigurosa los límites al recorrer arreglos es un pilar fundamental para mantener la integridad de los datos y evitar vulnerabilidades de acceso a memoria (buffer overflow).
