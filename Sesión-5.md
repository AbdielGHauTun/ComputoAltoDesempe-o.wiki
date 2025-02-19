Implementación de servidores web.
Configuración de red y conexión entre equipos.
Creación de queries y pruebas de rendimiento en bases de datos pesadas.


En esta sesión, avanzamos con la implementación de la infraestructura como código utilizando Terraform y Vagrant, además de realizar pruebas de estrés con Sysbench. Se configurará un cluster de 3 nodos con Docker y GaleraDB, evaluando su rendimiento con diferentes configuraciones.

Infraestructura como Código (IaC)
Para la gestión y automatización de la infraestructura, utilizamos:

Vagrant: Herramienta para la creación y configuración de entornos virtualizados.
Terraform: Define y despliega la infraestructura de manera declarativa.
Pulumi: Permite definir la infraestructura utilizando Python.
Modificaciones en la Configuración:

Cambio del sistema base de Ubuntu a Debian en docker_image.
Implementación de un cluster de 3 nodos con GaleraDB para pruebas de rendimiento.
Fases de Prueba y Evaluación de Rendimiento
Las pruebas de estrés se realizarán en dos etapas:

Prueba con 2 nodos: Se ejecutará Sysbench para medir el rendimiento en esta configuración inicial.
Prueba con 3 nodos: Se analizará la mejora del rendimiento al agregar un tercer nodo al cluster.
Ejecución de Pruebas con Sysbench
Se realizarán dos sets de pruebas, utilizando 1 core y 2 cores.
Se medirá el número de transacciones soportadas en un período de 1 minuto para cada set.
Resultados y Reporte
Se documentarán los resultados de cada fase de prueba, comparando el rendimiento con 2 y 3 nodos.


