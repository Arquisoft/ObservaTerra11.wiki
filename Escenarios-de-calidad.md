Para identificar los escenarios de calidad se seguirá la siguiente estructura:

	1. Fuente del estímulo: quien o que genera el estímulo. 
	2. Estímulo: lo que se quiere llevar a cabo.
	3. Entorno: condiciones dentro de las cuales se presenta el estímulo.
	4. Artefacto: parte del sistema que recibe el estímulo.
	5. Respuesta: actividad que ocurre luego de la llegada del estímulo.
	6. Medida de la Respuesta: criterio para testear el requerimiento.
	7. Atributo de calidad afectado: Atributo de calidad relacionado con el escenario

Escenario de flexibilidad:
	
“El contratista desea hacer unas modificaciones en el sistema antes de su versión final”

•	Fuente: Contratista
•	Estímulo: Modificaciones en el proyecto
•	Entorno: Sistema casi finalizado (aun en tiempo de diseño)
•	Artefacto: Código
•	Respuesta: Cambios realizados sin excesiva dificultad y sin efectos secundarios
•	Medida de la Respuesta: Los cambios deben hacerse en el menor tiempo posible
•	Atributo de calidad afectado: AT01

Escenario de Modificabilidad

El sistema debe estar abierto a la hora de realizar cambios en los algoritmos y métodos de los que se compone, sin perjudicar la funcionalidad que este ya posee.

•	Fuente: agregación o actualización de un algoritmo
•	Estímulo: cambio de versión del algoritmo
•	Entorno: Explotación
•	Artefacto: Sistema
•	Respuesta: Actualización del algoritmo del sistema
•	Medida de la Respuesta: numero de paquetes procesados con el nuevo algoritmo
•	Atributo de calidad afectado: AT02

Escenario de Rendimiento

El sistema deberá facilitar un mínimo de información al mes, con la finalidad de que los usuarios dejen de utilizarla por inanición. 

•	Fuente: Actualización de la información
•	Estímulo: Actividad en la pagina web
•	Entorno: Explotación
•	Artefacto: Pagina web
•	Respuesta: Se incrementa el numero de visitas e interacción en la página 
•	Medida de la Respuesta: numero de visitas a la pagina
•	Atributo de calidad afectado: AT03

Escenario de Testabilidad

El sistema deberá facilitar la realización de pruebas sobre si los cálculos de los datos estadísticos realizados por los algoritmos son correctos.

•	Fuente: Operaciones de pruebas
•	Estímulo: Operaciones de comunicación de datos 
•	Entorno: Explotación
•	Artefacto: Pagina web y servidor
•	Respuesta: log con los cálculos realizados sobre los datos
•	Medida de la Respuesta: es posible trazar las operaciones relacionadas con los cálculos
•	Atributo de calidad afectado: AT04

Escenario de Seguridad

El sistema deberá impedir, en la medida de todo lo posible , los fallos de seguridad como intrusos que puedan acceder a la pagina web haciéndose pasar por usuarios con determinados permisos dentro de esta, o el acceso a los datos, pudiendo modificarlos, borrarlos o extraerlos.

•	Fuente: Acceso a la información privada o intrusión 
•	Estímulo: Restringir acceso a datos 
•	Entorno: Explotación
•	Artefacto: Pagina web, servidor y base de datos
•	Respuesta: Acceso mediante claves seguras
•	Medida de la Respuesta: numero de intrusiones y acceso a datos de forma ilícita:0
•	Atributo de calidad afectado: AT05

Escenario de Confiabilidad

La pagina web deberá proteger que los equipos de los usuarios queden infectados con virus al acceder a la pagina web, protegiéndolos de cross site scripting o que los datos descargables contengan algún tipo de software malicioso.

•	Fuente: Equipos de los usuarios
•	Estímulo: Acceso a la pagina o descarga de datos
•	Entorno: Explotación
•	Artefacto: Pagina web
•	Respuesta: Aumento de la seguridad de la pagina web
•	Medida de la Respuesta: numero de reportes sobre malware:0
•	Atributo de calidad afectado: AT06

Escenario Time to market

Los desarrolladores deben implementar el sistema en el menor tiempo posible
 
