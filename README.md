# proyeto-INCOGNITO
Tomalá Milena,
Paladines Mero J,
Santillán Janny,
Bacusoy Maily,
Herrera Lucy,
Aguiar Adubel
-------------------
Tu identidad es privada, tu voz no tiene que serlo.

1. Descripción del proyecto
INCOGNITO es una plataforma web desarrollada con Django que busca ofrecer a los adolescentes un 
espacio digital donde puedan expresarse libremente, compartir experiencias, comunicar sus inquietudes 
y conocer diferentes puntos de vista sin necesidad de revelar su identidad.
 
Durante la adolescencia, muchos jóvenes atraviesan situaciones personales, emocionales, 
familiares o sociales que no siempre se sienten cómodos compartiendo con las personas de su entorno.
El miedo a ser juzgados, recibir críticas, ser rechazados o no sentirse comprendidos puede provocar que
guarden sus pensamientos y preocupaciones.
INCOGNITO surge como una alternativa para romper esas barreras, 
permitiendo que los usuarios tengan una cuenta personal para acceder a la plataforma, 
mientras mantienen su identidad oculta al realizar publicaciones o comentarios.
 
1.1 Problemática que resuelve
La falta de espacios donde los adolescentes puedan expresar sus pensamientos, 
experiencias y preocupaciones sin temor a ser juzgados.
 
El proyecto busca:
 
1. Brindar un espacio de expresión anónima.
2. Facilitar la comunicación entre adolescentes.
3. Permitir compartir experiencias y opiniones personales.
4. Fomentar la empatía y el respeto hacia diferentes perspectivas.
5. Evitar que el miedo a las críticas impida que los jóvenes se expresen.
 
2. Características principales del sitio
   
Autenticación y acceso seguro: Registro e inicio de sesión mediante cuenta personal para controlar el acceso a la plataforma.
Publicaciones y comentarios anónimos: Posibilidad de crear publicaciones y responder con comentarios sin exponer la identidad pública del autor ante otros usuarios.
Exploración de temas y perspectivas: Lectura de experiencias e inquietudes compartidas por la comunidad para fomentar el diálogo y la empatía.
Interacción respetuosa: Enfoque orientado a la expresión libre y constructiva dentro de un entorno digital seguro.

4. Arquitectura Cliente-Servidor
3.1 Explicación de la arquitectura

En la arquitectura Cliente-Servidor, el cliente (el navegador web del usuario) envía peticiones HTTP (como cargar una página, iniciar sesión o publicar un mensaje) y muestra la interfaz resultante. El servidor (aplicación web en Django) procesa esas peticiones, aplica la lógica de negocio y permisos de sesión, consulta o guarda información en la base de datos (BD) y devuelve una respuesta HTML o JSON al navegador.
 
6. Arquitectura MVT (Model-View-Template)


4.1 Explicación y flujo de una petición en MVT

Django utiliza el patrón MVT (Model-View-Template), donde:
El usuario envía una petición desde el navegador hacia una ruta definida en URLs (urls.py).
La Vista (View) recibe la petición, coordina la lógica necesaria y solicita o guarda datos a través del Modelo (Model).
El Modelo (Model) interactúa con la base de datos mediante el ORM de Django.
La Vista (View) pasa el contexto (datos) a una Plantilla (Template) HTML para renderizar la página final y devolverla como respuesta HTTP al navegador.

4.1 Diagrama del patrón MVT


7. Estructura

proyecto-incognito/
├── manage.py
├── README.md
├── incognito_project/      # Configuración principal de Django (settings, urls, wsgi/asgi)
├── core_app/               # Aplicación principal (modelos, vistas, rutas, formularios)
└── templates/              # Plantillas HTML de la interfaz web

8. Propósito del proyecto
   
INCOGNITO un espacio donde las personas pueden encontrar diferentes perspectivas, compartir experiencias y expresarse sin presión.
