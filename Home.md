Tabla de contenidos
==

* [1 HANS: HW Actions & Notifications](#HANS)
 * [1.1 Presentación](#Presentacion)
  * [1.1.1 ¿Qué es HANS?](#QueEsHANS)
  * [1.1.2 Arranque](#Arranque)
  *  [1.1.3 Funcionalidades a cubrir](#Funcionalidades)

 * [1.2 Arquitectura de HANS](#Arquitectura)
  * [1.2.1 Core](#Core)
   * [1.2.2 Actores](#Actores)
* [2 Comunidad](#Comunidad)
 * [2.1 Contacto](#Contacto)
 * [2.2 Eventos](#Eventos)

<br>

<a name="HANS"/>
HANS: HW Actions & Notifications
=
<a name="Presentacion"/> 
Presentación
==
<a name="QueEsHANS"/> 
¿Qué es HANS?
===
 
HANS son las siglas de **H**ardware **A**ctions and **N**otifications **S**ystem. HANS pretende ser el reemplazo de [Hermes](http://forja.guadalinex.org/plugins/mediawiki/index.php?group_id=18). Probablemente se pregunte, ¿por qué reemplazar Hermes?. Hasta ahora Hermes, ha cumplido su función de una manera excelente, pero al entrar en desuso su pilar fundamental (HAL), hemos pensado que quizás sea un buen momento para dejarlo descansar y reaprovechar la experiencia de Hermes y diseñar de nuevo su arquitectura desde cero.


Dado el escenario en el cual HAL iba a desaparecer, un número de desarrolladores alrededor de Guadalinex decidieron aportar sus conocimientos y experiencia para rediseñarlo y rebautizarlo como HANS, tódo ésto se fraguó tras varias conversaciones entre numerosos de éstos desarrolladores y dos hackfests.

<a name="Arranque"/> 
Arranque
===
 
El arranque de HANS comenzó con el primer Hackfest, en el cual, Juanje Ojeda y José Félix Ontañón expusieron el estado del arte de la gestión de dispositivos, y lideraron éste primer encuentro, aproximando un primer diseño de la nueva arquitectura que HANS, debería tener.
En el segundo Hackfest, se pudo enseñar algo de código, pruebas de concepto, y se discutieron bastantes aspectos de diseño de HANS.

 <a name="Funcionalidades"/>
Funcionalidades a cubrir
===
 
El principal objetivo de HANS, de cara al usuario y a grandes rasgos, es cubrir la falta de conocimientos técnicos necesarios para poder hacer funcionar determinados dispositivos hardware, además de informar al usuario de qué tipo de dispositivo se trata o qué aplicación puede usar para interactuar con dicho dispositivos. Resumiendo, sus principales responsabilidades serán:

 
* Informar de que se «enchufan» dispositivos (sólo aquellos que tengan sentido)
* Permitir lanzar programas asociados a los dispositivos u otras acciones
* Informar al usuario cuando se detenta un dispositivo no reconocido
 
y dejarle decidir qué hacer con él


Y los dispositivos objeto de ser detectados pueden ser:

 
* **dvb-t**: receptores de televisión digital terrestre (TDT)
* **mouse**: ratones USB
* **bluetooth**: receptores bluetooth
* **pda**: agendas electrónicas
* **printer**: impresoras USB
* **modem3g**: modems 3G tanto USB como PCMCIA
* **memorycard**: lectores USB de tarjetas SD, XD, CF...
* **scanner**: escaneres USB (sólo los soportados por el proyecto SANE)
*  **smartcard**: lector de tarjetas inteligentes (se soporta el DNIe)
** DNIe
** CERES
** JdA
*
* **tablet**: tabletas digitalizadoras USB
* **webcam**: cámaras web USB
* **camera**: cámaras de fotografías conectadas por USB
* **joystick**: palancas de juegos USB
* **keyboard**: teclados USB
* **wireless**: tarjetas USB de red inalámbrica (WIFI)
* **mobilephone**: telefonos móviles a través de USB
* **ebook**: libros electrónicos mediante USB
* **wiimote**: mando de la wii, a través de Bluetooth
* **ipod**: reproductores MP3 de Apple.
* **arduino**: tarjeta multifuncional de hardware libre
* **pcmcia**: tarjetas de memoria PCMCIA
 
 <a name="Arquitectura"/>
Arquitectura de HANS
==
 
Para que HANS pueda llevar a cabo su labor, contamos con un sistema basado en un pequeño servicio que se lance en la sesión del usuario, a partir de ahora **core**. Este demonio conecta unos **listeners** que escuchan sólo unos tipos de dispositivos concretos de subsystems concretos. En función de si se reconocen o no, se lanzarán **actores** (que notificarán y realizarán las acciones necesarias) o se preguntará al usuario qué hacer con ese tipo de dispositivos.


Para mejorar ese filtrado y permitir tener un mapeo de dispositivos con aplicaciones (a la MIME-TYPE), se crearán una reglas udev que etiquetarán cada dispositivo «plugable» detectado con el tipo de dispositivo que es.


Después estarían los **actores**, éstos serán los encargados de hacer un filtrado más fino (si hiciera falta) de los dispositivos y se encargarían de las notificaciones y acciones (lanzar o instalar aplicaciones, etc).


[[Image:Hermes_NG.png|Imagen:Hermes_NG.png]]


<br>

<a name="Core"/> 
Core
===
 
Como bien se ha descrito, dicho core se encargará de escuchar sólo lo necesario de udev y orquestar lo que debe ocurrir al detectar un dispositivo, delegando por supuesto en los actores.


En principio se discutió acerca del lenguaje a utilizar y los dos lenguajes propuestos fueron, C y Python. Finalmente se decidió usar C por diversos motivos, pero con la premisa de que el core fuera algo sencillo, escalable y ligero.


<br>

<a name="Actores"/> 
Actores
===
 
Antes hablabamos de los actores, pero dichos actores no son más que los encargados de actuar sobre los dispositivos concretos.


Se ha decidido utilizar un lenguaje de alto nivel como Python por varias razones. El número de actores, y por lo tanto, de granulidad de filtrado y soporte de multitud de dispositivos puede crecer considerablemente, y si dichos actores se desarrollan en Python, un mayor número de desarrolladores tendrán más facilidades a la hora de contribuir los suyos propios.

<a name="Comunidad"/> 
Comunidad
=
<a name="Contacto"/> 
Contacto
==
 
[Listas de correo] (http://forja.guadalinex.org/mail/?group_id=108)

<a name="Eventos"/> 
Eventos
==
 
[Hackfests](https://github.com/junta-de-andalucia/hans/wiki/hackFests)

  