•	Fuente: Desarrolladores
•	Estímulo: Implementación rápida del sistema
•	Entorno: Sistema en desarrollo
•	Artefacto: Código
•	Respuesta: El sistema estará disponible en un margen de tiempo razonable
•	Medida de la Respuesta: Cumplimiento del plazo establecido para sacar el producto
•	Atributo de calidad afectado: AT07

Escenario de Adaptabilidad

La pagina web deberá ser visible desde cualquier tipo de explorador de internet que hay en el mercado.

•	Fuente: Equipos de los usuarios
•	Estímulo: Acceso a la pagina
•	Entorno: Explotación
•	Artefacto: Pagina web
•	Respuesta: Debe visualizarse todo el contenido desde distintos exploradores
•	Medida de la Respuesta: Debe estar probado en diferentes exploradores
•	Atributo de calidad afectado: AT08

Escenario de Usabilidad:
	
“Usuarios novatos usan por primera vez el sistema”

•	Fuente: Usuario
•	Estímulo: Usar el sistema
•	Entorno: Sistema finalizado y operativo
•	Artefacto: Sistema
•	Respuesta: El sistema presentará un estructura simple y fácil de utilizar
•	Medida de la Respuesta: El usuario debe aprender a utilizar el sistema en el menor tiempo posible
•	Atributo de calidad afectado: AT09

Escenario de Integridad:
	
“Usuarios no privilegiados intentan modificar la base de datos”

•	Fuente: Usuarios no privilegiados
•	Estímulo: Intentar modificar la base de datos
•	Entorno: Sistema finalizado y operativo
•	Artefacto: Base de datos
•	Respuesta: El sistema negará dicha operación indicando el motivo
•	Medida de la Respuesta: El usuario no debe de haber podido realizar los cambios que quería efectuar
•	Atributo de calidad afectado: AT10

Escenario de Fiabilidad:
	
“Usuarios realizan cualquier operación (siempre que estén autorizados) del sistema”

•	Fuente: Usuario
•	Estímulo: Realizar una operación
•	Entorno: Sistema finalizado y operativo
•	Artefacto: Sistema
•	Respuesta: El sistema realizará la operación de una manera rápida y sin fallos
•	Medida de la Respuesta: El usuario no debe abandonar el sistema debido a un largo tiempo de espera
•	Atributo de calidad afectado: AT11

Escenario de Disponibilidad:
	
El sistema deberá facilitar una alta disponibilidad, el portal será accesible el 90% del tiempo, en alguna de esas ocasiones la página no será visible y en otras el servicio será denegado al usuario, pidiéndole que trate de acceder más tarde.

•	Fuente: Interacción de los usuarios
•	Estímulo: Interación en la página
•	Entorno: Explotación
•	Artefacto: Sistema
•	Respuesta: Visualización e interacción con el portal o denegación de servicio
•	Medida de la Respuesta: Tratar de denegar el servicio del Sistema el menor tiempo posible.
•	Atributo de calidad afectado: AT12

Escenario de Accesibilidad:
	
“Usuarios de diferentes países acceden al sistema los cuales deberán adaptar su idioma”

•	Fuente: Usuario
•	Estímulo: Establecer el idioma para el mayor número de países
•	Entorno: Sistema finalizado y operativo
•	Artefacto: Idioma del sistema
•	Respuesta: Presentar el sistema al usuario con el idioma escogido
•	Medida de la Respuesta: El cambio de idioma debe hacerse de forma correcta y sin afectar al propio funcionamiento
•	Atributo de calidad afectado: AT13

Escenario de Escalabilidad

El sistema deberá diseñarse de forma que aunque en un inicio el número de usuarios sea bajo, si en un
periodo corto de tiempo aumentasen, la disponibilidad y rendimiento de este no se vea afectado.

•	Fuente: incremento de usuarios
•	Estímulo: gran número de peticiones de logeo o de datos
•	Entorno: Explotación
•	Artefacto: Servidor central, base de datos
•	Respuesta: Se incrementa la capacidad de proceso del servidor y la base de datos
•	Medida de la Respuesta: tiempo de logeo de los usuarios, número de peticiones denegadas:0
•	Atributo de calidad afectado: Escalabilidad
