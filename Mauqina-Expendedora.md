Buenas! Soy Ioana, alumna de la asignatura Sistemas Empotrados y de Tiempo Real en la carrera de Ingeniería de Robótica Software en la URJC, y en la siguiente página estaré explicando la práctica 3 sobre una máquina expendedora. Antes debo aclarar que esta práctica de normal se hace con una placa Arduino UNO, pero debido a que la que se me proporcionó estaba defectuosa se me dio en cambio una placa Arduino MEGA, de ahí el uso de la misma en fritzing.

***
# Esquema de Fritzing
![Esquema Fritzing](https://github.com/ioana-pasca/maquina_expendedora_arduino/blob/main/resources/img/maquina_expendedora_bb.png)

# Tabla de Contenidos
1. [Resumen](#resumen)
2. [Librerias Usadas](#librerias-usadas)
3. [Código](#código)
4. [Resultado Final](#resultado-final)

# Resumen
La práctica consiste en realizar una máquina expendedora que haga lo siguiente:

**Arranque:** 
* Al inicio del sistema, el LED1 debe parpadear 3 veces a intervalos de 1 segundo.
Al mismo tiempo debe mostrarse el mensaje “CARGANDO ...” en el LCD. Al
cabo de los 3 parpadeos el LED1 debe apagarse y la pantalla debe mostrar la
información de la funcionalidad “Servicio”.

**Servicio:** 
* Si el usuario se encuentra a menos de 1 metro de la máquina se debe pasar al
estado b). En caso contrario el LCD debe mostrar “ESPERANDO CLIENTE”.
* El LCD debe mostrar la temperatura y humedad durante 5 segundos y acto
seguido deberá mostrar la lista de productos que el usuario puede seleccionar. Los productos y precios a mostrar son: Cafe Solo 1€, Cafe Cortado 1.10 €, Cafe Doble 1.25 €, Cafe Premium 1.50 €, Chocolate 2.00 €.
* Se cambia de producto a través de un joystick y se selecciona con el mismo botón del joystick. Una vez seleccionada la bebida aparecera el mensaje de “Preparando Cafe ...” durante un timepo aleatorio de entre 4 o 8 segundos. El LED2 se encederá de manera incremental hasta que termine el tiempo, en ese momento la pantalla mostrará el mensaje de “RETIRE BEBIDA” durante 3 segundos y volverá a hacer todo el proceso desde Servicio.
* En cualquier momento se puede reiniciar la máquina si se mantiene pulsado el botón durante 2-3 segundos.

**Admin:** 
* Es posible acceder a la interfaz de administración de la máquina en cualquier
momento. Para ello el usuario debe presionar el botón durante no menos de 5
segundos
* Mientras el usuario esté en la vista de Admin, ambos LEDS deben estar
encendidos.
* El siguiente menú debe ser mostrado en el LCD: Ver temperatura, Ver distancia sensor, Ver contador, Modificar precios.
* También se navega usando el joystick, pero ahora se añade la funcionalidad de volver atrás en el menú moviendo el joysitick a la izquierda.
* Los menús deben mostrar la información de la forma especificada por el enunciado.

# Librerias Usadas
En la práctica se recomienda el uso de las siguientes librerias:
* [LiquidCrystal](https://www.arduino.cc/reference/en/libraries/liquidcrystal/)
* [ArduinoThread](https://www.arduino.cc/reference/en/libraries/arduinothread/)
* [Watch Dog](https://create.arduino.cc/projecthub/rafitc/what-is-watchdog-timer-fffe20)
* [TimerOne](https://www.arduino.cc/reference/en/libraries/timerone/)

Pero yo al final solo usé LiquidCrystal y Watch Dog, ya que el Thread lo usaria en caso de no estar actualizando las variables con cada pasada y los timers los manejo yo con milis por el sistema. Esto lo consigo mediante el uso de una máquina de estados que se maneja de manera reactiva por lo que cada vez que quiera mostrar algo solo tiene que volver a sensar y si quiero medir tiempo lo mide mientras sigue ejecutando el programa.

# Código
El código no tiene mucho misterio es una máquina de estados y el código repetitivo lo pongo en funciones. Mis funciones son para:
* leer el ultra sonidos (read_ultrasonic_distance).
* leer el joystick (read_joystick).
* moverse con el joystick por menús (up_down_selection).
* interrupción (ISR_admin).
* mostrar el menú de temperatura y humedad (temp_h_menu).
*  mostrar el menú de bebidas (drinks_menu).
*  mostrar el menú de admin (admin_menu).
* seleccionar una bebida del menú de bebidas junto con las acciones que se piden en el enunciado (select_drink).
* menú para mostrar la distancia que detecta el ultra sonidos (distance_menu).
* menú para mostrar el tiempo de ejecución (timer_menu).
* menú para cambiar el precio de las bebidas (change_menu).
* reseteo de las variables necesarias para el funcionamiento del programa una vez se sale de admin (reset_admin).

En el código principal voy cambiando de estado según ciertas flags o condiciones y luego en los estados hago lo que se pide en el enunciado llamando a las funciones necesarias o haciendolo en el propio código. Está todo bastante comentado por lo que no necesita mucha más aclaración.

# Resultado Final
En el siguiente video se muestra el funcionamiento del programa que hay subido en el repositorio:
[![video maquina expendedora](https://github.com/ioana-pasca/maquina_expendedora_arduino/blob/main/resources/img/thumbnail.jpeg)](https://youtu.be/RAoA9m24ibQ)

Se puede ver que mi sensor DHT no detecta bien la temperatura ni la humedad o me arroja valores "nan" y creo que se debe a que mi unidad esta defectuosa debido a que ha pasado por más manos antes de usarlo. De todos modos el código debería funcionar bien con un buen sensor.

