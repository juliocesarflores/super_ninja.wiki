1 Introducción
1.1	Propósito
El propósito de este documento es definir el proyecto y especificar los distintos requisitos de un video juego de un corte simple aplicación para promocionarlo.
Gracias a esto, todas las partes del proyecto se conocerán de forma rápida por todos los implicados y podrán detectar fallos e incoherencias en su redacción eliminadas en distintas revisiones del mismo.
Este documento, por lo tanto, está dirigido a los miembros del proyecto, a sus colaboradores y al cliente. 
1.2	Alcance
El video juego tendrá por nombre “súper ninja contra fantasmas” la trama de video juego tiene como protagonista a un ninja, que debe enfrentarse al fantasma en su trayecto. Si  le toca  o se agota su vida, Game Over o fin del juego.
1.3	Personal involucrado
Nombre	Joel Sopanta Quispe
Rol	Programador, desarrollador
Categoría profesional:	Estudiante
Responsabilidades	Programar video juego, pruebas 
Información de contacto	Joelsopantaq@gmail.com
Aprobación	

1.4	Definiciones, acrónimos y abreviaturas
•	Java netbeans: es un lenguaje de programación para realizar distintas aplicaciones portables o páginas web y crear interfaces  más dinámicas e interactivas.
•	Game Over: Esta expresión se asocia al final de la pantalla en la jerga de los videos juegos.
1.5	Referencias
Referencia	Titulo	Ruta	Fecha	Autor
#1 	Súper ninja 		24/0472017	Joel Sopanta Quispe
				

1.6	Resumen
En los siguientes apartados se van  a describir los requisitos y características del proyecto súper ninja contra fantasmas así como restricciones.
De esta forma se conseguirá obtener un video juego funcional con la tecnología java.
Todas las características que definen los contenidos descritos anteriormente se explican más ampliamente en apartados posteriores organizados primero en temas más generales descripción y funcionalidad del producto. Tras esto aparece un estudio más técnico donde se describen los requisitos funcionales, no funcionales y otros requisitos a tener en cuenta.






2	Descripción general
2.1	Perspectiva del producto
 El producto es formado  por varias partes a desarrollar de forma paralela: videojuego.
El juego al ser una aplicación simplemente  necesitara  de una instalación por parte del usuario en cualquier pc portátil o pc.

2.2	Funcionalidad del producto
El video juego tratara de un personaje, controlado por el usuario, que tendrá que avanzar y escapar de un peligro que tendrá justo delante de él que interactuara al ver al personaje.
Para poder sobrevivir y llegar a la meta con vida tendrá que saltar obstáculos matar fantasmas y recolectar esferas logo en total son  7 esferas.
 Los controles  se limitaran a mover al personaje izquierda o derecha  mediante las teclas direccionales del teclado y atacar con las letras X, D, Z y C.
En cada fase a medida que avanza el personaje el escenario cambiara  su aspecto, y también el enemigo que ataca cambiara aleatoriamente en gran variedad, dando así la variedad al juego.

2.3	Características de los usuarios
Tipo de usuario	Cualquiera, preferentemente infantil
Formación	Básica
Habilidades	Mejorar las flechas del teclado y teclas alfanuméricas
Actividades	Si preferencia
2.4	Restricciones
Restricciones a tener en cuenta para un correcto  desarrollo del sistema:
•	El código del juego será exclusivamente java netbeans y sus librerías necesarias.
•	Compatibilidad con java necesariamente.
2.5	Suposiciones y dependencias
  Existen varios factores que pueden afectar a los requisitos ante  su modificación.
•	La probabilidad de problemas de compatibilidad y actualizaciones en java pueden afectar a la restricción del correcto funcionamiento en los sistemas operativos más comunes que pueden surgir. 
2.6	Evolución previsible del sistema
Con vistas al desarrollo del proyecto  y su aceptación por parte del público se tendrán en cuenta las siguientes actualizaciones y mejoras.
•	Ampliación de pantallas de juego.
•	Posibilidad de guardar partida para mejorar la experiencia.
•	Crear una versión para dispositivos móviles


3	Requisitos específicos
3.1	Requisitos comunes de los interfaces
Descripción detallada de todas las entradas y salidas del sistema de software.
3.1.1	Interfaces de usuario
Número de requisito	#1

Nombre de requisito	Juego divertido y corto
Tipo	Requisito	
Fuente del requisito	
Prioridad del requisito	alta		
El juego desarrollado debe llamar la atención de los usuarios para que tengan el deseo de jugarlo. Para ello, y como es la primera vez que nos encargamos de la tarea de la creación de un videojuego, se decide que sea simple y corto, para facilitar que la experiencia del jugador al jugar una partida sea más intensa y se pueda conseguir el resultado  deseado. Los juegos simples suelen ser más divertidos.

Diseño del videojuego:
•	Pantalla de inicio con el título del juego  y una imagen principal pantalla completa y dentro de ellas las opciones de escoger el personaje para el juego.
•	Enemigo/ peligro, puede cambiar según el escenario de la fase. Especialmente las fantasmas no mueren cuando si les ataca, tenemos distintos tipos de criaturas.
•	Escenario: será horizontal y se moverá de manera que avance el personaje del juego.
•	Fondo: cambiara a cada fase su aspecto.

Número de requisito	#2

Nombre de requisito	Controles sencillos 
Tipo	Requisito	
Fuente del requisito	
Prioridad del requisito	Esencial		

Los controles del juego deben ser sencillos y los botones que debe tocar el usuario deben ser los menores posibles, además de estar fácilmente localizables y que sean cómodos de utiliza.
     
         Controles del juego:
•	Iniciar juego: con la tecla enter.
•	Mover al personaje: con las teclas direccionales. Ezquierda y  derecha
•	Saltar: con la barra espaciadora.
•	Atacar: con las teclas Z ,D, X,C.











