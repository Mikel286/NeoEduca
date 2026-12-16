# Proyecto Esp32 Bluetooth

## 👋🏻 Presentación

Hola alumno del taller, esta es la guía para aprender con el proyecto **Esp32 Bluetooth** desarrollado por el profesor Mikel Ania.

Con el, aprenderas sobre la conexión y la programación del microcontrolador Esp32 y su modulo Bluetooth incorporado a traves del IDE Thonny con el lenguaje de programación Python.

## 💡 Conociendo los componentes

### Que es un microcontrolador

un programa para leer entradas, tomar decisiones y controlar salidas. Está diseñado para tareas específicas, como encender un LED, leer un sensor o mover un motor.

Qué contiene en un solo chip:

CPU (procesador): ejecuta las instrucciones del programa.
Memoria: guarda el programa (Flash) y los datos mientras funciona (RAM).
Pines de entrada/salida (GPIO): conectan sensores, botones, LEDs, buzzers y motores.
Periféricos integrados: temporizadores, conversores analógico-digital (ADC), PWM, comunicación serial (UART, I2C, SPI) y, en algunos modelos, WiFi y Bluetooth.

Diferencia con un computador: un computador es de propósito general y corre un sistema operativo. Un microcontrolador ejecuta un único programa, consume muy poca energía y es barato.

Algunos de los microcontroladores mas utilizados actualmente son los siguientes:

- ESP32
- Raspberry Pi Pico
- ATmega328P

### Probando la ESP32

Para probar el funcionamiento de nuestra Esp32 en Thonny, debemos utilizar la siguiente configuración, la cual, instalaremos dentro de la placa:

![alt text](assets/Proyecto%20Esp32%20Wifi%201.png)

Junto a esta configuración, usaremos el siguiente código que nos mostrará si funciona adecuademante:

```python
from machine import Pin
from time import sleep

led = Pin(2, Pin.OUT)  # GPIO2: LED integrado en muchas placas

while True:
    print("Cambiando estado")
    led.value(not led.value())  # invierte el estado
    sleep(0.5)
```

## 💻 Código para empezar a probarlo

Una vez comprobado el correcto funcionamiento del microcontrolador, se procede con el el código del proyecto, para el cual, utilizaremos el archivo `conexion_bluetooth.py`.

### Clase `BLEController`

Dentro del archivo `conexion_bluetooth.py`, utilizaremos la clase `BLEController` que contiene el siguiente código:

```python
import bluetooth
import micropython
import time

from micropython import const


class BLEController:

    _IRQ_WRITE = const(3)

    SERVICE_UUID = bluetooth.UUID(
        "12345678-1234-5678-1234-56789abcdef0"
    )

    CHAR_UUID = bluetooth.UUID(
        "12345678-1234-5678-1234-56789abcdef1"
    )

    def __init__(self, name="ESP32-Mikel"):

        self.name = name
        self.actions = {}

        # Inicializar Bluetooth
        self.ble = bluetooth.BLE()
        self.ble.active(True)

        # Crear servicio y característica
        service = (
            self.SERVICE_UUID,
            (
                (self.CHAR_UUID, bluetooth.FLAG_WRITE),
            ),
        )

        ((self.char_handle,),) = (
            self.ble.gatts_register_services((service,))
        )

        # Registrar eventos Bluetooth
        self.ble.irq(self._irq_handler)

    # Registrar una acción
    def register_action(self, name, function):

        self.actions[name.upper()] = function

        print("Accion registrada:", name.upper())

    # Gestionar acciones recibidas
    def manage_action(self, message):

        action = message.strip().upper()

        function = self.actions.get(action)

        if function is not None:

            print("Ejecutando accion:", action)

            function(message)

        else:

            print("Accion desconocida:", action)

    # Recibir eventos Bluetooth
    def _irq_handler(self, event, data):

        if event == 3:

            connection, attribute = data

            if attribute == self.char_handle:

                message = self.ble.gatts_read(
                    self.char_handle
                )

                # Procesar fuera de la interrupción
                try:
                    micropython.schedule(
                        self._process_message,
                        message
                    )
                except RuntimeError:
                    print("Cola de mensajes ocupada")

    # Procesar mensaje recibido
    def _process_message(self, message):

        try:

            message = message.decode("utf-8")

            print("Mensaje recibido:", message)

            self.manage_action(message)

        except Exception as error:

            print("Error procesando mensaje:", error)

    # Iniciar anuncios Bluetooth
    def start(self):

        name_bytes = self.name.encode()

        adv_data = bytearray([
            0x02, 0x01, 0x06,
            len(name_bytes) + 1,
            0x09
        ]) + name_bytes

        self.ble.gap_advertise(
            100000,
            adv_data
        )

        print("Bluetooth iniciado:", self.name)
```

### Código para probarlo

Para este proyecto, usaremos el siguiente código de prueba que creará el objeto de conexión y registrará metodos que podremos llamar por medio de la app instalada:

```python

from conexion_bluetooth import BLEController

# Crear funciones para nuestras acciones

def saludar(message):
    print("¡Hola! La ESP32 te saluda.")
 
def encender(message):
    print("Encendiendo LED...")

def apagar(message):
    print("Apagando LED...")


# Crear controlador
controller = BLEController("ESP32-Mikel")

# Registrar acciones
controller.register_action("SALUDAR", saludar)
controller.register_action("ENCENDER", encender)
controller.register_action("APAGAR", apagar)

# Iniciar Bluetooth
controller.start()

# Mantener programa activo
while True:
    pass
```