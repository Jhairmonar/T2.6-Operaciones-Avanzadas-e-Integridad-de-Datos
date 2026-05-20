# [cite_start]Arreglos: Búsqueda Lineal y Prevención de Buffer Overflow [cite: 8]

[cite_start]Este repositorio contiene el código y la documentación de la guía práctica sobre operaciones avanzadas e integridad de datos[cite: 6, 10, 11]. [cite_start]El proyecto se enfoca en el desarrollo de programas en C++ implementando algoritmos de búsqueda y aplicando buenas prácticas de gestión de memoria[cite: 15, 178].

## 🎓 Contexto Académico
* [cite_start]**Universidad:** Universidad Técnica de Ambato (UTA)[cite: 3].
* [cite_start]**Facultad:** Facultad de Ingeniería en Sistemas Electrónica e Industrial (FISEI)[cite: 4].
* [cite_start]**Asignatura:** Algoritmos y Lógica de Programación[cite: 8].
* **Docentes:** Ing. [cite_start]José Rubén Caiza / Villacres Toalombo Josué Alejandro[cite: 8].
* [cite_start]**Autores:** Guaman Chanahuano Hamilton Alexander, Monar Parco Jhair Alexander, Muyulema Moyolema Mateo Alexander[cite: 8].

## 🚀 Objetivos del Proyecto
* [cite_start]Desarrollar la lógica de búsqueda lineal utilizando arreglos paralelos para emparejar nombres y precios de productos[cite: 17].
* [cite_start]Aplicar la sentencia `break` para optimizar la búsqueda y manejar excepciones cuando un elemento no existe en el catálogo[cite: 18].
* [cite_start]Prevenir el desbordamiento de memoria (buffer overflow) validando correctamente los límites de un arreglo al iterar con un ciclo `for`[cite: 19].

## 💻 Ejercicios Implementados

### [cite_start]Ejercicio 1: Búsqueda Lineal de Productos [cite: 25]
[cite_start]Sistema de búsqueda para el inventario fijo de una tienda de tecnología[cite: 42].
* [cite_start]**Estructura:** Utiliza dos arreglos paralelos; uno almacena los nombres de los productos (Teclado, Mouse, Monitor, Audífonos, Webcam) y el otro sus respectivos precios[cite: 52, 53].
* [cite_start]**Funcionamiento:** Solicita al usuario ingresar el nombre del artículo[cite: 36]. [cite_start]Utiliza una bandera lógica (`encontrado`) para identificar coincidencias exactas[cite: 59].
* [cite_start]**Optimización:** Emplea la instrucción `break` para detener el recorrido del arreglo inmediatamente después de encontrar el producto, mostrando su nombre y precio[cite: 39, 61]. [cite_start]Si el bucle termina sin coincidencias, imprime un mensaje de error[cite: 62].

### [cite_start]Ejercicio 2: Prevención de Buffer Overflow [cite: 214]
[cite_start]Programa diseñado para recorrer e imprimir elementos garantizando la seguridad de la memoria[cite: 215].
* [cite_start]**Estructura:** Itera sobre un arreglo numérico estático de 6 enteros[cite: 217].
* [cite_start]**Funcionamiento:** Demuestra la importancia de configurar la condición de límite del ciclo `for` de manera estricta (iniciando en el índice 0 y terminando antes del tamaño total del arreglo)[cite: 224, 237].
* [cite_start]**Seguridad:** Evita que el iterador acceda a posiciones de memoria no asignadas, previniendo fallos críticos en tiempo de ejecución o comportamientos indefinidos del sistema[cite: 230, 319].

## 🛠️ Tecnologías Utilizadas
* [cite_start]**Lenguaje:** C++[cite: 178].
* [cite_start]**Diseño Lógico:** PSeInt (Pseudocódigo y Diagramas de Flujo)[cite: 81, 128].
* [cite_start]**Herramientas:** Compilador g++ / Entornos como Visual Studio Code[cite: 301, 302].

## 📌 Conclusiones
[cite_start]La implementación confirmó que el uso de `break` en algoritmos de búsqueda lineal mejora notablemente la eficiencia del proceso al evitar iteraciones innecesarias[cite: 339]. [cite_start]Asimismo, la práctica evidenció que validar de forma rigurosa los límites al recorrer arreglos es un pilar fundamental para mantener la integridad de los datos y evitar vulnerabilidades de acceso a memoria (buffer overflow)[cite: 340].
