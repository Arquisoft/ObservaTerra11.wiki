Para identificar los escenarios de calidad se seguirá la siguiente estructura:

•	Fuente del estímulo: quien quiere realizar algo.
•	Estímulo: lo que se quiere llevar a cabo.
•	Entorno: condiciones dentro de las cuales se presenta el estímulo.
•	Artefacto: parte del sistema que recibe el estímulo.
•	Respuesta: actividad que ocurre luego de la llegada del estímulo.
•	Medida de la Respuesta: criterio para testear el requerimiento.


Escenario de flexibilidad:
	
	“El contratista desea hacer unas modificaciones en el sistema antes de su versión final”

•	Fuente: Contratista
•	Estímulo: Modificaciones en el proyecto
•	Entorno: Sistema casi finalizado (aun en tiempo de diseño)
•	Artefacto: Código
•	Respuesta: Cambios realizados sin excesiva dificultad y sin efectos secundarios
•	Medida de la Respuesta: Los cambios deben hacerse en el menor tiempo posible

Escenario de Accesibilidad:
	
	“Usuarios de diferentes países acceden al sistema los cuales deberán adaptar su idioma”

•	Fuente: Usuario
•	Estímulo: Establecer el idioma para el mayor número de países
•	Entorno: Sistema finalizado y operativo
•	Artefacto: Idioma del sistema
•	Respuesta: Presentar el sistema al usuario con el idioma escogido
•	Medida de la Respuesta: El cambio de idioma debe hacerse de forma correcta y sin afectar al propio funcionamiento


Escenario de Usabilidad:
	
	“Usuarios novatos usan por primera vez el sistema”

•	Fuente: Usuario
•	Estímulo: Usar el sistema
•	Entorno: Sistema finalizado y operativo
•	Artefacto: Sistema
•	Respuesta: El sistema presentará un estructura simple y fácil de utilizar
•	Medida de la Respuesta: El usuario debe aprender a utilizar el sistema en el menor tiempo posible

Escenario de Integridad:
	
	“Usuarios no privilegiados intentan modificar la base de datos”

•	Fuente: Usuarios no privilegiados
•	Estímulo: Intentar modificar la base de datos
•	Entorno: Sistema finalizado y operativo
•	Artefacto: Base de datos
•	Respuesta: El sistema negará dicha operación indicando el motivo
•	Medida de la Respuesta: El usuario no debe de haber podido realizar los cambios que quería efectuar


Escenario de Fiabilidad:
	
	“Usuarios realizan cualquier operación (siempre que estén autorizados) del sistema”

•	Fuente: Usuario
•	Estímulo: Realizar una operación
•	Entorno: Sistema finalizado y operativo
•	Artefacto: Sistema
•	Respuesta: El sistema realizará la operación de una manera rápida y sin fallos
•	Medida de la Respuesta: El usuario no debe abandonar el sistema debido a un largo tiempo de espera


Escenario de Disponibilidad:
	
	El sistema deberá facilitar una alta disponibilidad, el portal será accesible el 90% del tiempo, en alguna de esas ocasiones la pagina no sera visible y en otras el servicio será denegado al usuario, pidiendole que trate de acceder de nuevo mas tarde.

•	Fuente: Usuarios
•	Estímulo: Interaccionar en la página
•	Entorno: El portal es accesible en ese momento
•	Artefacto: Sistema
•	Respuesta: Visualizacion e interaccion con el portal o denagación de servicio
•	Medida de la Respuesta: Tratar de denegar el servicio del Sistema el menor tiempo posible.

