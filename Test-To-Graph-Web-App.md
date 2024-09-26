# Introducción
El procesamiento de lenguaje natural (NLP) es un área emergente que utiliza herramientas
computacionales para interpretar, analizar y representar el lenguaje humano. Este
proyecto se enfoca en aplicar estas técnicas para la visualización gráfica de textos
utilizando la librería text2graphapi en una aplicación web desarrollada con Flask.
Este informe describe la implementación de un proyecto basado en la librería
text2graphapi, que genera visualizaciones gráficas de un texto proporcionado por el
usuario. El objetivo es proporcionar una herramienta interactiva que permita visualizar las
conexiones semánticas dentro de un texto, facilitando su análisis.
# Objetivos
1. Aplicar técnicas de procesamiento de lenguaje natural para la visualización de
textos.
2. Desarrollar una aplicación web con Flask que permita a los usuarios ingresar textos
y visualizar las relaciones semánticas generadas.
3. Utilizar la librería text2graphapi para convertir el texto ingresado en un grafo visual
que represente las conexiones conceptuales y estructurales del contenido.
# Descripción del Proyecto
El proyecto se basa en el uso de la librería text2graphapi, que permite la creación de
visualizaciones gráficas a partir de textos. Se construyó una aplicación web utilizando Flask,
un framework ligero y seguro en Python que facilita la creación de aplicaciones web
sencillas y eficientes.
La aplicación permite a los usuarios ingresar cualquier tipo de texto, aplicar tratamientos y
configuraciones para finalmente visualizar las relaciones semánticas a través de un grafo
interactivo. Este grafo se genera procesando el texto mediante técnicas de procesamiento
de lenguaje natural (NLP) y transformándolo en nodos y conexiones que representan
conceptos clave y sus relaciones.
Dentro del resultado otorgado al usuario se permite visualizar el texto después de del pre
procesamiento aplicado, la imagen del gráfico generado, el gráfico en texto plano y un
script en python para generar el mismo gráfico desde un compilador.
Herramientas y Tecnologías Utilizadas
● Python: Lenguaje principal de programación utilizado para el procesamiento del
lenguaje natural y aplicaciones web.
● text2graphapi: Librería utilizada para transformar el texto en gráficos interactivos.
● Flask: Framework web en Python para la creación de la interfaz de usuario.
● HTML/CSS/JavaScript: Tecnologías de frontend utilizadas para construir la interfaz
web y hacerla interactiva.
● Jinja2: Motor de plantillas de Flask para generar el contenido dinámico en las
páginas web.
● NetworkX: es una herramienta versátil para la creación, manipulación y análisis de
grafos y redes complejas.
● Matplotlib: utilizada para crear gráficos y visualizaciones de datos en 2D de manera
sencilla y personalizable.
# Desarrollo de la Aplicación Web
Reestructura de código fuente de la librería
Durante el desarrollo del proyecto, se realizaron modificaciones importantes al código
fuente de la librería text2graphapi para optimizar el proceso de visualización gráfica. Estas
modificaciones incluyeron la creación de un motor de graficación personalizado utilizando
matplotlib, con el fin de generar visualizaciones más detalladas y personalizables.
Además, se modificó la metadata asociada a cada tipo de gráfica para mejorar la
exportación de los nodos y las conexiones semánticas entre ellos. Esta personalización
permitió que los grafos generados no solo fueran más adecuados para el análisis
semántico, sino también más fácilmente exportables para su uso posterior en otros
análisis o presentaciones.
Por esta razón el proyecto utiliza un capa personalizada de la librería
(https://github.com/diegoavendano1998/text2graphapi) y el detalle de los cambios estan
documentados en el siguiente PR hacia el proyecto en Github:
https://github.com/PLN-disca-iimas/text2graphapi/pull/1
Análisis del Stack Tecnológico
Antes de comenzar con el desarrollo, se realizó un análisis detallado para definir el stack
tecnológico más adecuado para este proyecto. El objetivo era seleccionar tecnologías que
permitieran un desarrollo ágil, eficiente y que fueran compatibles con las funcionalidades
requeridas, como el procesamiento de lenguaje natural y la visualización de grafos.
3
Tecnologías Seleccionadas
Python: Elegido como el lenguaje principal por su amplia disponibilidad de librerías para
procesamiento de lenguaje natural, visualización de gráficos y manejo de datos. Además,
Python ofrece una sintaxis clara y soporte extenso en la comunidad.
Flask: Se eligió como framework web debido a su simplicidad, flexibilidad y bajo consumo
de recursos. Flask es ideal para aplicaciones ligeras y es fácilmente integrable con otras
librerías de Python.
Matplotlib: Utilizado para personalizar y mejorar la calidad de las visualizaciones gráficas.
Esta librería de visualización es muy versátil y proporciona un control granular sobre el
diseño de los gráficos generados.
HTML/CSS/JavaScript: Tecnologías básicas del frontend para crear la interfaz de usuario y
manejar la interacción con los grafos generados. El uso de estas tecnologías garantiza que
la aplicación sea interactiva y fácilmente navegable.
Beneficios del Stack Tecnológico
Escalabilidad: El uso de Flask permite que la aplicación crezca de manera eficiente,
agregando más características y funcionalidades según sea necesario, sin necesidad de un
framework web más complejo.
Interoperabilidad: Python y sus librerías, como text2graphapi y matplotlib, ofrecen una
integración sencilla entre análisis de texto y visualización de datos, optimizando el flujo
entre backend y frontend.
Facilidad de desarrollo: Python y Flask proporcionan una curva de aprendizaje baja,
permitiendo implementar características con rapidez y realizar ajustes inmediatos durante
el desarrollo.
Personalización gráfica: El uso de matplotlib para la creación de gráficos personalizados
permitió una mayor flexibilidad en las visualizaciones, mejorando la experiencia del
usuario al interactuar con los grafos generados.
Este análisis inicial permitió seleccionar un conjunto de tecnologías robustas y flexibles,
optimizando tanto el desarrollo como el rendimiento del proyecto final.
Estructura del Proyecto
El proyecto sigue una arquitectura basada en el patrón Model-View-Controller (MVC), lo
que facilita la separación de responsabilidades y el mantenimiento. A continuación, se
detalla la arquitectura utilizada para los componentes principales:
4
REST API
La aplicación expone varios endpoints para la generación y visualización de gráficos,
permitiendo a los usuarios interactuar con el backend a través de una REST API. Los
principales puntos de acceso son:
● /test/ (GET): Retorna el resultado del método get_testdesde el servicio
GraphTextService.
● /generate-graph/ (POST): Genera un grafo a partir de los datos ingresados en un
formulario o archivo.
● /graph-plot/<docname>/ (GET): Renderiza el gráfico generado previamente.
Servicios
● GraphTextService (ubicado en src/services/graph_text_service.py): Contiene la
lógica de negocio principal. Se encarga de procesar el texto ingresado por el usuario
y generar el grafo correspondiente utilizando las funciones de NLP y la librería
networkx.
Repositorios
El proyecto organiza la lógica de conexión con las API en una capa separada de
conectores, lo que facilita la integración con servicios externos.
● Text2GraphApiconnector (src/connectors/text_2_graph_api.py): Es responsable de
comunicarse con la API "Text to Graph" para procesar el texto y generar un grafo de
co-ocurrencia de palabras. Este conector abstrae la interacción con la API externa,
asegurando que la lógica de generación de grafos esté desacoplada del resto del
sistema.
Managers
● PlotManager y FileManager (en src/managers/): Son responsables de gestionar la
creación y manipulación de gráficos, así como la administración de archivos
relacionados con el contenido generado. PlotManagerutiliza matplotlibpara
renderizar los grafos, mientras que FileManagerse encarga de la exportación y
almacenamiento de archivos asociados.
Modelos
● base_graph.py y plot_options.py (en src/models/): Definen las estructuras de datos
utilizadas por la aplicación para representar grafos y las opciones de visualización.
5
Esto permite una definición clara y escalable de las entidades que maneja el
sistema.
Archivos Estáticos
● static/: Contiene los recursos estáticos del proyecto como archivos CSS, JavaScript y
las imágenes necesarias para la interfaz gráfica. Estos archivos aseguran que la
aplicación tenga una interfaz de usuario limpia e interactiva, mejorando la
experiencia del usuario al interactuar con los grafos.
Esta estructura asegura que el proyecto esté bien organizado, escalable y fácil de
mantener, separando la lógica de negocio (servicios), la interacción con APIs externas
(conectores) y la representación visual (managers y modelos).
# Resultados
Se logró desarrollar una aplicación web funcional que permite a los usuarios generar
gráficos interactivos a partir de un texto ingresado. La librería text2graphapi demostró ser
eficaz para representar visualmente las conexiones semánticas en los textos.
Los usuarios pueden interactuar con los grafos generados para explorar la estructura de
un texto, lo que facilita el análisis de su contenido. Esta herramienta es útil en contextos
educativos, análisis de discurso, procesamiento de grandes volúmenes de texto, y para
cualquier usuario que desee visualizar las relaciones conceptuales dentro de un texto.
1. Ingresar el texto y configurar el gráfico de salida

Consideraciones:
● Las opciones de tipo de gráfico están definidas en base a los gráficos disponibles de
la librería
● Para el tipo de grafico Heterogénea se puede seleccionar mas de 1 archivo
● Al no seleccionar opciones para el gráfico de salida el motor de graficación
determinara los valores óptimos en base al grafo generado
2. Visualización de resultados
Texto después del preprocesamiento
7
Imagen gráfica
Grafo en texto plano
Script para regeneración del grafo
Botones de descarga
8
# Conclusiones
Este proyecto de servicio social demostró la viabilidad de utilizar herramientas de
procesamiento de lenguaje natural para generar visualizaciones gráficas de textos. La
implementación de una aplicación web basada en Flask permitió crear una plataforma
accesible y fácil de usar para cualquier persona interesada en explorar la estructura
semántica de los textos.
Además, las modificaciones realizadas a la librería text2graphapi no solo potenciaron su
capacidad para la creación de grafos semánticos, sino que también permitieron explotar su
funcionalidad para ofrecer una plataforma interactiva y dinámica que simplifica el análisis
de conexiones entre conceptos textuales.
Siguientes pasos
Optimizar el procesamiento de textos más largos para mejorar la velocidad de generación
de los grafos.
Implementar funcionalidades adicionales, como la posibilidad de personalizar los gráficos o
exportarlos.
Integrar modelos de NLP más avanzados que ofrezcan análisis más profundos de las
relaciones entre conceptos.
Referencias
Librería networkx: https://pypi.org/project/networkx/
Librería text2graphapi: https://pypi.org/project/text2graphapi/
Repositorio del Proyecto: https://github.com/diegoavendano1998/Text-To-Graph-Web-App