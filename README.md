Descripción general
Este proyecto muestra técnicas básicas de reconocimiento de ciberseguridad, como la recopilación pasiva de información, el análisis de exposición y la visualización de infraestructura.
El laboratorio se divide en cuatro secciones:
1. Reconocimiento pasivo con Google Dorks
2. Investigación de exposiciones con la base de datos Google Hacking Database (GHDB)
3. Visualización de infraestructura con Maltego
4. Reflexión sobre consideraciones legales y éticas en el reconocimiento
Todas las actividades se llevaron a cabo con fines educativos utilizando objetivos autorizados, como example.com.

Parte 1: Reconocimiento pasivo con Google Dorks
Objetivo
Comprender cómo se puede descubrir información disponible públicamente utilizando operadores de búsqueda avanzados sin interactuar directamente con el sistema objetivo.

Ejemplos de búsquedas
Dork Qué encontró Riesgo
site:example.com filetype:pdfDocumentos PDF públicos indexados por Google Bajo
filetype:xlsx «lista de empleados»Hojas de cálculo que contienen datos de empleados Medio
intitle:«índice de» «copia de seguridad»Directorios abiertos con archivos de copia de seguridad Alto
inurl:admin loginPortales de inicio de sesión o paneles de administración Medio
«solo uso interno» Documentos etiquetados como internos Medio
filetype:sql «contraseña» Archivos de base de datos que contienen credenciales Alto
site:example.com -www Subdominios de un dominio Bajo
«informe confidencial» filetype:pdf Documentos etiquetados como confidenciales Medio
Las capturas de pantalla de cada búsqueda se incluyen en el repositorio.


Parte 2 – Investigación en GHDB
La base de datos Google Hacking Database (GHDB) es una recopilación de consultas de búsqueda utilizadas por investigadores de seguridad para identificar información expuesta públicamente.

Dork 1
intitle:«index of» «database.sql»
* Busca: directorios abiertos que contienen copias de seguridad de bases de datos
* Exposición detectada: archivos de bases de datos confidenciales
* Categoría: Archivos que contienen información confidencial

Dork 2
inurl:phpMyAdmin/index.php
* Busca: paneles de inicio de sesión de phpMyAdmin
* Exposición detectada: interfaces de administración de bases de datos expuestas
* Categoría: Portales de inicio de sesión

Dork 3
filetype:log «contraseña»
* Busca: archivos de registro que contienen información de credenciales
* Exposición detectada: credenciales filtradas o registros del sistema
* Categoría: Archivos que contienen contraseñas
* 
Parte 3 – Maltego (Mapa visual)

Objetivo
Visualizar cómo se conectan entre sí los componentes de la infraestructura de Internet.

Pasos
1. Creación de un nuevo gráfico en Maltego
2. Añadido el dominio example.com
3. Transformaciones ejecutadas:
    * Dominio → DNS
    * DNS → Dirección IP
    * IP → Ubicación
El gráfico final muestra cómo un dominio se resuelve a través del DNS a su dirección IP y ubicación geográfica.
Se incluye una captura de pantalla del gráfico en este repositorio.


Parte 4 – Reflexión

Reconocimiento pasivo frente a activo
El reconocimiento pasivo recopila información sin interactuar directamente con el objetivo, utilizando fuentes como motores de búsqueda o registros públicos.
El reconocimiento activo implica la interacción directa con el sistema objetivo, como el escaneo de redes o la identificación de puertos abiertos.

Por qué el reconocimiento no autorizado puede ser ilegal
Realizar un reconocimiento sin permiso puede infringir las leyes de ciberseguridad, ya que implica interactuar con sistemas o intentar descubrir vulnerabilidades sin autorización.

Lo que aprendí sobre la divulgación de información
Este laboratorio mostró cómo la información confidencial puede hacerse pública si los sistemas están mal configurados. Los motores de búsqueda pueden indexar documentos, copias de seguridad o archivos de configuración, que los atacantes pueden encontrar utilizando técnicas de reconocimiento.
