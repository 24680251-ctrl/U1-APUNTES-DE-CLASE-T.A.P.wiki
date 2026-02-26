### UNIDAD I. INTERFAZ GRÁFICA DE USUARIO
## Introducción

La Interfaz Gráfica de Usuario (GUI, Graphical User Interface) es el medio mediante el cual una persona interactúa con un sistema informático a través de elementos visuales como ventanas, botones, menús e iconos. Su objetivo principal es facilitar la comunicación entre el usuario y la computadora, permitiendo ejecutar acciones sin necesidad de utilizar únicamente comandos de texto.

Las interfaces gráficas surgieron como una evolución de las interfaces de línea de comandos (CLI), buscando mejorar la usabilidad, accesibilidad y eficiencia en la interacción humano-computadora.

## 1.1 Creación de interfaz gráfica para usuarios

La creación de una interfaz gráfica implica diseñar y programar los elementos visuales que permitirán la interacción del usuario con una aplicación.

🔹 Diseño conceptual

Antes de programar, se deben definir:

Objetivo del sistema

Tipo de usuario (experto, principiante, técnico, público general)

Funcionalidades principales

Flujo de navegación

Esta etapa incluye la elaboración de bocetos (wireframes) y prototipos.

🔹 Principios de diseño

Una GUI eficiente debe cumplir principios como:

Usabilidad: facilidad de aprendizaje y uso.

Consistencia: comportamiento uniforme de los elementos.

Retroalimentación: el sistema debe responder a las acciones del usuario.

Accesibilidad: permitir el uso por personas con distintas capacidades.

🔹 Componentes estructurales

Una interfaz gráfica generalmente está compuesta por:

Ventanas

Paneles

Contenedores

Controles interactivos

🔹 Herramientas y tecnologías

La creación de interfaces puede realizarse mediante frameworks y bibliotecas como:

Tkinter

PyQt

JavaFX

Flet

Cada herramienta ofrece componentes visuales predefinidos y sistemas de gestión de eventos.

## 1.2 Tipos de eventos

En una interfaz gráfica, un evento es cualquier acción que ocurre dentro del sistema y que requiere una respuesta.

Los eventos pueden clasificarse en:

🔹 Eventos del mouse

Clic izquierdo

Clic derecho

Doble clic

Movimiento del cursor

Arrastre

🔹 Eventos del teclado

Pulsación de tecla

Combinaciones de teclas

Entrada de texto

🔹 Eventos del sistema

Apertura o cierre de ventana

Cambio de tamaño

Minimización o maximización

🔹 Eventos de componentes

Selección de un elemento en una lista

Cambio de valor en un campo de texto

Activación de un botón

Los sistemas GUI funcionan bajo un modelo orientado a eventos, donde el programa permanece en espera hasta que ocurre una acción del usuario.

## 1.3 Manejo de eventos

El manejo de eventos consiste en definir qué acción realizará el sistema cuando ocurra un evento específico.

🔹 Modelo orientado a eventos

En este modelo:

El sistema detecta un evento.

Se genera una señal o notificación.

Se ejecuta una función asociada (event handler).

Este mecanismo se basa en el patrón de diseño conocido como “observador”.

🔹 Funciones controladoras

Un controlador de evento es una función o método que contiene la lógica de respuesta. Por ejemplo:

Validar datos ingresados.

Mostrar un mensaje.

Actualizar información en pantalla.

Ejecutar un cálculo.

🔹 Enlace de eventos

El enlace (binding) conecta un evento con una función específica.

Ejemplo conceptual:

Botón → Evento clic → Función guardar()

El manejo adecuado de eventos es fundamental para garantizar interactividad y experiencia de usuario fluida.

## TRABAJO EN CLASE CHAT INTERACTIVO DESARROLLADO
Aplicación donde el usuario ingresa su nombre y el sistema genera un mensaje de bienvenida mediante eventos.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/07c01fc1-a2a6-4347-8cd6-e45ecabb5917" />


CALCULADORA CON MANEJO DE EVENTOS
Cada botón ejecuta un evento de clic que actualiza dinámicamente el contenido en pantalla.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/1a4f7702-acc5-4dee-8d1d-bd547fe15688" />


## 1.4 Manejo de componentes gráficos de control

Los componentes gráficos de control son elementos interactivos que permiten al usuario introducir datos o ejecutar acciones.

🔹 Tipos de componentes

Botones

Campos de texto

Etiquetas

Casillas de verificación

Botones de opción

Listas desplegables

Barras de desplazamiento

🔹 Propiedades de los componentes

Cada componente posee atributos configurables:

Tamaño

Posición

Color

Texto

Estado (activo, deshabilitado)

🔹 Gestión de estado

El manejo de componentes implica:

Obtener valores ingresados por el usuario.

Validar entradas.

Actualizar contenido dinámicamente.

Habilitar o deshabilitar controles según condiciones.

🔹 Organización mediante contenedores

Los componentes suelen organizarse dentro de:

Paneles

Marcos

Diseños de rejilla (Grid Layout)

Diseños de flujo (Flow Layout)

Una correcta organización mejora la claridad visual y la experiencia de uso.

## FORMULARIO DE REGISTRO CON COMPONENTES GRÁFICOS
Interfaz que integra campos de texto, listas desplegables y botones de opción para capturar información del usuario.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/f8d095fc-9ca6-4f10-8584-8b1a81c7c3de" />


## Conclusión

La interfaz gráfica de usuario representa un elemento fundamental en el desarrollo de software moderno. Su diseño y correcta implementación determinan la facilidad de uso y la eficiencia del sistema. Comprender la creación de interfaces, los tipos de eventos, su manejo y la administración de componentes gráficos permite desarrollar aplicaciones interactivas, funcionales y orientadas al usuario.

## Bibliografías
- Unknown. (s. f.). 1.1 Creación de interfaz gráfica para usuarios. https://topicosavanzadosdprogramacion.blogspot.com/p/la-interfaz-grafica-de-usuario-conocida.html

- De Educación y Fp, M. (s. f.). 3.2.3.- Tipos de eventos. | PROG10 CONTENIDOS. https://sarreplec.caib.es/pluginfile.php/11696/mod_resource/content/2/323_tipos_de_eventos.html

- Unknown. (2017, 14 febrero). 1.4 Manejo de componentes gráficos de Control. https://erickprogrmacion.blogspot.com/2017/02/14-manejo-de-componentes-graficos-de.html
